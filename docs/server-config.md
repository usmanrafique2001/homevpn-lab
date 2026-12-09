# Server configuration snippets

Commands run on `homevpn` (Ubuntu Server 26.04.1 LTS), in order.

## Keep running with the lid closed

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\nHandleLidSwitchDocked=ignore\n' \
  | sudo tee /etc/systemd/logind.conf.d/lid.conf
sudo systemctl restart systemd-logind
```

## Wi-Fi via netplan (networkd backend)

`/etc/netplan/00-installer-config.yaml`, permissions `600`. Values redacted:

```yaml
network:
  version: 2
  wifis:
    wlo1:
      access-points:
        "<SSID>":
          password: "<PASSWORD>"
      dhcp4: true
```

Do not include `match:` or `set-name:` for Wi-Fi interfaces. The networkd backend rejects them.

## Docker

```bash
sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker "$USER"   # log out and back in afterwards
```

## Tailscale exit node

```bash
curl -fsSL https://tailscale.com/install.sh | sh

echo 'net.ipv4.ip_forward = 1'          | sudo tee    /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

sudo tailscale up --advertise-exit-node
sudo tailscale set --accept-dns=false   # the server itself does not use tailnet DNS
```

Then in the Tailscale admin console:
- Machine → **Edit route settings** → *Use as exit node*
- Machine → **Disable key expiry**
- DNS → Global nameserver = server's Tailscale IP, with *Use with exit node* on
- DNS → *Override DNS servers* on

## Free port 53 for AdGuard

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '[Resolve]\nDNSStubListener=no\n' | sudo tee /etc/systemd/resolved.conf.d/adguard.conf
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
sudo ss -lntup | grep ':53 '   # should print nothing
```

## Start AdGuard Home

```bash
mkdir -p ~/adguard && cd ~/adguard
# copy docker-compose.yml here
docker compose up -d
docker ps   # PORTS should list 53, 3000 and 8080
```

Setup wizard: `http://<server-LAN-IP>:3000`. Use port 80 for the web UI and port 53 for DNS inside the container. The dashboard is then at `:8080`.

## Verification

```bash
nslookup doubleclick.net <server-tailscale-IP>   # expect 0.0.0.0
```

From a client on mobile data with the exit node on, an IP-check site should show the home connection's public IP.
