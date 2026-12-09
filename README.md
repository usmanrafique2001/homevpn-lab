# homevpn-lab

A small home lab that turns an old laptop into a **personal VPN exit node with network-wide ad and tracker blocking**, reachable from anywhere, on any Wi-Fi or mobile data, without opening a single port on the home router.

Built as a learning project to get hands-on with Linux server administration, Docker, DNS and VPN networking.

```
 Phone / laptop (anywhere)
        │  WireGuard tunnel (Tailscale)
        ▼
 ┌──────────────────────────────┐
 │ homevpn — old HP laptop       │
 │ Ubuntu Server 26.04 LTS       │
 │                               │
 │  Tailscale  → exit node       │──► home internet connection
 │  AdGuard Home (Docker) → DNS  │──► DoH upstreams (Cloudflare, Quad9)
 └──────────────────────────────┘
```

## What it does

- **VPN exit node:** devices on the tailnet can route all their traffic out through the home connection, which is useful on untrusted public Wi-Fi.
- **DNS filtering everywhere:** every device on the tailnet uses AdGuard Home on `homevpn` as its DNS server, with or without the exit node turned on.
- **No inbound ports:** the home connection sits behind carrier-grade NAT (CGNAT), so the design uses Tailscale's NAT traversal instead of port forwarding.

## Stack

| Component | Role |
|---|---|
| HP Pavilion x360 (i3-8145U, 8 GB RAM) | Repurposed always-on server |
| Ubuntu Server 26.04.1 LTS | Host OS, managed headless over SSH |
| Tailscale (WireGuard) | Mesh VPN and exit node |
| Docker + Compose | Runs AdGuard Home |
| AdGuard Home | DNS sinkhole with HaGeZi Pro and OISD Big blocklists |
| Cloudflare / Quad9 DoH | Encrypted upstream DNS, queried in parallel |

## Results

Tested from a phone on 4G mobile data with the exit node enabled:

- Public IP shown by an IP-check site matched the **home connection**, not the mobile network.
- The IPv6 address seen by the site was **homevpn's own address**, confirming traffic was leaving through the server.
- An online ad-block test scored **87%** using DNS filtering alone, with no app or browser extension on the phone. The misses include in-page "cosmetic" checks, which DNS filtering cannot handle by design.

## Build summary

1. **Install Ubuntu Server** on the old laptop with OpenSSH enabled, then move all administration to SSH from a main machine.
2. **Fix Wi-Fi** (see troubleshooting below), update, and reboot onto the new kernel.
3. **Keep it running with the lid closed** using a `logind` drop-in ([docs/server-config.md](docs/server-config.md)).
4. **Install Docker** (`docker.io` and `docker-compose-v2` from the Ubuntu repositories).
5. **Check whether port forwarding is viable.** It wasn't, because of CGNAT (see below).
6. **Install Tailscale**, enable IP forwarding, advertise and approve `homevpn` as an exit node, and disable key expiry.
7. **Free port 53** by disabling the `systemd-resolved` stub listener, then run AdGuard Home with [docker-compose.yml](docker-compose.yml).
8. **Set AdGuard as the tailnet's global nameserver** in the Tailscale admin console, with *Override DNS servers* and *Use with exit node* enabled.
9. **Stop the server using tailnet DNS itself** (`tailscale set --accept-dns=false`) to avoid a dependency loop.

## Troubleshooting log

The problems I hit, and how I worked out the cause:

### 1. Wi-Fi never connected during install
- **Symptom:** the installer hung on "Applying changes", and after install `wlo1` showed `NO-CARRIER`.
- **Finding:** `netplan apply` returned
  `networkd backend does not support wifi with match:, only by interface name`.
  The installer had written a Wi-Fi config containing `match: macaddress:` and `set-name:`, which the networkd backend rejects for Wi-Fi.
- **Fix:** removed those three lines from `/etc/netplan/00-installer-config.yaml`, set permissions to `600`, and re-applied.

### 2. Port forwarding wasn't possible (CGNAT)
- **Check:** compared the public IP seen from the server (`curl -4 ifconfig.me`) with the WAN IP on the router's status page.
- **Finding:** the router's WAN address was in `100.64.0.0/10`, the shared address range reserved for carrier-grade NAT, while the public IP was different. Inbound connections terminate at the ISP, so forwarding a port on the home router would have no effect.
- **Decision:** switched from a self-hosted WireGuard endpoint to Tailscale, which uses WireGuard but establishes connections outbound and so works through CGNAT.

### 3. AdGuard couldn't bind to port 53
- **Symptom:** `failed to bind host port 0.0.0.0:53/tcp: address already in use`.
- **Cause:** Ubuntu's `systemd-resolved` stub listener holds port 53.
- **Fix:** set `DNSStubListener=no` with a drop-in, pointed `/etc/resolv.conf` at the real resolver file, restarted `systemd-resolved`, and confirmed the port was free with `ss -lntup`.

### 4. Container running, but the setup page refused connections
- **Symptom:** the AdGuard logs showed it serving on `:3000`, but `docker ps` showed an empty `PORTS` column.
- **Cause:** the container had been created during the failed first attempt, without its port bindings.
- **Fix:** `docker compose down && docker compose up -d` recreated it with the published ports.

### 5. Verifying the first SSH connection
Compared the ED25519 host key fingerprint offered on first connection with the one the server printed at first boot before accepting it, as a basic check against a man-in-the-middle.

## Security notes

- No inbound ports are open on the home router. Access to the server is only over the tailnet or the local network.
- SSH is key-only (ED25519). Password, keyboard-interactive and root logins are disabled in `/etc/ssh/sshd_config.d/10-hardening.conf`, named `10-` so it takes priority over Ubuntu's `50-cloud-init.conf`. Verified in the auth log: `Accepted password` for the one-time key copy, then `Accepted publickey` with the matching key fingerprint. A forced password attempt now fails with `Permission denied (publickey)`.
- Host firewall (`ufw`): incoming traffic is denied by default, and only the `tailscale0` interface and SSH from the home LAN are allowed. Docker-published ports bypass `ufw`, so AdGuard's ports are bound to IPv4 only (`0.0.0.0:`) in the compose file. The server has a public IPv6 address, and without this Docker would also listen on IPv6, which CGNAT does not protect. The exit node was re-tested on mobile data with the firewall enabled.
- Automatic security updates via `unattended-upgrades`, with an automatic 4am reboot when a kernel update needs one. Tailscale comes from its own repository, which unattended-upgrades ignores, so Tailscale's own auto-update is enabled separately.
- The router's IPv6 firewall blocks unsolicited inbound IPv6, and a DHCP reservation keeps the server at a fixed LAN address.
- AdGuard's query log records every DNS lookup made by every device. Anyone else using the service should know this, and log retention can be reduced or logging turned off.
- AdGuard's config directory holds the admin password hash, so `conf/` and `work/` are excluded from this repository ([.gitignore](.gitignore)).
- Identifying details have been left out: public IPs, Wi-Fi names, router credentials and the tailnet name.

## Possible next steps

- Exporting AdGuard query statistics for analysis

## What I learned

- Reading error messages literally: the netplan and Docker errors each named the exact cause.
- How CGNAT changes the design of anything that needs inbound connections, and how to detect it.
- How DNS resolution on Ubuntu is layered (`systemd-resolved`, the stub listener, `/etc/resolv.conf`).
- Docker port publishing, and why a container created by a failed attempt needs recreating, not just restarting.
