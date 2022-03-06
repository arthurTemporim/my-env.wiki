# Arch Linux

In this file, I will describe how to install Arch Linux step by step and how to
solve some troubleshooting.

## Installation guides:

Here are some useful instalation guides:

* [Arch guide](https://wiki.archlinux.org/index.php/Installation_guide#Pre-installation)
* [Portuguese Arch guide](https://wiki.archlinux.org/index.php/Installation_guide_(Portugu%C3%AAs))
* [GPT UEFI guide](https://forum.archlinux-br.org/viewtopic.php?id=4453)
* [Viva o linux 1](https://www.vivaolinux.com.br/artigo/Arch-Linux-Instalacao-sem-complicacao)
* [Viva o linux 2](https://www.vivaolinux.com.br/artigo/Arch-Linux-Instalacao-completa)

## Pre installation

### Download

Download the Arch linux [here](https://www.archlinux.org/download/)

### USB

Here is the explanation to use `dd` command to create a startup disk creator.

* [dd command](https://wiki.archlinux.org/index.php/USB_flash_installation_media#BIOS_and_UEFI_bootable_USB)

Here is the command it self:

`dd bs=4M if=/path/to/archlinux.iso of=/dev/sdx status=progress oflag=sync`

### EFI

I mainly chose to use UEFI, so here is the reference to it:

* [UEFI](https://wiki.archlinux.org/index.php/EFI_System_Partition)

### Instalation

Here I saved all commands used while installing:

* Change the keyboard to Brazil type.

`loadkeys br-abnt2`

* [fdisk](https://wiki.archlinux.org/index.php/Fdisk) can manage partitions.

`fdisk -l`

* Chose a partition:

`fdisk /dev/sda` 

* After you choose the desired HD you will install your Arch use these commands to manage your partitions:

  * `m`: List the `fdisk` options

  * `d`: Delete old partitions

  * `n`: Create new partitions (pass the wanted partition sizes)

  * `t`: Add a table to the partitions

  * `w`: Write all changes 

* Example:

```sh
# Delete existing partitions
d 1
d 2
d 3
# Create new partitions
n <enter> +8G
n <enter> +512M
n <enter> <enter>
# Write everithing
w
```

* After all partitions created, format it with [mkfs](https://wiki.archlinux.org/index.php/file_systems)

```sh
mkfs.vfat /dev/sda1

mkfs.ext4 /dev/sda3

mkswap /dev/sda3
```

* Mount partitions in the specific folders.

`mount /dev/sda2 /mnt`

`mkdir -p /mnt/boot/efi && mount /dev/sda1 /mnt/boot/efi`

* Install the base system

`pacstrap /mnt base base-devel linux linux-firmware vim sudo man-db`

* Generate the [fstab](https://wiki.archlinux.org/index.php/fstab) file.

`genfstab -p /mnt >> /mnt/etc/fstab`

* Enter in your Arch Linux using [arch-chroot](https://wiki.archlinux.org/index.php/change_root#Using_arch-chroot)

`arch-chroot /mnt`

* Now you can install some packages to use in installation they will remain in
the system.

`pacman -S vim git links`

* Set the [timezone](https://wiki.archlinux.org/index.php/Time#Time_zone).

`vim /etc/timezone # Insert: America/Sao_Paulo`

`ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime`

* Set the "computer" name.

`vim /etc/hostname # Insert: TempoArch`

* Create a new *initramfs* with [mkinitcpio](https://wiki.archlinux.org/index.php/Mkinitcpio).

`mkinitcpio -P`

* Set root password.

`passwd`

* Configure your bootloader, I use [GRUB](https://wiki.archlinux.org/index.php/GRUB).

`pacman -S  grub efibootmgr`

`grub-install /dev/sda`

`grub-mkconfig -o /boot/grub/grub.cfg`

### yay

* [Reference](https://www.edivaldobrito.com.br/aur-helper-yay-no-arch-linux/)

`sudo pacman -S git go`

`git clone https://aur.archlinux.org/yay.git`

`cd yay`

`makepkg -si`

#### Optional instalation

##### Nvidia

* According to [nvidia installation](https://wiki.archlinux.org/title/NVIDIA#Installation), my actual graphic card is a Geforce 940MX:
`For the Maxwell (NV110) series and newer, including GeForce 930~, 10-20, Quadro/Tesla/Tegra cards and newer (for a detailed list, see Official Readme), install the nvidia package`

So the installation is:

```sh
pacman -S nvidia
```

With the commands above, you alredy have an Arch Linux Operational System,
Everything below is optional.

* Install the display server [Xorg](https://wiki.archlinux.org/index.php/Xorg).

`pacman -S xorg-server xorg-xinit`

* Install [Advanced Linux Sound Architecture](https://wiki.archlinux.org/index.php/Advanced_Linux_Sound_Architecture#Installation).

`pacman -S alsa-utils`

* Configure users with [sudo](https://wiki.archlinux.org/index.php/sudo)

`pacman -S sudo`

`visudo`

Change these lines:

```
## Uncomment to allow members of group wheel to execute any command
# %wheel ALL=(ALL) ALL
%wheel ALL=(ALL) ALL
```

`useradd -m -g users -G wheel arthur`

`passwd arthur`

* Install GUI, here i use [GDM](https://wiki.archlinux.org/index.php/GDM)
and [XFCE4](https://wiki.archlinux.org/index.php/Xfce#Installation).

`pacman -S xfce4 lightdm lightdm-gtk-greeter`


Don't forget to enable it!


`systemctl enable lightdm.service dhcpcd.service`

Ok now you have a good base to use Arch linux :D.

### More Softwares

`sudo pacman -S google-chrome spotify docker docker-compose firefox nvm terminator

## Troubleshooting

In this section is the solution of some troubles I had.

* Terminal don't understand 'ç' like chars, the solution was to add `export LC_ALL=pt_BR.UTF-8` in the `.bashrc`.
If needed you can update the following env vars:

```
export LC_ALL=pt_BR.UTF-8
export LANG=pt_BR.UTF-8
export LANGUAGE=pt_BR.UTF-8
```

[Reference](https://perlgeek.de/en/article/set-up-a-clean-utf8-environment)

* When you need to use things like network, or docker, you need to add then to
[systemd](https://wiki.archlinux.org/index.php/Systemd#Basic_systemctl_usage)
configuration, like:

```
systemctl enable NetworkManager.service
systemctl start NetworkManager.service
```

So you can run:

`systemctl list-unit-files`

And see what you will enable and start.

* [Git autocomplete](https://wiki.archlinux.org/index.php/git#Bash_completion).

```
yaourt -S bash-completion
source /usr/share/git/completion/git-completion.bash
```

* Remove beep

`echo "blacklist pcspkr" > /etc/modprobe.d/nobeep.conf`

* Update time (this happend when I use windows and back to arch in dual boot)

`sudo ntpd -qg`

* `package-query: error while loading shared libraries: libalpm.so.10: cannot open shared object file: No such file or directory`

I just removed `package-query` and `yaourt` and installed again. check 
[this](https://archlinux.fr/yaourt-en) link.

```
git clone https://aur.archlinux.org/package-query.git
cd package-query
makepkg -si
cd ..
git clone https://aur.archlinux.org/yaourt.git
cd yaourt
makepkg -si
cd ..
```
### XFCE

I needed to configure some things in XFCE GUI, so here is the solution:

* [Icon theme](https://www.xfce-look.org/p/1226869/)

`yaourt -S numix-gtk-theme numix-icon-theme-git`

* [lock screen](https://wiki.archlinux.org/index.php/Xfce#Lock_the_screen).

`sudo pacman -S slock`

* Wifi applet.

`sudo pacman -S network-manager-applet`
