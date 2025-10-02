
# Arch Linux Installation Guide

This repository is designed to help users install a basic Arch Linux system, understand its components, and practice Linux setup. This is intended for IT professionals, recruiters, and anyone interested in learning Linux from the ground up.

## Why I Did This

I chose Arch Linux as my first distro in 2018 to gain a deep understanding of Linux. This guide demonstrates setup from disk partitioning, networking, bootloaders, to package management, giving a hands-on understanding of the OS.

## Requirements

- A PC or VM with internet access (Ethernet or Wi-Fi)
- Arch Linux ISO
- USB drive for bootable installation media

## Setting Up Wi-Fi

If you do not have Ethernet, connect to Wi-Fi during installation using `iwctl`:

```bash
# Start iwd interactive mode
iwctl

# Inside iwctl prompt:
device list
station <device_name> scan
station <device_name> get-networks
station <device_name> connect <SSID>
exit
```

## Partitioning the Disk

Use `cfdisk` to partition your disk for EFI systems:

```bash
cfdisk /dev/sda
```

- Create EFI system partition (~512MB, FAT32)
- Create root partition (mounted to `/`)

Example mount commands:

```bash
mkfs.fat -F32 /dev/sda1  # EFI partition
mkfs.ext4 /dev/sda2       # Root partition
mount /dev/sda2 /mnt
mkdir -p /mnt/boot/efi
mount /dev/sda1 /mnt/boot/efi
```

## Verify Partitions

```bash
lsblk
```

## Installing Base System

Install essential packages including Linux kernel, firmware, editors, networking tools, and firewall:

```bash
sudo pacstrap /mnt base base-devel linux linux-firmware sof-firmware man-db grub efibootmgr vim nano networkmanager firewalld sudo
```

## Configure the System

Generate `fstab`:

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

Change root into the installed system:

```bash
arch-chroot /mnt
```

Set the time zone:

```bash
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
hwclock --systohc
```

Configure locale:

```bash
echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

Set hostname:

```bash
echo "myarch" > /etc/hostname
```

Enable NetworkManager and firewall:

```bash
systemctl enable NetworkManager
systemctl enable firewalld
```

## Install and Configure GRUB

```bash
grub-install /dev/sda
grub-mkconfig -o /boot/grub/grub.cfg
```

## Exit and Reboot

```bash
exit
umount -R /mnt
reboot
```

## Suggested Desktop Environments / Window Managers

- **Desktop Environments:** XFCE, GNOME, KDE  
- **Window Managers:** Qtile, Hyprland, Awesome  
- **Display Managers (for WMs):** LightDM, SDDM, GDM
