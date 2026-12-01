# Setting up your own Ubuntu virtual machine server

This tutorial turns an Ubuntu host into a KVM/libvirt server that can create Ubuntu virtual machines from a cloud image in one command. The machines get a bridged network address, a cloud-init configuration and SSH keys.

## 1. Dependencies

```bash
sudo apt update
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients virt-manager bridge-utils -y
sudo apt install docker.io     # or podman
sudo apt install cloud-image-utils
sudo systemctl enable --now libvirtd
```

On a Raspberry Pi 4 or newer (aarch64), also install the UEFI firmware. Without it there are no UEFI files for the VMs:

```bash
sudo apt install qemu-efi-aarch64
```

Your user needs to be in the `libvirt` group to manage VMs without `sudo`:

```bash
sudo usermod -aG libvirt "$USER"
```

Log out and back in for the group to apply.

## 2. Network bridge (optional but recommended)

With a bridge, the VMs get addresses on your LAN, not on a private NAT network. Check your current connections first:

```bash
nmcli con show
```

Create a bridge `br0` and attach your wired interface (replace `eth0` with yours):

```bash
nmcli con add type bridge ifname br0 con-name br0
nmcli con add type bridge-slave ifname eth0 master br0
nmcli con up br0
```

Optionally disable spanning-tree protocol:

```bash
nmcli con modify br0 bridge.stp no
```

Note: when you bring up `br0`, your connection to the host moves to it. Run this from the console, or be ready to reconnect.

Now define a libvirt network that uses the bridge. Create `/tmp/br0.xml`:

```xml
<network>
  <name>br0</name>
  <forward mode="bridge"/>
  <bridge name="br0" />
</network>
```

```bash
virsh net-define /tmp/br0.xml
virsh net-start br0
virsh net-autostart br0
virsh net-list --all
rm /tmp/br0.xml
```

Allow DHCP and DNS from the VMs to the host, and forward bridged traffic. This keeps the VMs' traffic working with a firewall enabled:

```bash
sudo iptables -I FORWARD -m physdev --physdev-is-bridged -j ACCEPT
sudo iptables -A INPUT -i br0 -p udp -m udp --dport 67 -j ACCEPT
sudo iptables -A INPUT -i br0 -p udp -m udp --dport 53 -j ACCEPT
sudo iptables -A INPUT -i br0 -p tcp -m tcp --dport 53 -j ACCEPT
```

Make the rules persist across reboots:

```bash
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

## 3. Cloud-init seed

The VMs are configured on first boot by cloud-init. The seed is a small ISO built from two files, `user-data` and `meta-data`.

### user-data

Create `~/cloud-init/server1/user-data` with your user, your SSH public key and the network settings. Use `mkpasswd --method=SHA-512` (from the `whois` package) to create the password hash, and put it in `passwd`:

```yaml
#cloud-config
hostname: seed
manage_etc_hosts: true
ssh_pwauth: false
disable_root: true
chpasswd:
  expire: false

users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    shell: /bin/bash
    lock_passwd: false
    passwd: '<SHA-512 hash from mkpasswd>'
    ssh_authorized_keys:
      - ssh-ed25519 AAAA...yourkey you@yourmachine

network:
  version: 2
  ethernets:
    ens3:
      dhcp4: true
```

### meta-data

Create `~/cloud-init/server1/meta-data`:

```yaml
instance-id: seed
local-hostname: seed
```

### Build the ISO

```bash
cloud-localds /var/lib/libvirt/images/server1-seed.iso \
  ~/cloud-init/server1/user-data ~/cloud-init/server1/meta-data
```

## 4. Create a VM with the script

The fast route uses an Ubuntu cloud image rather than an installer ISO. Download the ARM64 (or AMD64) cloud image into `/var/lib/libvirt/images/`. For ARM64 the file is `focal-server-cloudimg-arm64.img`.

The script `make-vm.sh` (below) does everything for one VM:

1. Converts the base image to a qcow2 file for the new VM and resizes it to 20 GB.
2. Copies the UEFI variables file (NVRAM) for the VM.
3. Writes the cloud-init `user-data` and `meta-data`, sets the hostname and a static IP, and builds the seed ISO.
4. Starts the VM with `virt-install`.

Before running it, edit these values in the script:

- `IP` is taken from the second argument.
- `gateway4` and `nameservers` in the network section match your LAN.
- `enp1s0` is the interface name inside the VM. Check it with `ip link` on a VM booted from the same image.
- `passwd` holds the SHA-512 hash of the default password. Replace it with your own hash. Single-quote the hash, and escape every `$` as `\$` if you keep the double-quoted heredoc.
- `ssh_authorized_keys` holds your public keys.

The script enables password login over SSH and root login on the console (`root:ubuntu`), which is convenient for a test lab. Change or remove those lines before exposing the VM to a network you do not trust.

Save it as `make-vm.sh` and make it executable:

```bash
sudo tee ~/make-vm.sh > /dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
trap 'echo "Error on line $LINENO"; exit 1' ERR

if [ $# -ne 2 ]; then
    echo "Usage: $0 <hostname> <IPv4 address>"
    exit 1
fi

VMNAME=$1
IP=$2
IMAGE_DIR="/var/lib/libvirt/images"
NVRAM_VARS="/var/lib/libvirt/qemu/nvram/${VMNAME}_VARS.fd"
BOOT_VARS="/usr/share/AAVMF/AAVMF_VARS.fd"
BASE_IMAGE="${IMAGE_DIR}/focal-server-cloudimg-arm64.img"
TARGET_IMAGE="${IMAGE_DIR}/${VMNAME}.qcow2"
CLOUD_INIT_DIR="/var/lib/libvirt/cloud-init"
SEED_IMAGE="${CLOUD_INIT_DIR}/${VMNAME}-seed.iso"

if [ -f "${TARGET_IMAGE}" ]; then
    echo "Error: VM image ${TARGET_IMAGE} already exists."
    echo "Please choose a different hostname or remove the existing image."
    exit 1
fi

# Copy the base image and resize it
qemu-img convert -O qcow2 ${BASE_IMAGE} ${TARGET_IMAGE}
qemu-img resize ${TARGET_IMAGE} 20G  # Resize to your preferred size

# Prepare NVRAM
mkdir -p /var/lib/libvirt/qemu/nvram/
cp "${BOOT_VARS}" "${NVRAM_VARS}"

# Create cloud-init directories
mkdir -p "${CLOUD_INIT_DIR}"

# Create user-data
cat > /tmp/user-data <<EOD
#cloud-config
debug:
  verbose: true

hostname: ${VMNAME}
manage_etc_hosts: true

users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    home: /home/ubuntu
    lock_passwd: false
    passwd: '<SHA-512 hash from mkpasswd>'
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-ed25519 AAAA...yourkey you@yourmachine
chpasswd:
  expire: false

ssh_pwauth: false
disable_root: false

network:
  version: 2
  ethernets:
    enp1s0:
      dhcp4: false
      addresses:
        - ${IP}/24
      gateway4: 192.168.0.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]

# Console setup
bootcmd:
  - echo 'ttyAMA0' >> /etc/securetty
  - echo 'console=ttyAMA0' >> /etc/default/grub
  - echo 'GRUB_TERMINAL="console serial"' >> /etc/default/grub
  - echo 'GRUB_SERIAL_COMMAND="serial --speed=115200"' >> /etc/default/grub

runcmd:
  - sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/g' /etc/ssh/sshd_config
  - systemctl restart sshd
  - update-grub
  - systemctl enable serial-getty@ttyAMA0.service
  - systemctl start serial-getty@ttyAMA0.service
  - sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
  - echo "root:ubuntu" | chpasswd
  - echo 'GRUB_CMDLINE_LINUX="console=tty1 console=ttyAMA0,115200n8"' > /etc/default/grub.d/local.conf
  - update-grub
EOD

# Create meta-data
cat > /tmp/meta-data <<EOD
instance-id: ${VMNAME}
local-hostname: ${VMNAME}
EOD

# Create the cloud-init ISO (NoCloud datasource)
cloud-localds -v "${SEED_IMAGE}" /tmp/user-data /tmp/meta-data

echo "VM image prepared: ${TARGET_IMAGE}"
echo "Cloud-init ISO created: ${SEED_IMAGE}"

# Start the VM
virt-install \
  --name ${VMNAME} \
  --memory 2048 \
  --vcpus 2 \
  --arch aarch64 \
  --os-variant ubuntu20.04 \
  --machine virt \
  --import \
  --disk path=${TARGET_IMAGE},format=qcow2 \
  --disk path=${SEED_IMAGE},device=cdrom \
  --network bridge=br0 \
  --graphics none \
  --console pty,target_type=serial \
  --boot loader=/usr/share/AAVMF/AAVMF_CODE.fd,nvram=${NVRAM_VARS},loader.readonly=yes,loader.type=pflash \
  --noautoconsole

# Clean up
rm /tmp/user-data /tmp/meta-data

echo "VM '${VMNAME}' created successfully."
echo "You can connect to the console with: 'virsh console ${VMNAME}'"
echo "Default login: ubuntu / ubuntu"
EOF
sudo chmod +x ~/make-vm.sh
```

> The script above uses `EOD` as the heredoc terminator inside the file, so the `EOF` wrapper of this tutorial stays intact.

Then run it with the hostname and a free LAN address:

```bash
sudo ~/make-vm.sh server1 192.168.0.50
```

Duplicating and compressing the image takes a while. When it finishes, SSH in with your key:

```bash
ssh ubuntu@192.168.0.50
```

If you cannot log in right after the first boot, reboot the VM once. To start it automatically with the host, use `virsh autostart <name>`.

## 5. Manual install (legacy)

These examples install from an ISO instead of a cloud image. Use them if you need a specific installer. The `--osinfo` option of the arm64 example was incomplete in earlier notes, so the cloud-image route above is preferred.

Ubuntu 24.04 on x86_64:

```bash
sudo virt-install \
  --name ubuntu2404 \
  --ram 4096 \
  --vcpus 2 \
  --os-variant ubuntu24.04 \
  --location /var/lib/libvirt/images/isos/ubuntu-24.04.2-live-server-amd64.iso,kernel=casper/vmlinuz,initrd=casper/initrd \
  --disk size=20,path=/var/lib/libvirt/images/ubuntu2404.qcow2,format=qcow2 \
  --network network=br0 \
  --graphics none \
  --console pty,target_type=serial \
  --extra-args="console=ttyS0,115200n8"
```

Ubuntu 20.04 on ARM64 (Raspberry Pi), which needs the UEFI firmware. Copy `AAVMF_VARS.fd` to the NVRAM location first:

```bash
sudo cp /usr/share/AAVMF/AAVMF_VARS.fd /var/lib/libvirt/qemu/nvram/ubuntu200_VARS.fd

sudo virt-install \
  --name ubuntu200 \
  --ram 2048 \
  --vcpus 2 \
  --arch aarch64 \
  --machine virt \
  --location /var/lib/libvirt/isos/ubuntu-20.04.5-live-server-arm64.iso,kernel=casper/vmlinuz,initrd=casper/initrd \
  --disk size=20,path=/var/lib/libvirt/images/ubuntu200.qcow2,format=qcow2 \
  --network network=br0 \
  --graphics none \
  --console pty,target_type=serial \
  --boot loader=/usr/share/AAVMF/AAVMF_CODE.fd,nvram=/var/lib/libvirt/qemu/nvram/ubuntu200_VARS.fd,loader.readonly=yes,loader.type=pflash \
  --extra-args="console=ttyS0,115200n8" \
  --noautoconsole
```

Then go through the installer over the console (`virsh console ubuntu200`).

## 6. Useful commands

```bash
virsh list --all                      # all VMs and their state
virsh console <vmname>                # serial console (Ctrl+] to leave)
virsh autostart <vmname>              # start with the host
virsh undefine <vmname> --nvram --remove-all-storage --snapshots-metadata   # delete a VM and its disks
```

The last command is destructive: it removes the VM's disks. Check the name first.
