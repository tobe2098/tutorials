# Connecting and configuring networks with nmcli

`nmcli` is the NetworkManager command-line client. This tutorial covers the commands you need most often, on Ubuntu Server or desktop.

## List connections and devices

```bash
nmcli connection show          # saved connection profiles
nmcli device status            # interfaces and whether they are connected
```

## Connect to Wi-Fi

```bash
nmcli device wifi list
sudo nmcli device wifi connect "SSID" password "password"
```

Quote the SSID and password. Special characters are fine inside double quotes, except `"` and `$`, which must be escaped.

The profile is saved, so the connection comes back after a reboot. To see the saved password:

```bash
sudo nmcli -s connection show "SSID" | grep psk
```

## Bring a connection up or down

```bash
sudo nmcli connection up "SSID"
sudo nmcli connection down "SSID"
```

## Set a static IP address

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual ipv4.addresses 192.168.0.50/24 \
  ipv4.gateway 192.168.0.1 ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli connection up "Wired connection 1"
```

Change the connection name to match `nmcli connection show`.

## Split DNS for a WireGuard tunnel

When the connection is a WireGuard tunnel (`wg1` in this repository's examples), you may want only one domain to go through it. Set the DNS server and limit it with a `~` routing domain:

```bash
sudo nmcli connection modify wg1 ipv4.dns "10.8.0.1"
sudo nmcli connection modify wg1 ipv4.dns-search "~home"
sudo nmcli connection up wg1
```

Always quote `"~home"` in zsh, which would otherwise try to expand `~home` as a home directory.

The complete setup, including the DNS server on the other side, is in [setup_local_dnsport.md](./setup_local_dnsport.md).

## Troubleshooting

```bash
journalctl -u NetworkManager -n 50   # recent NetworkManager messages
nmcli -f GENERAL.STATE,IP4.ADDRESS device show <interface>
```
