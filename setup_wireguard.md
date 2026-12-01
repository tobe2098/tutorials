# WireGuard VPN hub on a Raspberry Pi

This tutorial sets up the Pi as a WireGuard hub. Laptops and phones connect to it, use it for DNS, and reach the home LAN and other peers through it. The addresses match the rest of this repository:

| Item | Value |
| --- | --- |
| Pi VPN address | `10.8.0.1/24`, `fd00:db8:1::1/64` on `wg0` |
| Laptop (example) | `10.8.0.2`, `fd00:db8:1::2`, on `wg1` |
| Cluster peer (example) | `10.8.0.9`, with the routed subnet `10.8.1.0/24` behind it |
| Pi LAN address | `192.168.0.97` on `wlan0` (a DHCP reservation on the router) |

The DNS server on the Pi is set up in [setup_local_dnsport.md](./setup_local_dnsport.md). The firewall rules that let the tunnel through are in the same file (section 4, step 6).

## 1. Install and generate keys

On the Pi and on each client:

```bash
sudo apt install wireguard
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
```

Keep `privatekey` secret. Only `publickey` is shared.

## 2. Hub configuration (Pi)

Create `/etc/wireguard/wg0.conf` on the Pi. Replace `SERVER_PRIVATE_KEY` with the contents of its `privatekey` file:

```ini
[Interface]
Address = 10.8.0.1/24, fd00:db8:1::1/64
ListenPort = 51820
PrivateKey = SERVER_PRIVATE_KEY
# No iptables lines here. ufw holds the firewall rules (setup_local_dnsport.md, step 6).

[Peer]
# Laptop
PublicKey = CLIENT_PUBLIC_KEY
AllowedIPs = 10.8.0.2/32, fd00:db8:1::2/128

[Peer]
# Cluster root: it also routes the 10.8.1.0/24 network behind it
PublicKey = CLUSTER_PUBLIC_KEY
AllowedIPs = 10.8.0.9/32, fd00:db8:1::9/128, 10.8.1.0/24
```

Replace the keys. Add one `[Peer]` block per device. A peer's `AllowedIPs` lists the addresses that the Pi should send to that peer. For a router peer, it lists the networks behind it.

Keep the file private, bring the tunnel up, and enable it at boot:

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
sudo systemctl enable --now wg-quick@wg0
sudo wg show
```

The router must forward UDP 51820 to the Pi's LAN address (`192.168.0.97`). See [setup_local_dnsport.md](./setup_local_dnsport.md), section 4, step 8.

### Forwarding between peers and the LAN

The Pi must route packets between tunnel peers and between the tunnel and the home LAN:

```bash
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl --system
```

The firewall must also allow that traffic. Rules for it are in [setup_local_dnsport.md](./setup_local_dnsport.md), section 4, step 6. Without them, packets are dropped even with forwarding on.

## 3. Client configuration

### Option A: NetworkManager (Ubuntu laptop)

Import a config file:

```bash
sudo nmcli connection import type wireguard file /etc/wireguard/wg1.conf
```

### Option B: write the config yourself

Create `/etc/wireguard/wg1.conf` on the laptop:

```ini
[Interface]
Address = 10.8.0.2/24, fd00:db8:1::2/64
PrivateKey = CLIENT_PRIVATE_KEY
DNS = 10.8.0.1

[Peer]
PublicKey = SERVER_PUBLIC_KEY
Endpoint = your-home-address-or-dyndns:51820
AllowedIPs = 10.8.0.0/24, fd00:db8:1::/64, 10.8.1.0/24
PersistentKeepalive = 25
```

- `Endpoint`: your public address or dynamic DNS name, and port 51820.
- `DNS = 10.8.0.1` sends lookups to the Pi. Section 4 explains how to limit that to `.home` names.
- `AllowedIPs` decides which destinations go through the tunnel. The example sends only the VPN subnets and the cluster network. Everything else uses the device's normal connection.
- `0.0.0.0/0, ::/0` sends all traffic through the Pi (a full tunnel). This needs IPv6 translation on the Pi, which this setup does not provide. Keep `::/0` out unless you have it.

Bring it up and test:

```bash
sudo nmcli connection up wg1
sudo wg show
ping 10.8.0.1
```

## 4. Split DNS

Use the Pi's DNS only for the private domain (`.home`), so normal internet lookups keep working. Set a `~` routing domain, which limits the DNS server to that domain:

```bash
sudo nmcli connection modify wg1 ipv4.dns "10.8.0.1"
sudo nmcli connection modify wg1 ipv4.dns-search "~home"
sudo nmcli connection up wg1
```

Quote `"~home"` in zsh. Without the quotes, zsh tries to expand it as a home directory.

If you want every lookup from the laptop to go through the Pi (and its blocklist), set `DNS = 10.8.0.1` without the `~home` domain. Then the tunnel must carry DNS traffic, which it does when `AllowedIPs` includes `10.8.0.1/32`.

## 5. Phones (Android)

- Install the WireGuard app and import the config with `10.8.0.0/24`, `fd00:db8:1::/64` and `10.8.1.0/24` in `AllowedIPs`. Without the last one, the phone reaches `10.8.0.x` but not the cluster.
- Set **Settings → Network → Private DNS** to **Off**. A private DNS hostname set there overrides the tunnel's DNS for every app, and the **Automatic** setting caused problems in testing.

## 6. Troubleshooting

| Symptom | Check |
| --- | --- |
| `wg show` shows no handshake | Router port forward to `192.168.0.97`, the `Endpoint` address, and that the keys match on both sides |
| Tunnel works, names do not resolve | The split-DNS settings in section 4, and `dig @10.8.0.1 rpi.home` |
| Reaches `10.8.0.1` but not a LAN machine or peer | `AllowedIPs` on the client, IP forwarding on the Pi, and the `ufw route` rules |
| Some sites hang, `ping` works | MTU. Set `MTU = 1280` in the `[Interface]` section |
| Connection drops behind NAT | `PersistentKeepalive = 25` on the client |
| Phone resolves through the wrong server | Android **Private DNS** (section 5) |
