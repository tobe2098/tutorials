# Changing performance profiles on Alienware laptops

This tutorial shows how to switch the platform performance profile of a modern Alienware laptop on Linux, using the `alienware-wmi` driver and the kernel `platform-profile` interface. It includes two scripts to toggle between profiles.

## 1. Enable the alienware-wmi profiles

The profile control depends on the `alienware-wmi` driver. Check that it is loaded:

```bash
lsmod | grep alienware-wmi
```

If it is loaded, tell the driver to expose the platform profile. Add this line to `/etc/modprobe.d/alienware-wmi.conf` (create the file if it does not exist):

```
options alienware-wmi force_platform_profile=1
```

Reload the driver:

```bash
sudo modprobe -r alienware-wmi
sudo modprobe alienware-wmi
```

Check that it worked. This prints the name of the profile device owned by the driver:

```bash
grep -l "alienware-wmi" /sys/class/platform-profile/platform-profile-*/name
```

## 2. Read and change the profile

The active profile is in the `profile` file of the folder found above (the `platform-profile-N` folder). The options are in the `choices` file of the same folder:

```bash
cat /sys/class/platform-profile/platform-profile-*/choices
cat /sys/class/platform-profile/platform-profile-*/profile
```

To change it by hand, write one of the choices as root:

```bash
echo "performance" | sudo tee /sys/class/platform-profile/platform-profile-0/profile
```

Replace `platform-profile-0` with the folder you found in step 1 if it differs.

The fan curve and individual fan boost values cannot be changed this way. The profile controls them as a whole.

## 3. Toggle scripts

These two scripts set the `performance` and `balanced-performance` profiles. They are the ones I find most useful. Edit the folder path if yours is not `platform-profile-0`.

`balanced.sh`:

```bash
sudo tee /usr/local/bin/alienware-balanced > /dev/null <<'EOF'
#!/bin/bash
echo "balanced-performance" > /sys/class/platform-profile/platform-profile-0/profile
EOF
sudo chmod +x /usr/local/bin/alienware-balanced
```

`performance.sh`:

```bash
sudo tee /usr/local/bin/alienware-performance > /dev/null <<'EOF'
#!/bin/bash
echo "performance" > /sys/class/platform-profile/platform-profile-0/profile
EOF
sudo chmod +x /usr/local/bin/alienware-performance
```

Both scripts write to the profile file, so they must run as root. Run them with `sudo`:

```bash
sudo alienware-performance
sudo alienware-balanced
```

To allow them without a password prompt, add a sudoers rule with `sudo visudo -f /etc/sudoers.d/alienware` and the line `%sudo ALL=(root) NOPASSWD: /usr/local/bin/alienware-balanced, /usr/local/bin/alienware-performance`.

## 4. Check what your model supports

Profile names differ by model. Run the `choices` command above to see yours, and you can write your own scripts for any of them.
