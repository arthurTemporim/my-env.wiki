# Arch Linux Installation Guide

This guide installs Arch Linux step by step on an **NVMe SSD**, next to **Windows** (dual boot). It uses:

- **btrfs** with snapshots, so a bad update can be undone from the boot menu.
- **GRUB**, **GNOME** (Wayland), **PipeWire** and **zram**.

At the end there is a troubleshooting section for problems I've run into.

## Contents

- [Two ways to install](#two-ways-to-install) · [Conventions](#conventions) · [References](#references)
- **By hand, always:**
  [1. Before you start (in Windows)](#1-before-you-start-in-windows) ·
  [2. USB stick](#2-create-the-usb-stick) ·
  [3. Live ISO](#3-boot-the-live-iso) ·
  [4. Partitions](#4-partition-the-disk) ·
  [5. Format](#5-format-the-partitions) ·
  [6. Subvolumes and mount](#6-create-btrfs-subvolumes-and-mount) ·
  [7. Base system](#7-install-the-base-system) ·
  [8. fstab](#8-generate-fstab) ·
  [9. chroot](#9-enter-the-new-system-chroot)
- **Then pick one:** [10. Path A: script](#10-path-a-run-the-script) or [11. Path B: by hand](#11-path-b-configure-by-hand)
- [12. Reboot and first boot](#12-reboot-and-first-boot) · [Troubleshooting](#troubleshooting)

## Two ways to install

Steps **1 to 9** (partitioning, formatting, `pacstrap`) are always done by hand. They depend on your disk, and a mistake there can erase Windows, so no script does them.

After `arch-chroot` you pick one path:

- **Path A, the script.** [`arch/install.sh`](https://github.com/arthurTemporim/my-env/blob/main/arch/install.sh) asks a few questions in a form, then does everything else unattended.
- **Path B, by hand.** The same steps written as commands, in the same order and with the same packages.

Each script component maps to one section of Path B:

| Script component | Section in Path B | What it does |
|---|---|---|
| *(always)* | [11.1](#111-pacman-configuration) | Pacman config + keyring |
| `pacman` | [11.1](#111-pacman-configuration) | Color, ILoveCandy, multilib |
| `mirrors` | [11.2](#112-mirrors-reflector) | Fastest mirrors with reflector |
| *(always)* | [11.3](#113-system-upgrade) – [11.8](#118-git) | Upgrade, time, locale, keyboard, base packages, users, yay, git |
| `nvidia` | [11.9](#119-nvidia-driver) | NVIDIA driver |
| `gnome` | [11.10](#1110-gnome-desktop) | GNOME + GDM |
| `audio` | [11.11](#1111-audio-and-bluetooth) | PipeWire + Bluetooth |
| `fonts` | [11.12](#1112-fonts) | Fonts |
| `cli` | [11.13](#1113-cli-tools) | CLI tools |
| `apps` | [11.14](#1114-desktop-apps) | Desktop apps |
| `vbox` | [11.15](#1115-virtualbox) | VirtualBox |
| `zoom`, `spotify`, `pycharm` | [11.16](#1116-zoom-spotify-pycharm) | Zoom, Spotify, PyCharm |
| `docker` | [11.17](#1117-docker) | Docker |
| `python` | [11.18](#1118-python) | pyenv + virtualenvwrapper + uv |
| `power` | [11.19](#1119-power-profiles) | Power profiles |
| `firewall` | [11.20](#1120-firewall) | ufw |
| `maint` | [11.21](#1121-maintenance-timers) | TRIM, cache cleanup, btrfs scrub |
| `dotfiles` | [11.22](#1122-dotfiles) | bashrc, aliases, vimrc |
| `zram` | [11.23](#1123-zram) | Compressed swap in RAM |
| `snapshots` | [11.24](#1124-snapshots-timeshift--grub-btrfs) | Timeshift + grub-btrfs |
| *(always)* | [11.25](#1125-initramfs) | mkinitcpio |
| `grub` | [11.26](#1126-grub-bootloader--dual-boot) | GRUB + Windows entry |

## Conventions

- `#` means "run as **root**" and `$` means "run as your **normal user**". Don't type the `#` or `$`.
- My values are used throughout: user `arthur`, hostname `tempoarch`, timezone `America/Sao_Paulo` and an ABNT2 keyboard. Change them to yours.
- **Partitions are stored in shell variables**, set once in [step 4](#4-partition-the-disk) and used in every later command:

  ```sh
  ESP=/dev/nvme0n1p1    # EFI partition (the one Windows already has)
  SWAP=/dev/nvme0n1p5   # new swap partition
  ROOT=/dev/nvme0n1p6   # new btrfs partition
  ```

  These numbers are only an example. **Check yours with `lsblk`.**

> 💡 **How NVMe disks are named**
>
> In `/dev/nvme0n1p1`, `nvme0` is the first NVMe controller, `n1` is namespace 1 (in practice, the disk) and `p1` is partition 1. The whole disk is `/dev/nvme0n1`.
>
> SATA and USB disks use the old scheme instead: `/dev/sda` is the disk and `/dev/sda1` its first partition. So on this machine the USB stick is still `/dev/sdX`.

## References

- [Arch Wiki: Installation guide](https://wiki.archlinux.org/title/Installation_guide), the official source
- [Arch Wiki: Installation guide (Português)](https://wiki.archlinux.org/title/Installation_guide_(Portugu%C3%AAs))
- [Arch Wiki: Dual boot with Windows](https://wiki.archlinux.org/title/Dual_boot_with_Windows)
- [Arch Wiki: Btrfs](https://wiki.archlinux.org/title/Btrfs)
- [Viva o Linux: Arch Linux, instalação sem complicação](https://www.vivaolinux.com.br/artigo/Arch-Linux-Instalacao-sem-complicacao)
- [Viva o Linux: Arch Linux, instalação completa](https://www.vivaolinux.com.br/artigo/Arch-Linux-Instalacao-completa)

---

## 1. Before you start (in Windows)

Do these in Windows **before** booting the USB stick:

1. **Make room for Linux.** Open *Disk Management*, right-click `C:` and choose *Shrink Volume*. Leave the new space **unallocated**: don't create a partition there.
2. **Turn off Fast Startup.** Go to *Control Panel → Power Options → Choose what the power buttons do*. With Fast Startup on, Windows doesn't really shut down. It leaves its partitions "in use", which can damage files if Linux writes to them.
3. **BitLocker.** If `C:` is encrypted, write down the **recovery key** first (in your Microsoft account, or `manage-bde -protectors -get C:`). Changing boot settings can make Windows ask for it.
4. **Firmware (BIOS/UEFI) settings.** Turn off **Secure Boot**: the GRUB we install isn't signed. Make sure the machine boots in **UEFI** mode, not "Legacy/CSM".

> 💡 **What are UEFI and GPT?**
>
> **UEFI** is the firmware that starts your computer. It replaced the old **BIOS**. UEFI loads boot programs (`.efi` files) from a small FAT32 partition, the **ESP** (EFI System Partition).
>
> **GPT** is the partition table format used with UEFI. It replaced **MBR**, which allowed only 4 primary partitions and disks up to 2 TiB.
>
> Windows 11 needs UEFI + GPT, so a dual-boot machine is almost always set up this way. See [UEFI](https://wiki.archlinux.org/title/Unified_Extensible_Firmware_Interface) and [EFI system partition](https://wiki.archlinux.org/title/EFI_system_partition).

## 2. Create the USB stick

1. Download the ISO from [archlinux.org/download](https://archlinux.org/download/) and check it against the `sha256sums.txt` from the same page:

   ```sh
   $ sha256sum archlinux-*.iso
   ```

2. Plug in the stick and **find its name**. Look at the size column so you don't pick your SSD:

   ```sh
   $ lsblk
   ```

3. Write the ISO to the stick. Use the **whole device** (`/dev/sdX`), not a partition (`/dev/sdX1`). This erases the stick:

   ```sh
   $ sudo dd bs=4M if=archlinux-*.iso of=/dev/sdX conv=fsync oflag=direct status=progress
   ```

   From Windows, use [Rufus](https://rufus.ie) in *DD image* mode instead. More options: [USB flash installation medium](https://wiki.archlinux.org/title/USB_flash_installation_medium).

## 3. Boot the live ISO

Boot from the USB stick (the boot menu key is usually F12, F8 or Esc). You land in a root shell (`zsh`).

```sh
# loadkeys br-abnt2          # Brazilian ABNT2 keyboard
# rmmod pcspkr               # turn off the annoying beep
# cat /sys/firmware/efi/fw_platform_size
```

The last command must print `64`. If it says "No such file or directory", you booted in Legacy/BIOS mode: fix it in the firmware settings and boot again.

**Internet.** Ethernet works out of the box. For Wi-Fi, use `iwctl`:

```sh
# iwctl
[iwd]# device list                         # usually wlan0
[iwd]# station wlan0 scan
[iwd]# station wlan0 get-networks
[iwd]# station wlan0 connect "MyNetwork"   # asks for the password
[iwd]# exit
# ping -c 3 archlinux.org
# timedatectl                              # the clock must be right, or HTTPS and package signatures fail
```

## 4. Partition the disk

Windows usually already has these partitions:

| Partition | Size | What |
|---|---|---|
| `nvme0n1p1` | 100–260 MiB | **ESP** (FAT32). We **reuse it** and **never format it** |
| `nvme0n1p2` | 16 MiB | Microsoft reserved |
| `nvme0n1p3` | large | Windows `C:` (NTFS) |
| `nvme0n1p4` | ~1 GiB | Windows Recovery |

In the free space we add two partitions:

| New partition | Size | What |
|---|---|---|
| `nvme0n1p5` | about the size of your RAM (e.g. 16 GiB) | **swap**, needed for hibernation |
| `nvme0n1p6` | the rest | **btrfs**: the whole Linux system, `/home` included |

Look at the disk first:

```sh
# lsblk -o NAME,SIZE,FSTYPE,PARTTYPENAME
# fdisk -l /dev/nvme0n1
```

Then open [`fdisk`](https://wiki.archlinux.org/title/Fdisk) **on the disk** (not on a partition):

```sh
# fdisk /dev/nvme0n1
```

`fdisk` commands (nothing is written until `w`):

| Key | Meaning |
|---|---|
| `p` | **print** the partition table |
| `n` | **new** partition |
| `t` | change a partition's **type** (EFI, swap, Linux…) |
| `d` | **delete** a partition. **Don't** use it on the Windows ones |
| `g` | create a new, empty **GPT** table. **Erases everything**, so only for a fresh disk |
| `w` | **write** the changes and quit |
| `q` | quit **without** saving |
| `m` | help |

The keys to press (Enter = accept the default):

```text
n  <Enter>  <Enter>  +16G      # new partition 5, starts in the free space, 16 GiB
                               # (if it asks to remove an old signature, answer Y)
t  5  swap                     # type: Linux swap (alias "swap", number 19)
n  <Enter>  <Enter>  <Enter>   # new partition 6, uses all the remaining space
                               # (its default type, "Linux filesystem", is right)
p                              # check: Windows partitions untouched, 5 and 6 new
w                              # write and quit
```

Now set the variables used in the rest of the guide. **Use your own numbers:**

```sh
# lsblk
# ESP=/dev/nvme0n1p1
# SWAP=/dev/nvme0n1p5
# ROOT=/dev/nvme0n1p6
```

> ⚠️ **Fresh disk, no Windows?** Wipe the disk and create all three partitions:
>
> ```text
> g                                # new empty GPT table (ERASES THE DISK)
> n  <Enter>  <Enter>  +1G         # p1: ESP
> t  uefi                          # type: EFI System (alias "uefi", number 1);
>                                  # with one partition, fdisk doesn't ask which
> n  <Enter>  <Enter>  +16G        # p2: swap
> t  2  swap
> n  <Enter>  <Enter>  <Enter>     # p3: btrfs, the rest
> w
> ```
>
> Then use `ESP=/dev/nvme0n1p1 SWAP=/dev/nvme0n1p2 ROOT=/dev/nvme0n1p3`, and **also format the ESP** in step 5.

> 💡 **What is the ESP? Can Linux share it with Windows?**
>
> The ESP is a small FAT32 partition where every operating system puts its boot program: Windows in `EFI\Microsoft`, and GRUB in `EFI\GRUB`.
>
> Sharing it is normal. With GRUB, only a ~200 KiB file goes there, while the Linux kernels stay on the btrfs partition in `/boot`, so even a 100 MiB Windows ESP is enough. (With **systemd-boot** the kernels must live *on* the ESP, and then a 1 GiB ESP is recommended.)

> 💡 **What is swap? Why a partition *and* zram?**
>
> **Swap** is space the kernel uses when RAM runs out. This guide uses both kinds:
>
> - **zram** ([11.23](#1123-zram)) is a compressed swap *in RAM*. It is very fast, so it is used first.
> - The **swap partition** is used only when zram is full, and it is what makes **hibernation** possible: the RAM contents are saved to disk.
>
> **Alternatives:**
> - A *swapfile* on btrfs (`btrfs filesystem mkswapfile`) is easy to resize, but hibernating from it takes more setup.
> - *zram only* is simpler, but then you can't hibernate.
>
> See [Swap](https://wiki.archlinux.org/title/Swap).

## 5. Format the partitions

```sh
# mkswap $SWAP
# mkfs.btrfs -L arch $ROOT
```

Only on a **fresh disk** (never on the Windows ESP):

```sh
# mkfs.fat -F 32 $ESP
```

> 💡 **What is btrfs? What are the other options?**
>
> A **filesystem** decides how files are stored on a partition. [Btrfs](https://wiki.archlinux.org/title/Btrfs) is a modern *copy-on-write* filesystem: it never overwrites data in place. Because of that it can take **snapshots**, instant copies of the system that use almost no extra space. Other features:
>
> - transparent **compression** (zstd): less disk use, fewer SSD writes
> - **subvolumes**: separate trees that share the free space of one partition
> - **checksums**: it detects silent corruption, see `btrfs scrub`
>
> **Alternatives:**
> - **ext4** is the classic default: very stable and simple, but has no snapshots or compression.
> - **XFS** is fast with big files, has no snapshots, and can't shrink.
> - **bcachefs** is newer and was removed from the mainline kernel, so it's not recommended for a main system.
>
> See [File systems](https://wiki.archlinux.org/title/File_systems).

## 6. Create btrfs subvolumes and mount

Create the subvolumes on the top level of the btrfs partition:

```sh
# mount $ROOT /mnt
# btrfs subvolume create /mnt/@ /mnt/@home /mnt/@log /mnt/@pkg /mnt/@docker
# umount /mnt
```

| Subvolume | Mounted at | Why it is separate |
|---|---|---|
| `@` | `/` | The system. This is what snapshots save and restore |
| `@home` | `/home` | Your files: restoring the system never rolls them back |
| `@log` | `/var/log` | Logs survive a restore, so you can see what went wrong |
| `@pkg` | `/var/cache/pacman/pkg` | Package cache: big, and no reason to snapshot it |
| `@docker` | `/var/lib/docker` | Docker images and containers: big, and they change all the time |

Mount everything in its place, then turn the swap on (so `genfstab` adds it to fstab):

```sh
# OPTS=noatime,compress=zstd
# mount -o $OPTS,subvol=@ $ROOT /mnt
# mount --mkdir -o $OPTS,subvol=@home   $ROOT /mnt/home
# mount --mkdir -o $OPTS,subvol=@log    $ROOT /mnt/var/log
# mount --mkdir -o $OPTS,subvol=@pkg    $ROOT /mnt/var/cache/pacman/pkg
# mount --mkdir -o $OPTS,subvol=@docker $ROOT /mnt/var/lib/docker
# mount --mkdir $ESP /mnt/boot/efi
# swapon $SWAP
# lsblk     # check that everything is mounted
```

> 💡 **What are subvolumes and these mount options?**
>
> A **subvolume** acts like a separate partition, but all subvolumes share the space of the one btrfs partition, so you never have to guess sizes. A snapshot covers **one** subvolume, which is why `/home`, the logs and the caches live in their own subvolumes.
>
> The `@` / `@home` names are the layout that **Timeshift** expects.
>
> Mount options:
> - `compress=zstd` compresses new files transparently.
> - `noatime` stops btrfs from writing to the disk every time a file is merely *read*.
>
> You don't need `ssd`, `discard=async` or `space_cache=v2`: btrfs turns them on by itself on NVMe drives.

## 7. Install the base system

Only if you use an old ISO, and package signature errors show up, update the keyring first. On the live ISO, `-Sy` (sync without a full upgrade) is OK. Never do this on an installed system.

```sh
# pacman -Sy archlinux-keyring
```

Install the base system. Use `amd-ucode` instead of `intel-ucode` on an AMD CPU:

```sh
# pacstrap -K /mnt base linux linux-firmware linux-headers btrfs-progs intel-ucode \
    networkmanager sudo vim man-db man-pages base-devel git
```

> 💡 **What does pacstrap install?**
>
> `pacstrap` installs packages into `/mnt`, the new system, instead of the live ISO. `-K` creates a fresh pacman keyring in the new system.
>
> | Package | What it is |
> |---|---|
> | `base` | Minimal Arch userland: systemd, pacman, coreutils… |
> | `linux` | The kernel |
> | `linux-firmware` | Firmware for Wi-Fi, GPUs and other devices |
> | `linux-headers` | Kernel headers. Needed to build DKMS modules (NVIDIA 580xx, VirtualBox) |
> | `btrfs-progs` | btrfs tools (`btrfs`, `mkfs.btrfs`, `fsck.btrfs`) |
> | `intel-ucode` / `amd-ucode` | **Microcode**: CPU bug and security fixes, loaded at boot |
> | `networkmanager` | Network management, so you have internet after the reboot |
> | `base-devel` | Compilers and `makepkg`, needed for the AUR |
>
> **Kernel alternatives:**
> - `linux-lts` is the long-term support kernel: fewer updates, the most stable.
> - `linux-zen` is tuned for desktop responsiveness.
>
> You can install more than one and choose in GRUB. Each one needs its own `-headers` package for DKMS. See [Kernel](https://wiki.archlinux.org/title/Kernel).

## 8. Generate fstab

```sh
# genfstab -U /mnt >> /mnt/etc/fstab
# sed -i -E 's/subvolid=[0-9]+,?//; s/,(\s)/\1/' /mnt/etc/fstab
# cat /mnt/etc/fstab
```

Check the output. There should be:
- five `btrfs` lines with `subvol=/@…` and no `subvolid=`
- one `vfat` line for `/boot/efi`
- one `swap` line

> 💡 **What is fstab, and why remove `subvolid`?**
>
> [`/etc/fstab`](https://wiki.archlinux.org/title/Fstab) lists what to mount at boot. `-U` refers to partitions by **UUID** (a unique ID) instead of `/dev/nvme0n1p6`, because device names can change when disks are added.
>
> `genfstab` writes both `subvol=/@` *and* `subvolid=256`. When Timeshift restores a snapshot, the new `@` gets a **different ID**, and a boot that looks for the old ID fails. Mounting by name only (`subvol=/@`) avoids this. (The script runs the same `sed` again, which is harmless.)

## 9. Enter the new system (chroot)

```sh
# arch-chroot /mnt
```

> 💡 **What is chroot?**
>
> [`arch-chroot`](https://wiki.archlinux.org/title/Chroot) starts a shell where `/` is the new system on `/mnt`. Commands now run *inside* your future Arch: `pacman` installs into it and `passwd` changes its passwords.
>
> The live ISO's kernel and network are still in use. This is also how you **repair** a system that won't boot: see [Troubleshooting](#rescue-from-the-live-iso).

---

## 10. Path A: run the script

Inside the chroot:

```sh
# curl -fsSL https://raw.githubusercontent.com/arthurTemporim/my-env/main/arch/install.sh -o install.sh
# bash install.sh
```

A form asks for:
- user, hostname, Git name and email
- timezone, keymaps, locales and mirror countries
- Python version (`3.14`; you can type `3.15`)
- the ESP mount point (`/boot/efi`) and the passwords
- a checklist of components (see the [table above](#two-ways-to-install))

Press **Enter** to keep the defaults. After that it runs unattended.

- It writes a log to `/var/log/arch-install.log` and shows a summary at the end.
- It is **safe to re-run** if a step fails.
- Defaults can also come from environment variables, e.g. `USER_NAME=bob HOST_NAME=box bash install.sh`.

When it finishes, go to [step 12](#12-reboot-and-first-boot).

---

## 11. Path B: configure by hand

Everything here runs **inside the chroot**, in the same order as the script. Commands marked `$` run as your user: first open a shell with `su - arthur`, and go back to root with `exit`.

### 11.1 Pacman configuration

*Script: always, plus component `pacman`*

Edit `/etc/pacman.conf`:

```sh
# vim /etc/pacman.conf
```

```ini
[options]
Color                   # uncomment: colored output
ILoveCandy              # add below Color: Pac-Man progress bar
ParallelDownloads = 10  # uncomment and set to 10: download 10 packages at once

[multilib]              # uncomment these two lines: 32-bit packages (Steam, Wine…)
Include = /etc/pacman.d/mirrorlist
```

Refresh the keyring:

```sh
# pacman -Sy --needed archlinux-keyring
```

> 💡 **What is pacman?**
>
> [pacman](https://wiki.archlinux.org/title/Pacman) is Arch's package manager:
>
> | Command | What it does |
> |---|---|
> | `pacman -S pkg` | install |
> | `-Syu` | update everything |
> | `-Rns pkg` | remove, with unused dependencies |
> | `-Ss word` | search |
> | `-Qi pkg` | info about an installed package |
>
> Packages come from the official repositories (`core`, `extra`, `multilib`). Software that isn't there comes from the [AUR](#117-yay-aur-helper).

### 11.2 Mirrors (reflector)

*Script: component `mirrors`*

```sh
# pacman -S reflector
# cat > /etc/xdg/reflector/reflector.conf <<'EOF'
--save /etc/pacman.d/mirrorlist
--protocol https
--country BR,CL,AR,US
--latest 10
--sort rate
EOF
# cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.bak
# reflector @/etc/xdg/reflector/reflector.conf
# systemctl enable reflector.timer
```

> 💡 **What are mirrors?** Mirrors are servers that host copies of the Arch repositories. [Reflector](https://wiki.archlinux.org/title/Reflector) picks the 10 fastest, most up-to-date HTTPS mirrors near you. The timer refreshes the list every week.

### 11.3 System upgrade

*Script: always*

```sh
# pacman -Syu
```

### 11.4 Time, locale, keyboard, hostname

*Script: always*

**Timezone and hardware clock:**

```sh
# ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
# hwclock --systohc
```

**Locales.** Uncomment `en_US.UTF-8 UTF-8` and `pt_BR.UTF-8 UTF-8` in `/etc/locale.gen`, then generate them:

```sh
# vim /etc/locale.gen
# locale-gen
```

**System language.** English, with Brazilian dates, money and units:

```sh
# cat > /etc/locale.conf <<'EOF'
LANG=en_US.UTF-8
LC_TIME=pt_BR.UTF-8
LC_MONETARY=pt_BR.UTF-8
LC_NUMERIC=pt_BR.UTF-8
LC_MEASUREMENT=pt_BR.UTF-8
LC_PAPER=pt_BR.UTF-8
EOF
```

**Keyboard.** The first line is the text console (TTY). The file is the default layout for GDM/GNOME (ABNT2 + US):

```sh
# echo "KEYMAP=br-abnt2" > /etc/vconsole.conf
# mkdir -p /etc/X11/xorg.conf.d
# cat > /etc/X11/xorg.conf.d/00-keyboard.conf <<'EOF'
Section "InputClass"
    Identifier "system-keyboard"
    MatchIsKeyboard "on"
    Option "XkbLayout" "br,us"
EndSection
EOF
```

**Hostname, hosts and no beep:**

```sh
# echo "tempoarch" > /etc/hostname
# cat > /etc/hosts <<'EOF'
127.0.0.1   localhost
::1         localhost
127.0.1.1   tempoarch.localdomain tempoarch
EOF
# echo "blacklist pcspkr" > /etc/modprobe.d/nobeep.conf
```

> 💡 **What is a locale?**
>
> A [locale](https://wiki.archlinux.org/title/Locale) sets the language and the formats for dates, numbers and currency. Programs only accept locales listed in `/etc/locale.gen` *and* generated by `locale-gen`.
>
> If a locale is missing, you get broken characters like `ç`. The fix is to generate it, not to set `LC_ALL` in `.bashrc`.

### 11.5 Base packages

*Script: always*

```sh
# pacman -S --needed base-devel linux-headers btrfs-progs compsize sudo networkmanager \
    grub efibootmgr os-prober ntfs-3g dosfstools git curl wget vim intel-ucode
# systemctl enable NetworkManager.service systemd-timesyncd.service
```

> 💡 **How the network and the clock are handled**
>
> **NetworkManager** handles wired, Wi-Fi and VPN connections. GNOME's network menu uses it. In a terminal, use `nmtui` or `nmcli`.
>
> Alternatives:
> - `systemd-networkd` + `iwd`: lighter, good for servers.
> - `iwd` on its own: Wi-Fi only.
>
> **systemd-timesyncd** keeps the clock right using NTP. It replaces the old `ntpd`.
>
> `compsize` shows how much btrfs compression saves: `sudo compsize /`.

### 11.6 Users and sudo

*Script: always*

```sh
# passwd                                   # root password
# useradd -m -G wheel -s /bin/bash arthur  # -m: create home, -G wheel: allowed to use sudo
# passwd arthur
# echo '%wheel ALL=(ALL:ALL) ALL' > /etc/sudoers.d/10-wheel
# chmod 440 /etc/sudoers.d/10-wheel
# visudo -c                                # check the syntax, must print "parsed OK"
```

> 💡 **What are sudo and the wheel group?**
>
> [`sudo`](https://wiki.archlinux.org/title/Sudo) lets a normal user run a command as root. By convention, members of the **wheel** group may use it.
>
> A file in `/etc/sudoers.d/` does the same as uncommenting `%wheel ALL=(ALL:ALL) ALL` with `EDITOR=vim visudo`, but it survives package updates. **Always** check with `visudo -c`: a broken sudoers file locks you out of sudo.

### 11.7 yay (AUR helper)

*Script: always*

`makepkg` refuses to run as root, so switch to your user:

```sh
# su - arthur
$ git clone --depth 1 https://aur.archlinux.org/yay.git /tmp/yay
$ cd /tmp/yay && makepkg -si
$ cd ~ && rm -rf /tmp/yay
```

> 💡 **What are the AUR and yay?**
>
> The **AUR** (Arch User Repository) holds community *build recipes* (`PKGBUILD`) for software that isn't in the official repos, like Chrome, Zoom and old NVIDIA drivers. `makepkg` builds the package and pacman installs it.
>
> [yay](https://wiki.archlinux.org/title/AUR_helpers) automates this and uses the same flags as pacman (`yay -S`, `yay -Syu` updates repo *and* AUR packages).
>
> Alternative: **paru** (written in Rust, about the same features).
>
> AUR packages are **not** checked by Arch. Glance at the PKGBUILD of anything unusual.

### 11.8 Git

*Script: always*

```sh
$ git config --global user.name "arthurtemporim"
$ git config --global user.email "arthurrtl@gmail.com"
$ git config --global init.defaultBranch main
```

### 11.9 NVIDIA driver

*Script: component `nvidia` (detects the GPU and picks the package)*

Find your GPU and its codename (e.g. `GM108` = Maxwell):

```sh
# lspci -k -d 10de:
```

| Generation (codename) | Examples | Install |
|---|---|---|
| Turing (TU), Ampere (GA), Ada (AD), Blackwell (GB) and newer | GTX 16xx, RTX 20xx–50xx | `pacman -S nvidia-open nvidia-utils nvidia-settings` |
| Maxwell (GM), Pascal (GP), Volta (GV) | GTX 9xx, **940MX**, GTX 10xx | `yay -S nvidia-580xx-dkms nvidia-580xx-utils` (AUR) |
| Kepler (GK) | GTX 6xx/7xx | `yay -S nvidia-470xx-dkms nvidia-470xx-utils` (AUR, may break on new kernels) |
| Older | — | nothing: the default `nouveau` driver is used |

My **GeForce 940MX is Maxwell**. Since driver 590 ([Arch news, Dec 2025](https://archlinux.org/news/nvidia-590-driver-drops-pascal-support-main-packages-switch-to-open-kernel-modules/)), the official `nvidia` package no longer supports it, so it needs the AUR legacy driver:

```sh
$ yay -S nvidia-580xx-dkms nvidia-580xx-utils
```

**Laptop with Intel/AMD graphics *and* NVIDIA** (hybrid). Install PRIME, so `prime-run <app>` can run an app on the NVIDIA GPU:

```sh
# pacman -S nvidia-prime
```

**Keep `nouveau` from loading early.** Remove `kms` from the `HOOKS=(...)` line in `/etc/mkinitcpio.conf`. The initramfs is rebuilt in [11.25](#1125-initramfs).

```sh
# sed -i -E '/^HOOKS=/s/ kms( |\))/\1/' /etc/mkinitcpio.conf
```

> 💡 **Which NVIDIA drivers exist?**
>
> - **`nvidia-open`**: NVIDIA's open-source kernel module plus its closed userspace. The default for Turing (RTX 20) and newer.
> - **`nvidia-580xx` / `470xx`**: legacy closed drivers for older cards. They're DKMS packages, rebuilt for every kernel update (that's why `linux-headers` is installed).
> - **`nouveau` + Mesa (NVK for Vulkan)**: the fully open-source community driver. It works without setup, but is slower and has poor power management on older cards.
>
> Wayland works with all of them. Modesetting is on by default in current drivers. See [NVIDIA](https://wiki.archlinux.org/title/NVIDIA).

### 11.10 GNOME desktop

*Script: component `gnome`*

```sh
# pacman -S gnome gnome-browser-connector gdm   # Enter = install the whole group
# systemctl enable gdm.service
```

> 💡 **What is a display server? Xorg vs Wayland**
>
> The **display server** sits between applications and the screen, keyboard and mouse.
>
> - **[Xorg](https://wiki.archlinux.org/title/Xorg)** (X11) is the classic one, from the 1980s. It's flexible, but it has no isolation between apps (any app can read other windows and the keyboard), and it handles mixed-DPI monitors and smooth rendering poorly.
> - **[Wayland](https://wiki.archlinux.org/title/Wayland)** is its modern replacement. The *compositor* (GNOME's Mutter, KDE's KWin) *is* the display server. It is more secure and smoother, with per-monitor scaling.
>
> **GNOME 50 and newer is Wayland-only**, so `xorg-server` / `xorg-xinit` are no longer needed. Old X11 apps keep working through **XWayland**, which installs with GNOME.

> 💡 **Desktop environments and display managers: what are the options?**
>
> A **desktop environment** (DE) is the full desktop: panel, file manager, settings, apps.
>
> - **GNOME**: polished and simple, used here.
> - **KDE Plasma**: very customizable.
> - **Xfce** or **Cinnamon**: light and traditional.
> - Or a **tiling window manager** (Hyprland, Sway, niri, i3) for a keyboard-driven setup you build yourself.
>
> A **display manager** is the login screen: **GDM** (GNOME), **SDDM** (KDE), **LightDM**, or **greetd** (minimal).
>
> See [Desktop environment](https://wiki.archlinux.org/title/Desktop_environment) and [Display manager](https://wiki.archlinux.org/title/Display_manager).

### 11.11 Audio and Bluetooth

*Script: component `audio`*

```sh
# pacman -S pipewire pipewire-pulse pipewire-alsa wireplumber sof-firmware alsa-utils alsa-ucm-conf \
    bluez bluez-utils
# systemctl enable bluetooth.service
```

> 💡 **What is the Linux audio stack? ALSA, PulseAudio, PipeWire**
>
> - **ALSA** is the kernel layer that talks to the sound card. It is always there. `alsa-utils` gives `alsamixer`.
> - A **sound server** on top of it mixes audio from several apps, handles Bluetooth headsets and switches devices.
> - **[PipeWire](https://wiki.archlinux.org/title/PipeWire)** is the current sound server. It also handles screen sharing on Wayland and replaces both **PulseAudio** (the old desktop server) and **JACK** (pro audio).
>
> The packages: `pipewire-pulse` and `pipewire-alsa` let old apps talk to it, `wireplumber` is its session manager, and `sof-firmware` is needed by many recent laptops' sound cards. PipeWire starts on its own when you log in, so there is no service to enable.

### 11.12 Fonts

*Script: component `fonts`*

```sh
# pacman -S noto-fonts noto-fonts-emoji noto-fonts-cjk ttf-jetbrains-mono
```

Noto covers almost every alphabet, plus emoji and Chinese/Japanese/Korean (CJK). JetBrains Mono is a good programming font.

### 11.13 CLI tools

*Script: component `cli`*

```sh
# pacman -S vim git links make tree htop nvtop curl wget jq unzip zip openssh github-cli \
    bash-completion man-db ffmpeg yt-dlp bind qemu-img go
```

The less obvious ones:

| Package | What it is |
|---|---|
| `links` | Text-mode web browser |
| `nvtop` | GPU monitor, like `htop` for GPUs |
| `jq` | JSON processor |
| `github-cli` | `gh`: GitHub from the terminal |
| `bind` | `dig` / `nslookup` (DNS) |
| `qemu-img` | Converts disk images (vdi, qcow2, vmdk…) |
| `bash-completion` | Tab completion for git, systemctl, pacman… (automatic, nothing to `source`) |

### 11.14 Desktop apps

*Script: component `apps`*

```sh
# pacman -S terminator firefox code vlc transmission-gtk libreoffice-fresh obsidian
$ yay -S google-chrome
```

`code` is **Code - OSS**, the open-source build of VS Code. It uses the Open VSX extension store. For Microsoft's build, with the official marketplace and remote/SSH extensions, use `yay -S visual-studio-code-bin` instead.

### 11.15 VirtualBox

*Script: component `vbox`*

```sh
# pacman -S virtualbox virtualbox-host-dkms virtualbox-sdk
# usermod -aG vboxusers arthur
```

On btrfs, turn off copy-on-write for the VM folder **before** creating VMs. Big disk images get fragmented badly with CoW:

```sh
$ mkdir -p ~/"VirtualBox VMs" && chattr +C ~/"VirtualBox VMs"
```

> 💡 **What are the alternatives to VirtualBox?**
>
> **QEMU/KVM** with **virt-manager** (or **GNOME Boxes**) is built into the kernel and usually faster. VirtualBox is simpler and runs the same way on Windows and macOS. See [VirtualBox](https://wiki.archlinux.org/title/VirtualBox).
>
> `virtualbox-host-dkms` builds the kernel modules for any installed kernel. It replaced the old `virtualbox-host-modules-arch`.

### 11.16 Zoom, Spotify, PyCharm

*Script: components `zoom`, `spotify`, `pycharm`*

```sh
$ yay -S zoom
# pacman -S spotify-launcher   # official repo: downloads and updates Spotify's own client
$ yay -S pycharm
```

PyCharm is also in the official repo as `pycharm-community-edition`. That build is from open-source code and needs no AUR build.

### 11.17 Docker

*Script: component `docker`*

```sh
# pacman -S docker docker-compose docker-buildx
# systemctl enable docker.service
# usermod -aG docker arthur
```

> 💡 **What is Docker? Are there alternatives?**
>
> **Docker** runs apps in *containers*: isolated environments built from an image. They're lighter than VMs because they share the host kernel. `docker-compose` runs groups of containers from a YAML file, and `buildx` is the modern image builder.
>
> Being in the `docker` group is **the same as being root** (passwordless). That's convenient on a personal machine, but keep it in mind.
>
> Alternative: **Podman**. It runs containers without a daemon and *rootless* by default, using the same CLI (`podman run …`).
>
> Docker's data lives in the `@docker` subvolume, so it doesn't fill your snapshots. See [Docker](https://wiki.archlinux.org/title/Docker).

### 11.18 Python

*Script: component `python`*

Install pyenv, uv, and the libraries needed to compile Python:

```sh
# pacman -S pyenv uv base-devel openssl zlib xz tk sqlite libffi bzip2 readline
```

As your user, build the latest 3.14 (takes a few minutes) and install the virtualenv tools into it:

```sh
$ export PYENV_ROOT=$HOME/.pyenv
$ v=$(pyenv latest -k 3.14)
$ pyenv install -s $v && pyenv global $v
$ $PYENV_ROOT/versions/$v/bin/python -m pip install -U pip virtualenv virtualenvwrapper
```

The bashrc from [11.22](#1122-dotfiles) runs `pyenv init` and loads virtualenvwrapper (`mkvirtualenv`, `workon`).

> 💡 **pyenv, virtualenv, uv: which does what?**
>
> - **pyenv** installs and switches between *several Python versions* (the system `python` is whatever Arch ships, currently 3.14).
> - **virtualenv** / **virtualenvwrapper** create isolated per-project environments, so packages don't mix.
> - **[uv](https://github.com/astral-sh/uv)** is a much faster all-in-one tool that can do all of the above: `uv python install 3.15`, `uv venv`, `uv pip install`, `uv run`. For new projects it's the simplest choice.
>
> Never `sudo pip install`: it conflicts with pacman. See [pyenv](https://github.com/pyenv/pyenv).

### 11.19 Power profiles

*Script: component `power`*

```sh
# pacman -S power-profiles-daemon
# systemctl enable power-profiles-daemon.service
```

This adds the *Power Saver / Balanced / Performance* modes in GNOME's top-right menu.

Alternatives: **TLP** or **auto-cpufreq** give finer laptop tuning, but don't install them together with power-profiles-daemon. See [Power management](https://wiki.archlinux.org/title/Power_management).

### 11.20 Firewall

*Script: component `firewall`*

```sh
# pacman -S ufw
# sed -i 's/^ENABLED=.*/ENABLED=yes/' /etc/ufw/ufw.conf   # enable on boot (`ufw enable` doesn't work in a chroot)
# systemctl enable ufw.service
```

Arch's default ufw policy **denies incoming** and **allows outgoing** connections. After booting, check with `sudo ufw status verbose`. To open a port: `sudo ufw allow 22/tcp`.

> 💡 **What are the firewall options?**
>
> - [**ufw**](https://wiki.archlinux.org/title/Uncomplicated_Firewall) ("uncomplicated firewall") is a simple front-end to the kernel's firewall (nftables).
> - **firewalld** uses zones, and is the default on Fedora/RHEL.
> - Plain **nftables** rules are the most control and the most work.
>
> Ports that Docker publishes (`-p 8080:80`) **skip ufw rules**. Bind them to `127.0.0.1` if they shouldn't be public.

### 11.21 Maintenance timers

*Script: component `maint`*

```sh
# pacman -S pacman-contrib
# systemctl enable fstrim.timer paccache.timer btrfs-scrub@-.timer
```

| Timer | What it does |
|---|---|
| `fstrim.timer` | Weekly SSD **TRIM**: tells the SSD which blocks are free (btrfs also does this continuously with `discard=async`, so this is a safety net) |
| `paccache.timer` | Weekly cleanup of old packages in the pacman cache. Keeps the last 3 versions |
| `btrfs-scrub@-.timer` | Monthly **scrub**: reads all data and checks it against its checksums (`-` is systemd's name for `/`) |

### 11.22 Dotfiles

*Script: component `dotfiles`*

```sh
$ for f in bashrc bash_aliases vimrc; do
    [ -f ~/.$f ] && cp ~/.$f ~/.$f.bak
    curl -fsSL https://raw.githubusercontent.com/arthurTemporim/my-env/main/bash/$f -o ~/.$f
  done
```

### 11.23 zram

*Script: component `zram`*

```sh
# pacman -S zram-generator
# cat > /etc/systemd/zram-generator.conf <<'EOF'
[zram0]
zram-size = min(ram / 2, 8192)
compression-algorithm = zstd
swap-priority = 100
EOF
# cat > /etc/sysctl.d/99-vm-zram-parameters.conf <<'EOF'
vm.swappiness = 180
vm.watermark_boost_factor = 0
vm.watermark_scale_factor = 125
vm.page-cluster = 0
EOF
```

> 💡 **What is zram?**
>
> [zram](https://wiki.archlinux.org/title/Zram) creates a swap device *in RAM* and compresses everything written to it (about 3:1 with zstd). Swapping to compressed RAM is far faster than swapping to the SSD.
>
> - `swap-priority = 100` makes it fill **before** the disk swap partition.
> - The sysctl values are the Arch Wiki's recommended tuning for zram: high swappiness is fine because this "swap" is RAM.
>
> After booting, check with `swapon --show` or `zramctl`.

### 11.24 Snapshots (Timeshift + grub-btrfs)

*Script: component `snapshots`*

Install Timeshift and cron (Timeshift uses cron to schedule snapshots):

```sh
# pacman -S timeshift cronie
```

Configure it: **btrfs mode**, 5 daily + 3 weekly snapshots of `@`, homes not included. The UUID is the btrfs partition's:

```sh
# mkdir -p /etc/timeshift
# cat > /etc/timeshift/timeshift.json <<EOF
{
  "backup_device_uuid" : "$(findmnt -no UUID /)",
  "parent_device_uuid" : "",
  "do_first_run" : "false",
  "btrfs_mode" : "true",
  "include_btrfs_home" : "false",
  "stop_cron_emails" : "true",
  "schedule_monthly" : "false",
  "schedule_weekly" : "true",
  "schedule_daily" : "true",
  "schedule_hourly" : "false",
  "schedule_boot" : "false",
  "count_monthly" : "2",
  "count_weekly" : "3",
  "count_daily" : "5",
  "count_hourly" : "6",
  "count_boot" : "5",
  "snapshot_size" : "0",
  "snapshot_count" : "0",
  "exclude" : [ "/root/**", "/home/arthur/**" ],
  "exclude-apps" : [ ]
}
EOF
# printf 'SHELL=/bin/bash\nPATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin\n0 * * * * root timeshift --check --scripted\n' \
    > /etc/cron.d/timeshift-hourly
# systemctl enable cronie.service
```

Make snapshots bootable from GRUB. `grub-btrfsd` watches for new Timeshift snapshots and adds them to the GRUB menu:

```sh
# pacman -S grub-btrfs inotify-tools
# mkdir -p /etc/systemd/system/grub-btrfsd.service.d
# printf '[Service]\nExecStart=\nExecStart=/usr/bin/grub-btrfsd --syslog --timeshift-auto\n' \
    > /etc/systemd/system/grub-btrfsd.service.d/override.conf
# systemctl enable grub-btrfsd.service
```

Take a snapshot automatically before every `pacman` upgrade. `grub-btrfsd` already refreshes GRUB, so turn off autosnap's own GRUB update:

```sh
$ yay -S timeshift-autosnap
# sed -i 's/^updateGrub=.*/updateGrub=false/' /etc/timeshift-autosnap.conf
```

> Make sure `/etc/fstab` has no `subvolid=` ([step 8](#8-generate-fstab)), or restores won't boot.
>
> Instead of the JSON file, you can configure Timeshift after the first boot in its GUI (*Timeshift → Wizard → BTRFS*).

> 💡 **What is a snapshot? Timeshift vs Snapper**
>
> A btrfs **snapshot** is an instant, read/write copy of a subvolume. It only uses space for what changes afterwards. If an update breaks something:
>
> 1. Pick a snapshot in GRUB's *Arch Linux snapshots* menu.
> 2. Boot into it and restore it.
>
> `/boot` is inside `@`, so each snapshot has the **kernel that matches its modules**.
>
> A snapshot is **not a backup**: it lives on the same disk. Still back up `/home` somewhere else.
>
> **Alternative: [Snapper](https://wiki.archlinux.org/title/Snapper)** + `snap-pac`, the Arch Wiki's choice. It gives finer control (pre/post pairs per pacman transaction, per-subvolume configs), but it is CLI-based and uses a different subvolume layout. [Timeshift](https://wiki.archlinux.org/title/Timeshift) is simpler and has a GUI.

### 11.25 Initramfs

*Script: always*

```sh
# mkinitcpio -P
```

> 💡 **What is an initramfs?**
>
> The **initramfs** is a small temporary root filesystem that GRUB loads together with the kernel. It holds the drivers needed to find and mount the real `/` (NVMe, btrfs…), then hands over to systemd.
>
> [`mkinitcpio`](https://wiki.archlinux.org/title/Mkinitcpio) builds it from the `HOOKS` in `/etc/mkinitcpio.conf`. `-P` rebuilds it for every installed kernel. pacman rebuilds it on every kernel update. Here we run it by hand because of the NVIDIA hook change. See [Arch boot process](https://wiki.archlinux.org/title/Arch_boot_process).

### 11.26 GRUB bootloader + dual boot

*Script: component `grub`*

Let GRUB look for Windows (os-prober is turned off by default):

```sh
# pacman -S --needed grub efibootmgr os-prober ntfs-3g
# sed -i 's/^#\?GRUB_DISABLE_OS_PROBER=.*/GRUB_DISABLE_OS_PROBER=false/' /etc/default/grub
# grep -q '^GRUB_DISABLE_OS_PROBER=' /etc/default/grub || echo 'GRUB_DISABLE_OS_PROBER=false' >> /etc/default/grub
```

Add a small `update-grub` command, the same name Ubuntu uses:

```sh
# printf '#!/bin/sh\nexec grub-mkconfig -o /boot/grub/grub.cfg "$@"\n' > /usr/local/bin/update-grub
# chmod +x /usr/local/bin/update-grub
```

Install GRUB to the ESP and generate the menu:

```sh
# grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
# grub-mkconfig -o /boot/grub/grub.cfg
```

The output should list your kernel and `Found Windows Boot Manager`. If Windows is missing (os-prober sometimes misses it inside the chroot), run `sudo update-grub` after the first boot.

> 💡 **What is a bootloader? What are the options?**
>
> The **bootloader** is the program the UEFI firmware starts. It shows a menu and loads the kernel and initramfs.
>
> - **[GRUB](https://wiki.archlinux.org/title/GRUB)** is used here. It can **read btrfs**, so kernels stay on the btrfs partition: the small Windows ESP is enough, and snapshots include the kernel. It finds Windows with os-prober, and lists snapshots with grub-btrfs.
> - **systemd-boot** is very simple and fast, but can only read FAT. Kernels must live on the ESP (1 GiB+ recommended), and booting btrfs snapshots needs extra work.
> - **rEFInd** is a graphical boot manager that detects every OS on its own.
> - **Limine** is modern and simple, with snapshot support through extra tools.
>
> `grub-install` copies GRUB to `ESP/EFI/GRUB/grubx64.efi` and adds a UEFI boot entry (see `efibootmgr`). `grub-mkconfig` writes the menu. The old guide's `grub-install /dev/nvme0n1p1` was wrong: on UEFI the target is the *ESP directory*, not a partition.

---

## 12. Reboot and first boot

Leave the chroot, unmount everything and reboot. Remove the USB stick when the screen goes black:

```sh
# exit
# umount -R /mnt
# swapoff -a
# reboot
```

After logging in to GNOME:

```sh
$ systemctl --failed                 # should list 0 units
$ swapon --show                      # zram0 (prio 100) + the swap partition
$ sudo ufw status verbose
$ sudo timeshift --create --comments "fresh install"
$ ssh-keygen -t ed25519              # then add it to GitHub:
$ gh auth login
```

**Windows clock.** Linux keeps the hardware clock in **UTC** and Windows in **local time**, so the clock is wrong every time you switch. The fix is to make Windows use UTC too. Run this once in Windows (`cmd` as Administrator), then reboot:

```bat
reg add "HKLM\System\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /d 1 /t REG_DWORD /f
```

Done, now you have a good Arch Linux base :D

---

## Troubleshooting

Solutions to problems I've had.

### Rescue from the live ISO

If the system doesn't boot, boot the USB stick, mount everything **with the same subvolumes** and chroot in:

```sh
# ESP=/dev/nvme0n1p1; ROOT=/dev/nvme0n1p6
# mount -o subvol=@ $ROOT /mnt
# mount -o subvol=@home $ROOT /mnt/home
# mount -o subvol=@log  $ROOT /mnt/var/log
# mount -o subvol=@pkg  $ROOT /mnt/var/cache/pacman/pkg
# mount $ESP /mnt/boot/efi
# arch-chroot /mnt
```

From there you can, for example, reinstall GRUB ([11.26](#1126-grub-bootloader--dual-boot)), rebuild the initramfs, or `pacman -Syu`.

### Restore a snapshot after a bad update

1. Reboot, open **Arch Linux snapshots** in the GRUB menu and pick a snapshot from before the update.
2. Once it boots and works, make it permanent: open the Timeshift app → select the snapshot → **Restore**. In a terminal: `sudo timeshift --list`, then `sudo timeshift --restore`.
3. Reboot.

### Windows is missing from GRUB

```sh
$ grep GRUB_DISABLE_OS_PROBER /etc/default/grub   # must be "false", not commented
$ sudo update-grub
```

### Windows boots directly, no GRUB menu

A Windows update can move its own boot entry to the front. Put GRUB back first in the firmware's boot order, or from Linux:

```sh
$ efibootmgr                      # find the GRUB entry number, e.g. Boot0001
$ sudo efibootmgr -o 0001,0000    # GRUB first, then Windows Boot Manager
```

### Clock is wrong after using Windows

See the `RealTimeIsUniversal` fix in [step 12](#12-reboot-and-first-boot). To sync right away on Linux:

```sh
$ sudo timedatectl set-ntp true
$ timedatectl                     # "System clock synchronized: yes"
```

(The old `ntpd -qg` needs the `ntp` package. systemd-timesyncd does the same job.)

### Black screen after an NVIDIA update

Usually the driver no longer supports your card. Check which driver is installed and compare it with the [table in 11.9](#119-nvidia-driver). For example, `nvidia-open` on a Maxwell/Pascal card won't load. From a TTY (`Ctrl+Alt+F3`) or the [rescue chroot](#rescue-from-the-live-iso):

```sh
$ pacman -Qs nvidia
$ sudo pacman -Rns nvidia-open nvidia-utils nvidia-settings
$ yay -S nvidia-580xx-dkms nvidia-580xx-utils
```

### Characters like `ç` show up wrong in the terminal

The locale is missing. Check `locale` and `locale -a`. Make sure `pt_BR.UTF-8` is uncommented in `/etc/locale.gen`, run `sudo locale-gen`, and check `/etc/locale.conf` ([11.4](#114-time-locale-keyboard-hostname)).

Avoid `export LC_ALL=…` in `.bashrc`: it hides the real problem and overrides every other locale setting. [Reference](https://perlgeek.de/en/article/set-up-a-clean-utf8-environment).

### System monitor in the GNOME top bar

The old `paradoxxxzero/gnome-shell-system-monitor-applet` is unmaintained. GNOME now ships an official **System Monitor** extension:

```sh
$ sudo pacman -S gnome-shell-extensions
$ gnome-extensions enable system-monitor@gnome-shell-extensions.gcampax.github.com
```

Log out and back in. Configure it in the *Extensions* app.

### Services (network, Docker…) are not running

Services are managed by [systemd](https://wiki.archlinux.org/title/Systemd). `enable` starts them on boot and `--now` also starts them right away:

```sh
$ sudo systemctl enable --now NetworkManager.service
$ systemctl status docker.service
$ systemctl list-unit-files --state=enabled
$ systemctl --failed
```

### Remove the beep

```sh
$ echo "blacklist pcspkr" | sudo tee /etc/modprobe.d/nobeep.conf
```

### Hibernation

The swap partition must be at least as large as the RAM you use. The default `systemd` initramfs hook finds it without a `resume=` kernel parameter. Test with `systemctl hibernate`.

zram can't be used for hibernation, which is why the disk swap partition exists. See [Suspend and hibernate](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate).
