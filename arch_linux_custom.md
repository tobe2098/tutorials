# Arch Linux Install: Encrypted ext4, netctl, rEFInd + awesome

Nov 21, 2026 · @Antoni

## Overview

This is the path that got a clean `mkinitcpio -P` build with the `encrypt` hook: three partitions, LUKS on root only, ext4 everywhere, rEFInd instead of GRUB or systemd-boot, and netctl for networking. Replace `/dev/sdX` with your disk throughout (on NVMe the partitions are `/dev/nvme0n1p1`, `p2`, `p3`).

| Partition | Size | Format | Mount point | Encrypted |
| --- | --- | --- | --- | --- |
| `/dev/sdX1` (EFI System) | 512 MiB | FAT32 | `/boot/efi` | No |
| `/dev/sdX2` (boot) | 512 MiB | ext4 | `/boot` | No |
| `/dev/sdX3` (root) | rest of disk | LUKS → ext4 | `/` | Yes |

Boot order at power-on:

1. UEFI firmware loads rEFInd from the EFI partition.
2. rEFInd reads the kernel and initramfs from the ext4 `/boot` partition.
3. The `encrypt` hook in the initramfs asks for your passphrase and opens `cryptroot`.
4. The system mounts `/dev/mapper/cryptroot` as `/` and boots.

Three fixes compared with the first draft I gave you are marked **Fix** below: the microcode line in rEFInd, the dhcpcd service clashing with netctl, and the firmware warning name.

## Part 1: Partitions, encryption, filesystems

Boot the Arch ISO and confirm UEFI mode (this must list files):

```bash
ls /sys/firmware/efi/efivars
```

Get online. Wired usually works by itself; for Wi-Fi on the ISO use `iwctl`:

```bash
iwctl
# inside iwctl:
device list
station wlan0 scan
station wlan0 get-networks
station wlan0 connect "YOUR_SSID"
exit

ping -c 3 archlinux.org
timedatectl set-ntp true
```

Partition the disk with `fdisk /dev/sdX`:

```
g                         # new GPT table
n, 1, Enter, +512M        # EFI
t, 1, 1                   # type: EFI System
n, 2, Enter, +512M        # boot
n, 3, Enter, Enter        # root, rest of disk
w                         # write
```

Encrypt root and open it:

```bash
cryptsetup luksFormat /dev/sdX3     # type YES, then the passphrase
cryptsetup open /dev/sdX3 cryptroot
```

Create the filesystems:

```bash
mkfs.fat -F32 /dev/sdX1
mkfs.ext4 /dev/sdX2
mkfs.ext4 /dev/mapper/cryptroot
```

Mount them in this order (root, then boot, then EFI inside boot):

```bash
mount /dev/mapper/cryptroot /mnt
mount --mkdir /dev/sdX2 /mnt/boot
mount --mkdir /dev/sdX1 /mnt/boot/efi
```

## Part 2: Base system and configuration

Install the base system. Use `intel-ucode` on an Intel CPU, `amd-ucode` on AMD:

```bash
pacstrap -K /mnt base base-devel linux linux-firmware intel-ucode \
  netctl dhcpcd wpa_supplicant dialog vim nano sudo

genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

Check `/etc/fstab` has three entries: `/`, `/boot` and `/boot/efi`.

Time, locale, hostname (adjust region and locale to yours):

```bash
ln -sf /usr/share/zoneinfo/Europe/Berlin /etc/localtime
hwclock --systohc

vim /etc/locale.gen          # uncomment en_US.UTF-8 UTF-8 (and de_DE.UTF-8 if wanted)
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "KEYMAP=de-latin1" > /etc/vconsole.conf   # only for a German keyboard

echo "myhostname" > /etc/hostname
```

Add to `/etc/hosts`:

```
127.0.0.1   localhost
::1         localhost
127.0.1.1   myhostname.localdomain myhostname
```

Root password, your user, and sudo:

```bash
passwd
useradd -m -G wheel -s /bin/bash yourname
passwd yourname
EDITOR=vim visudo            # uncomment: %wheel ALL=(ALL:ALL) ALL
```

Setting `KEYMAP` in `/etc/vconsole.conf` matters here: the `keymap` hook copies it into the initramfs, so the passphrase prompt uses your layout.

## Part 3: initramfs with the encrypt hook

This is the step your screenshot confirmed: the build ends with "Initcpio image generation successful". Edit `/etc/mkinitcpio.conf` and set the `HOOKS` line exactly like this (`encrypt` must come after `block` and before `filesystems`):

```
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block encrypt filesystems fsck)
```

Build it:

```bash
mkinitcpio -P
```

Two warnings are expected and harmless:

| Warning | Meaning | Action |
| --- | --- | --- |
| `consolefont: no font found in configuration` | No `FONT=` set in `/etc/vconsole.conf` | Ignore, or add e.g. `FONT=ter-v16n` after installing `terminus-font` |
| `Possibly missing firmware for module: 'qat_6xxx'` | Firmware for Intel QuickAssist, a server crypto accelerator a laptop doesn't have | Ignore |

**Fix:** I misread the second warning earlier as an AST graphics module; it is `qat_6xxx`, and there is nothing to install for it.

The `microcode` hook bakes the CPU microcode into `initramfs-linux.img` (the "Early uncompressed CPIO image" line in your output). That is why the bootloader entry below no longer loads `intel-ucode.img` separately.

## Part 4: rEFInd bootloader

Install rEFInd to the EFI partition. Because `/boot` is ext4, `refind-install` also copies rEFInd's ext4 driver so it can read your kernel:

```bash
pacman -S refind efibootmgr
refind-install
```

Append the LUKS partition's UUID to the config file, so you don't have to type it by hand:

```bash
blkid -s UUID -o value /dev/sdX3 >> /boot/refind_linux.conf
vim /boot/refind_linux.conf
```

Replace the file's contents with these two lines, putting that UUID where it says `YOUR-UUID`:

```
"Boot normally"  "cryptdevice=UUID=YOUR-UUID:cryptroot root=/dev/mapper/cryptroot rw initrd=initramfs-linux.img"
"Boot to console" "cryptdevice=UUID=YOUR-UUID:cryptroot root=/dev/mapper/cryptroot rw initrd=initramfs-linux.img systemd.unit=multi-user.target"
```

**Fix:** the first draft also loaded `initrd=amd-ucode.img`. Your initramfs already contains the microcode, so drop it. The UUID is the one of the encrypted partition `/dev/sdX3`, not of `/dev/mapper/cryptroot`.

The second entry skips the graphical login. It is your way back in if X or LightDM breaks later: in rEFInd, highlight the kernel and press F2 (or Insert) to pick it.

No `refind_linux.conf` in `/boot`, or a typo in the UUID, is the most common reason for a "cannot find root" drop to the emergency shell.

## Part 5: netctl networking

**Fix:** do not run `systemctl enable dhcpcd`. netctl starts dhcpcd itself for each profile; a separately enabled dhcpcd service fights it for the interface. If you already enabled it, undo it:

```bash
systemctl disable dhcpcd
```

Find your interface names (wired is usually `enp...`, wireless `wlp...`):

```bash
ip link
```

Wired profile:

```bash
cp /etc/netctl/examples/ethernet-dhcp /etc/netctl/wired
vim /etc/netctl/wired          # set Interface=enp0s25 (yours)
netctl enable wired
```

Wireless profile:

```bash
cp /etc/netctl/examples/wireless-wpa /etc/netctl/home-wifi
chmod 600 /etc/netctl/home-wifi   # it holds your Wi-Fi password
vim /etc/netctl/home-wifi
```

```
Description='Home Wi-Fi'
Interface=wlp3s0
Connection=wireless
Security=wpa
ESSID='YourNetworkName'
IP=dhcp
Key='YourPassword'
```

```bash
netctl enable home-wifi
```

`netctl enable` works inside the chroot, so both profiles can be set up before the first reboot. Leave `iwd`, NetworkManager and systemd-networkd uninstalled or disabled so nothing else claims the interfaces.

Daily commands: `netctl list`, `netctl start <profile>`, `netctl stop <profile>`, `netctl status <profile>`, and `journalctl -xe` when a profile fails.

## Part 6: Xorg, awesome, Alacritty and a minimal login

Do this after the first successful boot, logged in as your user with the network up. The login screen is [LightDM](https://wiki.archlinux.org/title/LightDM) with its GTK greeter: a small graphical login window, trimmed down below to a dark background, a clock and a power button.

Install everything:

```bash
sudo pacman -Syu
sudo pacman -S xorg-server mesa awesome alacritty lightdm lightdm-gtk-greeter ttf-dejavu
```

Graphics driver: Intel and AMD need only `mesa` (already above). For an NVIDIA card add `nvidia-open`.

Tell LightDM which greeter to use and make awesome the default session. In `/etc/lightdm/lightdm.conf`, find the `[Seat:*]` section and set (uncomment) these two lines:

```
[Seat:*]
greeter-session=lightdm-gtk-greeter
user-session=awesome
```

For the minimal look, replace the contents of `/etc/lightdm/lightdm-gtk-greeter.conf` with:

```
[greeter]
background = #1e1e1e
font-name = DejaVu Sans 11
hide-user-image = true
clock-format = %H:%M
indicators = ~spacer;~clock;~spacer;~power
```

Then enable LightDM:

```bash
sudo systemctl enable lightdm.service
```

Give awesome your own config and make Alacritty its terminal:

```bash
mkdir -p ~/.config/awesome
cp /etc/xdg/awesome/rc.lua ~/.config/awesome/
sed -i 's/^terminal = "xterm"/terminal = "alacritty"/' ~/.config/awesome/rc.lua
```

Optional minimal Alacritty config at `~/.config/alacritty/alacritty.toml`:

```toml
[font]
size = 11.0
normal = { family = "DejaVu Sans Mono" }

[window]
padding = { x = 6, y = 6 }
```

For a German keyboard in X (run once, after booting normally):

```bash
sudo localectl set-x11-keymap de
```

Reboot. Unlock the disk, then the LightDM window appears: type your password and press Enter. awesome is picked already; the session icon in the top bar switches sessions if you add more later.

First keys in awesome (Mod = the Windows/Super key):

| Keys | Action |
| --- | --- |
| Mod + Enter | Open Alacritty |
| Mod + r | Run a command |
| Mod + j / k | Focus next / previous window |
| Mod + Shift + c | Close window |
| Mod + Ctrl + r | Reload awesome config |
| Mod + Shift + q | Log out back to LightDM |
| Mod + s | Show all shortcuts |

Every greeter option (theme, icon theme, a background image instead of a colour) is explained in `man lightdm-gtk-greeter`; the graphical tool `lightdm-gtk-greeter-settings` does the same if you prefer clicking.

## Troubleshooting and recovery

Get back into the installed system from the USB stick:

```bash
cryptsetup open /dev/sdX3 cryptroot
mount /dev/mapper/cryptroot /mnt
mount /dev/sdX2 /mnt/boot
mount /dev/sdX1 /mnt/boot/efi
arch-chroot /mnt
```

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| rEFInd not in the firmware boot menu | `refind-install` ran without the ESP mounted at `/boot/efi` | Chroot, check `mount`, rerun `refind-install` |
| rEFInd shows no Linux kernel | ext4 driver missing | Check `/boot/efi/EFI/refind/drivers_x64/ext4_x64.efi` exists; rerun `refind-install` |
| No passphrase prompt, drops to emergency shell | `encrypt` hook missing or wrong UUID | Check `HOOKS`, run `mkinitcpio -P`, compare `blkid /dev/sdX3` with `refind_linux.conf` |
| Passphrase rejected | Wrong keyboard layout at the prompt | Set `KEYMAP` in `/etc/vconsole.conf`, run `mkinitcpio -P` |
| No network after boot | Wrong interface name, or dhcpcd service also enabled | `ip link`, fix `Interface=`, `systemctl disable dhcpcd`, `netctl start <profile>` |
| Black screen or text console instead of LightDM | Greeter not installed or `greeter-session` not set | Ctrl+Alt+F2, log in, check `/etc/lightdm/lightdm.conf`, read `/var/log/lightdm/lightdm.log` |
| Login returns straight to LightDM | awesome or X fails to start | Ctrl+Alt+F2, log in, read `~/.xsession-errors` and `/var/log/lightdm/` |

If the graphical login loops, pick the "Boot to console" entry in rEFInd (F2 on the kernel), log in, and fix it from there.
