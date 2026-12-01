# Setting up MotionEye for a USB or network camera

MotionEye is a web interface for the `motion` motion-detection daemon. This tutorial installs it on Ubuntu, so the web page listens only on the WireGuard address `10.8.0.1:8765`. The Nginx proxy in [setup_local_dnsport.md](./setup_local_dnsport.md) serves it from there.

## 1. Disable the stock motion service

`motion` grabs the camera on boot and blocks MotionEye from accessing it. Stop it and prevent it from starting again:

```bash
sudo systemctl disable --now motion
sudo systemctl mask motion
pgrep -a motion   # should print nothing
```

## 2. Install dependencies

```bash
sudo apt update
sudo apt install motion ffmpeg v4l-utils python3-pip python3-dev \
  libssl-dev libcurl4-openssl-dev libjpeg-dev libz-dev
```

Check that the camera is visible:

```bash
v4l2-ctl --list-devices
```

## 3. Install MotionEye

```bash
sudo pip3 install motioneye --break-system-packages
```

Create its configuration and the systemd unit from the samples that the package installs:

```bash
sudo mkdir -p /etc/motioneye
sudo cp /usr/local/share/motioneye/extra/motioneye.conf.sample /etc/motioneye/motioneye.conf
sudo cp /usr/local/share/motioneye/extra/motioneye.systemd-unit-local /etc/systemd/system/motioneye.service
```

Make MotionEye listen only on the VPN address. Edit `/etc/motioneye/motioneye.conf`:

```ini
listen 10.8.0.1
port 8765
```

Start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now motioneye
sudo systemctl status motioneye
```

The MotionEye web interface then answers on `http://10.8.0.1:8765` from the server, and on `http://rpi.home` from a VPN client through Nginx.

> **Order matters:** `10.8.0.1` exists only when the WireGuard tunnel is up. If MotionEye starts before `wg0`, it cannot bind the address. Make the unit start after `wg-quick@wg0.service`, with a drop-in: `sudo systemctl edit motioneye` and `[Unit]` `After=wg-quick@wg0.service`.

## 4. First login

Open the web page. The default account has no password. Set an admin password in **Settings → Accounts** as soon as you log in. Enable the camera under **Settings → Video device**, and configure motion detection and storage to taste.

## 5. Troubleshooting

| Symptom | Check |
| --- | --- |
| Camera not found | `v4l2-ctl --list-devices`, and that `motion` is disabled and masked (step 1) |
| Service fails to bind | `wg0` is not up yet (see the order note in step 3) |
| Page reachable but no video | Camera settings in MotionEye, and that the user runs `motioneye` can access `/dev/video*` |
