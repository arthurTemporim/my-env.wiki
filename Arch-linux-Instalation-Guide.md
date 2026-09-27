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

* Disable beep:

ˋrmmod pcspkrˋ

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
d <enter>

# Create new partitions
n <enter> +512M
n <enter> +16G
n <enter> <enter>
# Write everything
w
```

* After all partitions were created, format it with [mkfs](https://wiki.archlinux.org/index.php/file_systems)

```sh
mkfs.vfat /dev/nvme0n1p1

mkswap /dev/nvme0n1p2

mkfs.ext4 /dev/nvme0n1p3
```

* Mount partitions in the specific folders.

`mount /dev/nvme0n1p3 /mnt`

`mkdir -p /mnt/boot/efi && mount /dev/nvme0n1p1 /mnt/boot/efi`

* Update Keyring

`pacman -Sy archlinux-keyring`

* Install the base system

`pacstrap /mnt base base-devel linux linux-firmware sudo man-db vim`

* Generate the [fstab](https://wiki.archlinux.org/index.php/fstab) file.

`genfstab -p /mnt >> /mnt/etc/fstab`

* Enter in your Arch Linux using [arch-chroot](https://wiki.archlinux.org/index.php/change_root#Using_arch-chroot)

`arch-chroot /mnt`

* Enable package parallel download

Edit `/etc/pacman.conf`

Find and uncomment the line:

`ParallelDownloads = 10`

* Now you can install some packages to use in the installation; they will remain in
the system.

> Essential

`pacman -S vim networkmanager grub efibootmgr`

> Useful

`pacman -S vim git links make tree htop go sudo bash-completion curl docker docker-compose ffmpeg github-cli openssh python vim wget yt-dlp`

* Set root password.

`passwd`

* Install Network:

```sh
systemctl enable NetworkManager.service
```
* Create User:

```sh
visudo
```

Change these lines:

```
## Uncomment to allow members of group wheel to execute any command
# %wheel ALL=(ALL) ALL
%wheel ALL=(ALL) ALL
```

```sh
useradd -m -g users -G wheel arthur
passwd arthur
```

* Set the [timezone](https://wiki.archlinux.org/index.php/Time#Time_zone).

`vim /etc/timezone # Insert: America/Sao_Paulo`

`ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime`

* Set the "computer" name.

`vim /etc/hostname # Insert: tempoarch`

* Create a new *initramfs* with [mkinitcpio](https://wiki.archlinux.org/index.php/Mkinitcpio).

`mkinitcpio -P`

* Configure your bootloader, I use [GRUB](https://wiki.archlinux.org/index.php/GRUB).

`grub-install /dev/nvme0n1p1`

`grub-mkconfig -o /boot/grub/grub.cfg`

### yay

* [Reference](https://www.edivaldobrito.com.br/aur-helper-yay-no-arch-linux/)

* Execute as a common user (not as root):

`su arthur`

`cd /home/arthur`

`git clone https://aur.archlinux.org/yay.git`

`cd yay`

`makepkg -si`

* If dual-booting with Windows or other systems is need to install os-prober

```shell
yay -S os-prober update-grub
# Edit the file /etc/default/grub and uncomment the line with the env var:
GRUB_DISABLE_OS_PROBER=false
vim /etc/default/grub
update-grub
```

Now Windows will be listed when starting up.

#### Optional installation 

##### Nvidia

* According to [nvidia installation](https://wiki.archlinux.org/title/NVIDIA#Installation), my actual graphic card is a Geforce 940MX:
`For the Maxwell (NV110) series and newer, including GeForce 930~, 10-20, Quadro/Tesla/Tegra cards and newer (for a detailed list, see Official Readme), install the nvidia package`

So the installation is:

```sh
pacman -S nvidia
```

With the commands above, you already have an Arch Linux Operational System,
Everything below is optional.

* Install the display server [Xorg](https://wiki.archlinux.org/index.php/Xorg).

`pacman -S xorg-server xorg-xinit`

* Install [Advanced Linux Sound Architecture](https://wiki.archlinux.org/index.php/Advanced_Linux_Sound_Architecture#Installation).

`pacman -S alsa-utils`

* Install GUI, here I use [GNOME](https://wiki.archlinux.org/title/GNOME_(Portugu%C3%AAs)

`sudo pacman -S gnome`

* Enable GDM

`sudo systemctl enable gdm.service`

* Download my bash settings:

```shell
wget -O - https://raw.githubusercontent.com/arthurTemporim/my-env/main/bash/bashrc > ~/.bashrc
wget -O - https://raw.githubusercontent.com/arthurTemporim/my-env/main/bash/bash_aliases > ~/.bash_aliases

source ~/.bashrc
```

* Python

pip:

```shell
yay -S python-pip
pip install --upgrade pip
```

env:

```shell
pip install virtualenv
```

pyenv:

```shell
yay -S pyenv
yay -S pyenv-virtualenv
```

virtualenvwrapper:

```shell
yay -S python-virtualenvwrapper
```

pyenv + virtualenvwrapper:

```shell
yay -S pyenv-virtualenvwrapper
source .bashrc
pyenv virtualenvwrapper
```

* Util programs

```shell
# General programs
yay -S htop tree wget terminator google-chrome firefox spotify
# Bluetooth
yay -S bluez-utils
sudo systemctl enable  bluetooth.service
# Docker
yay -S docker docker-compose
sudo usermod -aG docker $USER
```

Ok, now you have a good base to use Arch Linux :D.

## Troubleshooting

This section is the solution to some troubles I had.

* Gnome system monitor applet

```shell
#Clone the repository
git clone https://github.com/paradoxxxzero/gnome-shell-system-monitor-applet.git
cd gnome-shell-system-monitor-applet
make install
# Edit the file
vim ~/.local/share/gnome-shell/extensions/system-monitor@paradoxxx.zero.gmail.com/metadata.json
# Add "version": "42" to the end of the file (inside the json brackets)
# Log out and it's done
```

[Reference](https://github.com/paradoxxxzero/gnome-shell-system-monitor-applet/issues/737#issuecomment-1109814511) to solve this issue.

* Terminal doesn't understand 'ç' like chars, the solution was to add `export LC_ALL=pt_BR.UTF-8` in the `.bashrc`.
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
yay -S bash-completion
source /usr/share/git/completion/git-completion.bash
```

* Remove beep

`echo "blacklist pcspkr" > /etc/modprobe.d/nobeep.conf`

* Update time (this happens when I use Windows and go back to Arch in dual boot)

`sudo ntpd -qg`
