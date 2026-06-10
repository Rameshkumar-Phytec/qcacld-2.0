# QCA9377 Driver Setup (`qcacld-2.0`)

This repository contains the `qcacld-2.0` wireless LAN driver customized and verified for Qualcomm QCA9377 USB-based wireless adapters (specifically BLUE bean and RED bean modules).

---

## 1. Verified Target Platform

- **Operating System**: Ubuntu 22.04.5 LTS (Jammy Jellyfish)
- **Kernel Version**: `6.8.0-124-generic` (x86_64)
- **Architecture**: `x86_64`
- **Hardware Module**: Qualcomm QCA9377 USB wireless adapter

---

## 2. Kernel Build & Installation Procedure

### Step 1: Clean and Build the Driver
Build the custom `wlan.ko` kernel module:
```bash
make clean
make
```

### Step 2: Unload Conflicting Mainline Drivers
Before inserting the custom driver, ensure the mainline kernel drivers (`ath10k_usb` and `ath10k_core`) are unloaded, as they conflict with our custom build:
```bash
sudo rmmod ath10k_usb ath10k_core
```

### Step 3: Insert the Custom Driver Module
Insert the newly built module:
```bash
sudo insmod wlan.ko
```

---

## 3. Blacklisting Conflicting Mainline Drivers

To prevent the standard `ath10k` drivers from automatically claiming the USB hardware upon reboot or device insertion, you should permanently blacklist them.

Create or update `/etc/modprobe.d/blacklist-ath10k.conf` with the following content:
```text
blacklist ath10k_usb
blacklist ath10k_core
```

After modifying the blacklist configuration, update the initramfs to apply the changes (this is optional/only required if you want to prevent the driver from loading during early boot, as Ubuntu often packs wireless drivers into the initrd/initramfs):
```bash
sudo update-initramfs -u
```

---

## 4. Firmware Setup & Copy Commands

The driver requires specific firmware and configuration files placed in `/lib/firmware`.

### Required Files Summary
1. `athwlan.bin`: Main firmware execution binary.
2. `fakeboar.bin`: Board-specific calibration data for the USB module.
3. `otp.bin`: One-Time-Programmable firmware containing basic chip configuration and default MAC addresses.
4. `qcom_cfg.ini`: Driver configuration settings optimized for USB operation.
5. `cfg.dat`: Configuration signature file (symlinked to `WCNSS_cfg.dat` in the repository).

---

### Option A: Copying from the Local `Firmware_oem/` Directory (Recommended)
If you have already cached the OEM files in the local `Firmware_oem/` folder, run these commands to install them:

```bash
# 1. Copy the core binaries to /lib/firmware/
sudo cp Firmware_oem/athwlan.bin /lib/firmware/athwlan.bin
sudo cp Firmware_oem/fakeboar.bin /lib/firmware/fakeboar.bin
sudo cp Firmware_oem/otp.bin /lib/firmware/otp.bin

# 2. Create the configuration directory and copy the configuration file
sudo mkdir -p /lib/firmware/wlan
sudo cp Firmware_oem/qcom_cfg.ini /lib/firmware/wlan/qcom_cfg.ini

# 3. Create the symlink for cfg.dat
sudo ln -sf /home/ramesh/ubuntu_driver/qcacld-2.0_1/qcacld-2.0/firmware_bin/WCNSS_cfg.dat /lib/firmware/wlan/cfg.dat
```

---

### Option B: Copying Directly from the Raw OEM Source Package
If you need to retrieve the files fresh from the OEM source package (`qca9377-lea-3-0_qca_oem-*`), use the following commands:

```bash
# 1. Copy the core binaries
sudo cp qca9377-lea-3-0_qca_oem-*/WLAN_firmware/wlan_proc/wlan/fw/target/.output/AR6320/hw.3/bin/athwlan.bin /lib/firmware/athwlan.bin
sudo cp qca9377-lea-3-0_qca_oem-*/meta_build/load_meta/wlan_firmware/usb/fakeboar.bin /lib/firmware/fakeboar.bin
sudo cp qca9377-lea-3-0_qca_oem-*/WLAN_firmware/wlan_proc/wlan/fw/target/.output/AR6320/hw.3/bin/otp.bin /lib/firmware/otp.bin

# 2. Create the configuration directory and copy the configuration file
sudo mkdir -p /lib/firmware/wlan
sudo cp qca9377-lea-3-0_qca_oem-*/meta_build/load_meta/host/wlan_host/usb/qcom_cfg.ini /lib/firmware/wlan/qcom_cfg.ini

# 3. Create the symlink for cfg.dat
sudo ln -sf /home/ramesh/ubuntu_driver/qcacld-2.0_1/qcacld-2.0/firmware_bin/WCNSS_cfg.dat /lib/firmware/wlan/cfg.dat
```
