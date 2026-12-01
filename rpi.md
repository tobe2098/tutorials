# Raspberry Pi setup

This tutorial prepares a Raspberry Pi running Ubuntu Server for remote use: updates, a usable shell, and Wi-Fi.

## 1. Flash the operating system

Use the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to write **Ubuntu Server** to the SD card or SSD. In the imager's advanced options:

- Set the hostname.
- Enable SSH with your public key (or password, for the first boot only).
- Set the Wi-Fi network if you use Wi-Fi.

Boot the Pi and connect with `ssh ubuntu@<hostname>.local` or the IP address from your router.

## 2. Update the system

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

## 3. Install a shell

```bash
sudo apt install zsh -y
chsh -s "$(which zsh)"
```

Log out and back in for the change to take effect.

## 4. Wi-Fi

With NetworkManager, connect from the command line. See [nmcli.md](./nmcli.md) for the full set of commands. The short version:

```bash
nmcli device wifi list
sudo nmcli device wifi connect "YOUR_SSID" password "YOUR_PASSWORD"
```

Wi-Fi is not needed if the Pi is on Ethernet.

## 5. Next steps

- Harden SSH: [ssh_server.md](./ssh_server.md) and [ssh_key_lifecycle.md](./ssh_key_lifecycle.md).
- Run a camera: [setup_motioneye.md](./setup_motioneye.md).
- Reach it from outside your LAN: [setup_wireguard.md](./setup_wireguard.md).
