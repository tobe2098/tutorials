# Home gateway on a Raspberry Pi: Unbound DNS, blocklist, ufw and HTTPS entry point

This tutorial turns a Raspberry Pi (Ubuntu Server) into the home gateway:

- **WireGuard** as the VPN hub (set up in [setup_wireguard.md](./setup_wireguard.md));
- **Unbound** as the only DNS resolver, with encrypted upstreams and a blocklist;
- **nginx** as the single entry point for HTTPS on port 443, passing the TLS connection through to the backend without decrypting it;
- **nginx** on port 80 for the local web pages (MotionEye, Gitea), limited to the VPN;
- **ufw** as the firewall, with the rules trimmed to what is used.

Replace the example names and addresses with your own. Keys, passwords and public hostnames are placeholders.

---

## 1. Overview

```
Internet
   │
   │ TCP 443
   ▼
Home router (192.168.0.1)  ── port forward 443 ──►  Raspberry Pi
                                                    LAN: 192.168.0.97 (wlan0)
                                                    VPN: 10.8.0.1 (wg0)
                                                       │
                       ┌───────────────────────────────┼─────────────────────┐
                       │                               │                     │
                 nginx (stream)                  Unbound DNS            nginx (http)
                 443 → 10.8.1.3:443              10.8.0.1:53            10.8.0.1:80
                 (TLS passes through)            127.0.0.1:53           camera.home, rpi.home
                       │                               │                     │
                 dashboard backend            encrypted (DoT) upstreams   gitea: 10.8.0.1:3000
                 10.8.1.x via WireGuard peer
```

Key points:

- The router forwards public port 443 to the Pi's LAN address. Nothing else is forwarded.
- nginx passes the TLS connection through without decrypting it, so the backend still terminates TLS.
- WireGuard clients use the Pi for DNS (`10.8.0.1`). Unbound answers the `.home` names locally and forwards everything else over TLS.
- The Pi uses only Unbound for its own DNS.
- The Pi forwards traffic for WireGuard peers. Peer-to-peer traffic (`10.8.0.x` ↔ `10.8.1.x`) and access to the home LAN go through it.

---

## 2. Addresses and components

| Item | Value | Notes |
| --- | --- | --- |
| Pi LAN address | `192.168.0.97` on `wlan0` | A DHCP reservation on the router |
| Pi VPN address | `10.8.0.1`, `fd00:db8:1::1` on `wg0` | |
| Router | `192.168.0.1` | Forwards public TCP 443 to `192.168.0.97` |
| Dashboard backend | `10.8.1.3` | Reached via WireGuard peer `10.8.0.9` |
| Dictation backend | `10.8.1.4` | |
| Cluster root | `10.8.0.9` / `fd00:db8:1::9` | |
| Gitea | `10.8.0.1:3000` | Reached directly over WireGuard |
| MotionEye (camera) | `10.8.0.1:8765` | Published by nginx as `camera.home` |
| Local web pages | nginx on `10.8.0.1:80` | Restricted to `10.8.0.0/24` |
| Packages | `unbound`, `nginx` (with `stream`), `ufw`, `wireguard-tools`, `systemd-resolved`, `netplan` | |

Avahi (mDNS) stays disabled, so the Pi does not announce its names on the LAN.

---

## 3. Prerequisites

- Ubuntu Server on the Pi with `sudo` access.
- WireGuard running as `wg-quick@wg0`, as in [setup_wireguard.md](./setup_wireguard.md).
- Router access, to set a DHCP reservation and a port forward.
- The public hostname that external clients use for HTTPS (referred to below as `<public-name>`).

Install the packages if they are missing:

```bash
sudo apt update
sudo apt install -y unbound nginx ufw
sudo apt install -y libnginx-mod-stream   # only if `nginx -V` does not show with-stream
sudo systemctl disable --now avahi-daemon
```

---

## 4. Step-by-step setup

### Step 1: Audit and back up

Record the current state before changing anything:

```bash
sudo ss -tulpn
sudo ufw status numbered
sudo iptables -t nat -S
sudo iptables -S FORWARD
sudo wg show
ip addr && ip route
```

Back up everything you will touch:

```bash
mkdir -p ~/net-backup
sudo cp -a /etc/wireguard /etc/ufw /etc/nginx /etc/dnsmasq.d /etc/dnsmasq.conf ~/net-backup/
sudo cp /etc/default/ufw ~/net-backup/default-ufw
sudo iptables-save > ~/net-backup/iptables.rules
```

The paths are used again in section 9 for the rollback.

### Step 2: Configure Unbound

Stop dnsmasq first, since it also binds `10.8.0.1:53`:

```bash
sudo systemctl disable --now dnsmasq
```

Create `/etc/unbound/unbound.conf.d/home.conf`:

```
server:
    interface: 127.0.0.1
    interface: 10.8.0.1
    interface: fd00:db8:1::1
    ip-freebind: yes
    do-ip6: yes

    access-control: 127.0.0.0/8 allow
    access-control: 10.8.0.0/24 allow
    access-control: fd00:db8:1::/64 allow
    access-control: 0.0.0.0/0 refuse
    access-control: ::/0 refuse

    hide-identity: yes
    hide-version: yes
    qname-minimisation: yes
    prefetch: yes
    tls-cert-bundle: /etc/ssl/certs/ca-certificates.crt

    # Rebinding protection for upstream answers (local-data is not affected)
    private-address: 10.0.0.0/8
    private-address: 192.168.0.0/16
    private-address: fd00::/8

    # Only the names below exist under home.; anything else returns NXDOMAIN.
    local-zone: "home." static
    local-data: "git.home. 3600 IN A 10.8.0.1"
    local-data: "git.home. 3600 IN AAAA fd00:db8:1::1"
    local-data: "camera.home. 3600 IN A 10.8.0.1"
    local-data: "camera.home. 3600 IN AAAA fd00:db8:1::1"
    local-data: "rpi.home. 3600 IN A 10.8.0.1"
    local-data: "rpi.home. 3600 IN AAAA fd00:db8:1::1"
    local-data: "dashboard.home. 3600 IN A 10.8.1.3"
    local-data: "dictation-server.home. 3600 IN A 10.8.1.4"
    local-data: "cluster-root.home. 3600 IN A 10.8.0.9"
    local-data: "cluster-root.home. 3600 IN AAAA fd00:db8:1::9"

# Encrypted upstreams (DNS over TLS). No plaintext fallback.
forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-addr: 1.1.1.1@853#cloudflare-dns.com
    forward-addr: 1.0.0.1@853#cloudflare-dns.com
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net

# Conditional forwarding example (plain DNS inside the WireGuard tunnel):
# forward-zone:
#     name: "corp.example."
#     forward-addr: 10.8.0.53
```

The `static` zone means each name needs its own `local-data` line. A new internal name is added by adding a line here. Names under `home.` that are not listed return `NXDOMAIN` and are never forwarded to the internet.

Check the syntax and start:

```bash
sudo unbound-checkconf && sudo systemctl enable --now unbound
sudo ss -ulpn | grep unbound
```

Unbound should be listening on `127.0.0.1`, `10.8.0.1` and `fd00:db8:1::1`. If the interface lines are missing from the output, check `grep -n include /etc/unbound/unbound.conf` to confirm that it loads `unbound.conf.d/*.conf`.

Because Unbound binds to the WireGuard address, it must start after `wg0` exists:

```bash
sudo systemctl edit unbound
```

```ini
[Unit]
After=wg-quick@wg0.service
Wants=wg-quick@wg0.service
```

Test:

```bash
dig @10.8.0.1 dashboard.home +short        # 10.8.1.3
dig @10.8.0.1 git.home +short              # 10.8.0.1
dig @10.8.0.1 unknown.home +short          # empty (NXDOMAIN)
dig @10.8.0.1 example.com +short           # resolves
dig @10.8.0.1 dnssec-failed.org            # SERVFAIL (validation works)
```

### Step 3: Add a blocklist (optional)

The blocklist script downloads a hosts-format list and writes `local-zone` entries. It keeps the previous file and restores it if Unbound rejects the new one.

```bash
sudo tee /usr/local/bin/update-blocklist.sh >/dev/null <<'EOF'
#!/bin/sh
set -e
CONF=/etc/unbound/unbound.conf.d/blocklist.conf
TMP=$(mktemp)
OLD=$(mktemp)
[ -f "$CONF" ] && cp "$CONF" "$OLD" || : > "$OLD"

curl -fsS https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts \
  | awk 'BEGIN {print "server:"} $1=="0.0.0.0" && $2!="0.0.0.0" {print "    local-zone: \""$2".\" always_nxdomain"}' > "$TMP"

install -m 644 "$TMP" "$CONF"
if ! unbound-checkconf >/dev/null 2>&1; then
  install -m 644 "$OLD" "$CONF"
  echo "New blocklist rejected, previous one restored" >&2
  exit 1
fi
systemctl restart unbound
rm -f "$TMP" "$OLD"
EOF
sudo chmod +x /usr/local/bin/update-blocklist.sh
sudo /usr/local/bin/update-blocklist.sh
```

The `BEGIN {print "server:"}` line is required. Unbound rejects options that appear outside a `server:` section.

Test:

```bash
dig @10.8.0.1 doubleclick.net             # NXDOMAIN
dig @10.8.0.1 example.com +short          # still resolves
```

Schedule weekly updates:

```bash
sudo crontab -e
# add:
0 4 * * 0 /usr/local/bin/update-blocklist.sh
```

**Allowlisting a domain.** Put exceptions in a separate file, so the update script does not overwrite them:

```bash
sudo tee /etc/unbound/unbound.conf.d/allowlist.conf >/dev/null <<'EOF'
server:
    local-zone: "example-blocked.com." transparent
EOF
sudo unbound-checkconf && sudo systemctl restart unbound
```

The more specific `transparent` zone overrides the blocked entry for that exact domain. Confirm that `unbound-checkconf` accepts the file in your version. If it reports a duplicate zone, move the exception into the same file as the blocklist, after the update script has run.

### Step 4: Make the Pi use only Unbound

Find the netplan file for `wlan0`:

```bash
ls /etc/netplan/
```

Add these lines to the `wlan0` section, keeping your existing Wi-Fi settings:

```yaml
network:
  version: 2
  wifis:
    wlan0:
      # ...existing dhcp4, access-points, etc...
      dhcp4-overrides:
        use-dns: false
      nameservers:
        addresses: [127.0.0.1]
```

Apply it from a LAN SSH session. Applying it over Wi-Fi from a remote VPN session can cut your connection:

```bash
sudo netplan generate && sudo netplan apply
networkctl status wlan0 | grep -i dns     # should show 127.0.0.1
```

The router also advertises a DNS server over IPv6 (router advertisements). Disable that with a networkd drop-in:

```bash
ls /run/systemd/network/                  # confirm the generated wlan0 file name
sudo mkdir -p /etc/systemd/network/10-netplan-wlan0.network.d
sudo tee /etc/systemd/network/10-netplan-wlan0.network.d/dns.conf >/dev/null <<'EOF'
[IPv6AcceptRA]
UseDNS=no
EOF
sudo systemctl restart systemd-networkd
resolvectl status wlan0
```

The DNS servers should now show only `127.0.0.1`.

Verify that the Pi depends only on Unbound:

```bash
sudo systemctl stop unbound
resolvectl query example.com     # should fail
sudo systemctl start unbound
resolvectl query example.com     # should work
```

### Step 5: Clean up the WireGuard file

The hub configuration (`/etc/wireguard/wg0.conf`) should contain only the interface definition and the peers, as shown in [setup_wireguard.md](./setup_wireguard.md). Remove any `PostUp` or `PostDown` lines that run `iptables`. Those lines add broad forwarding rules that bypass ufw. A `PostUp = resolvectl dns ...` line is optional, because netplan already points the Pi at `127.0.0.1`.

Restart WireGuard from a LAN session:

```bash
sudo systemctl restart wg-quick@wg0
```

### Step 6: Configure the firewall (ufw)

Add the new rules first, then remove the old ones, so you are never without access.

```bash
# Management access from the LAN
sudo ufw allow in on wlan0 from 192.168.0.0/24 to any port 22 proto tcp

# Public HTTPS (forwarded from the router)
sudo ufw allow in on wlan0 to any port 443 proto tcp

# Services for WireGuard peers
sudo ufw allow in on wg0 to any port 22 proto tcp
sudo ufw allow in on wg0 to any port 53
sudo ufw allow in on wg0 to any port 80 proto tcp
sudo ufw allow in on wg0 to any port 3000 proto tcp
sudo ufw allow in on wg0 to any port 8765 proto tcp

# Forwarding: peer-to-peer, and WireGuard to the home LAN
sudo ufw route allow in on wg0 out on wg0
sudo ufw route allow in on wg0 out on wlan0
```

Remove the old, broad rules by number, highest first. Check with `sudo ufw status numbered`. Remove:

- `Anywhere on wg0 ALLOW IN` (IPv4 and IPv6);
- `Anywhere on wg0 ALLOW FWD` and `Anywhere on wlan0 ALLOW FWD` (IPv4 and IPv6);
- any `10.8.1.3 443/tcp ... ALLOW FWD` rule;
- the `22/tcp (v6) on wg0 ALLOW IN` rule, which the new rules cover.

Keep the `DENY IN` rules for port 22 from `10.8.0.9` and `10.8.1.0/24`, the `51820/udp` rules, and the new rules.

Set forwarding to default deny, so only the explicit route rules pass traffic:

```bash
sudo sed -i 's/^DEFAULT_FORWARD_POLICY=.*/DEFAULT_FORWARD_POLICY="DROP"/' /etc/default/ufw
sudo ufw reload
```

**NAT (masquerade).** WireGuard clients that reach devices on the home LAN need the Pi's LAN address as the source, so replies come back to the Pi. Edit `/etc/ufw/before.rules` and replace the `*nat` block at the top with:

```
*nat
:PREROUTING ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -s 10.8.0.0/24 -o wlan0 -j MASQUERADE
COMMIT
```

ufw does not remove NAT rules that are no longer in its files, so flush the table before reloading:

```bash
sudo iptables -t nat -F
sudo ufw reload
sudo iptables -t nat -S
```

The output must show one `-A POSTROUTING -s 10.8.0.0/24 -o wlan0 -j MASQUERADE` line. Reloading ufw appends NAT rules without removing old ones, so always flush first.

Check the result:

```bash
sudo ufw status verbose    # Default: deny (incoming), allow (outgoing), deny (routed)
sudo iptables -S FORWARD   # only ufw chains, no wg0 ACCEPT rules
```

### Step 7: Configure nginx

nginx is the single web entry point. It does two things on two ports.

**7a. Local web pages on port 80 (VPN only).** Services listen on `10.8.0.1:80` and are restricted to the VPN subnet. Create `/etc/nginx/sites-available/local`:

```nginx
server {
    listen 10.8.0.1:80;
    listen [fd00:db8:1::1]:80;

    allow 10.8.0.0/24;
    allow fd00:db8:1::/64;
    allow 127.0.0.1;
    deny all;

    server_name camera.home rpi.home;

    location / {
        proxy_pass http://10.8.0.1:8765;     # MotionEye
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Gitea has its own block in [setup_gitea.md](./setup_gitea.md), which proxies `git.home` to `10.8.0.1:3000`. Other local services get the same pattern: one `server` block, the `allow`/`deny` lines, and a `proxy_pass`.

Enable and reload:

```bash
sudo ln -sf /etc/nginx/sites-available/local /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

MotionEye itself is set up in [setup_motioneye.md](./setup_motioneye.md). It listens on `10.8.0.1:8765` only.

**7b. HTTPS passthrough on port 443.** The `stream` module forwards the raw TLS connection to a backend without decrypting it, so the backend terminates TLS. Add this at the top level of `/etc/nginx/nginx.conf`, **after** the `http { ... }` block, and not inside it:

```nginx
stream {
    server {
        listen 443;
        ssl_preread on;
        proxy_pass 10.8.1.3:443;      # the dashboard backend
    }
}
```

To send different hostnames to different backends, replace `proxy_pass` with a map on the requested name (the SNI):

```nginx
stream {
    map $ssl_preread_server_name $backend {
        dashboard.example.com   10.8.1.3:443;
        dictation.example.com   10.8.1.4:443;
        default                 10.8.1.3:443;
    }
    server {
        listen 443;
        ssl_preread on;
        proxy_pass $backend;
    }
}
```

Test and reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo ss -tlnp | grep ':443'
```

`stream` and `http` are separate contexts. Port 443 belongs to `stream`, so no `listen 443` may appear in an `http` block.

The `stream` block never reads the HTTP request. Errors returned by the backend reach the client unchanged. A `502` from the page therefore comes from the backend, or from an `http` block on the same name, and not from `stream` itself.

### Step 8: Configure the router

- Give the Pi a DHCP reservation for `192.168.0.97`.
- Forward public TCP 443 to `192.168.0.97`. Forward nothing else to the Pi. The WireGuard port (UDP 51820) is forwarded to it too, as described in [setup_wireguard.md](./setup_wireguard.md).
- If LAN devices must reach WireGuard peers, add a static route on the router: `10.8.0.0/24 via 192.168.0.97`. Without it, LAN devices cannot reach `10.8.x.x`. The reverse path, from WireGuard to the LAN, still works because of the masquerade rule.

---

## 5. Verification checklist

From a WireGuard client:

- `dig @10.8.0.1 dashboard.home +short` returns `10.8.1.3`.
- `dig @10.8.0.1 example.com +short` returns an address.
- `https://git.home` and `https://camera.home` load (`git.home` through Gitea's port 80 block, `camera.home` through nginx).
- The public HTTPS name loads from mobile data.

On the Pi:

- `resolvectl status wlan0` shows only `127.0.0.1` as DNS.
- `sudo iptables -t nat -S` shows only the `10.8.0.0/24` masquerade rule.
- `sudo iptables -S FORWARD` shows only ufw chains, with no `wg0` ACCEPT rules.
- `sudo ufw status verbose` shows `Default: deny (incoming), allow (outgoing), deny (routed)`.
- Unbound does not send plaintext DNS:

  ```bash
  sudo tcpdump -ni wlan0 'port 53' -c 20   # should show nothing when you query a new name
  sudo tcpdump -ni wlan0 'port 853' -c 10  # should show DoT traffic
  ```

---

## 6. Troubleshooting

**`dig` works, but connections do not**

- Check whether the device's `AllowedIPs` includes the destination. Split tunnels send other traffic directly, so the Pi never sees it.
- Check IPv6. A full tunnel with `::/0` sends IPv6 through the Pi, which does not translate it. Remove `::/0` from `AllowedIPs`, or set `MTU = 1280` if connections stall.
- Some CDNs do not answer `ping`. Test with `curl -sI https://<host>` instead.

**Unbound will not start**

- Run `sudo unbound-checkconf`, then `journalctl -u unbound -b`.
- A common cause is a `local-zone` option placed outside a `server:` section.
- A `redirect` zone accepts data only at its apex. Use `static` for named records instead.

**Unbound starts but listens only on loopback**

- The config did not load, usually because `unbound-checkconf` failed. Fix the error and restart.

**`.home` names do not resolve from the Pi**

- Check `resolvectl status wlan0` and `cat /etc/resolv.conf`. It should point to `127.0.0.53`, which forwards to `127.0.0.1`.

**External HTTPS returns 502 or does not connect**

- Test the backend directly: `curl -vk --resolve dashboard.home:443:10.8.1.3 https://dashboard.home/`.
- Check `/var/log/nginx/error.log`.
- A 502 comes from an HTTP response. `stream` cannot produce one, so check whether the backend, or an `http` block on that name, is responsible.

**Connections from WireGuard peers to the home LAN fail**

- Check that `ufw route allow in on wg0 out on wlan0` exists.
- Check the masquerade rule (`sudo iptables -t nat -S`).
- Check that the device's `AllowedIPs` includes the LAN subnet.

**Private DNS on Android**

- If a phone resolves through the wrong server, check **Settings → Network → Private DNS**.

---

## 7. Maintenance

- **Blocklist:** runs weekly through cron. To run it by hand: `sudo /usr/local/bin/update-blocklist.sh`.
- **Allowlist:** add exceptions to `/etc/unbound/unbound.conf.d/allowlist.conf`.
- **Unbound config:** after any change, run `sudo unbound-checkconf && sudo systemctl restart unbound`.
- **ufw:** after any change, run `sudo ufw reload`, then check `sudo iptables -t nat -S`. Flush the NAT table first if old NAT rules remain.
- **Backups:** keep `~/net-backup/` and copy it off the Pi.

---

## 8. Open items

These were not yet verified when this tutorial was written:

- Confirm the `stream` path works end to end. An earlier attempt returned a 502 that was not yet diagnosed.
- Remove the old `10.8.1.3 443` forward rule from ufw if it still exists.
- Confirm the `wg0.conf` iptables lines are gone and that `DEFAULT_FORWARD_POLICY` is `DROP`.
- Decide on a full tunnel. It needs IPv6 translation (NAT66), or IPv6 removed from the client `AllowedIPs`.
- Pi-hole is not installed. To add its web interface and statistics, move Unbound to `127.0.0.1@5335`, install Pi-hole with Unbound as its upstream, and move the Pi-hole web interface off port 80.

---

## 9. Rollback

Restore the backed-up files (from step 1):

```bash
sudo cp -a ~/net-backup/wireguard/. /etc/wireguard/
sudo cp -a ~/net-backup/ufw/. /etc/ufw/
sudo cp -a ~/net-backup/nginx/. /etc/nginx/
sudo cp -a ~/net-backup/dnsmasq.d/. /etc/dnsmasq.d/
sudo cp ~/net-backup/dnsmasq.conf /etc/dnsmasq.conf
sudo cp ~/net-backup/default-ufw /etc/default/ufw
sudo iptables-restore < ~/net-backup/iptables.rules
sudo ufw reload
sudo systemctl disable --now unbound
sudo systemctl enable --now dnsmasq
sudo systemctl reload nginx
sudo systemctl restart wg-quick@wg0
```

Then remove the netplan `nameservers` lines and run `sudo netplan apply` to restore the router's DNS.
