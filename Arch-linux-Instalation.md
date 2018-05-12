Download:
https://www.archlinux.org/download/

Instalation guide:
https://wiki.archlinux.org/index.php/Installation_guide#Pre-installation
https://www.vivaolinux.com.br/artigo/Arch-Linux-Instalacao-completa?pagina=2
https://www.vivaolinux.com.br/artigo/Arch-Linux-Instalacao-sem-complicacao
https://www.vivaolinux.com.br/artigo/Arch-Linux-Instalacao-sem-complicacao?pagina=2

USB:
https://wiki.archlinux.org/index.php/USB_flash_installation_media#BIOS_and_UEFI_bootable_USB

# dd bs=4M if=/path/to/archlinux.iso of=/dev/sdx status=progress oflag=sync

EFI:
https://wiki.archlinux.org/index.php/EFI_System_Partition

Commands:

# loadkeys br-abnt2

# fdisk -l

m

(Transforma pra GPT/cria partições/usa 't' pra selecionar tipo/salva)

FORMAT:

# mkfs.ext4 /dev/sda1
# mkswap /dev/sda3

MOUNT:

mount /dev/sda2 /mnt

mkdir -p /mnt/boot/efi && mount /dev/sda1 /mnt/boot/efi

MIRROR:
vim /etc/pacman.d/mirrorlist
sobe tudo que for do Brasil.

genfstab -p /mnt >> /mnt/etc/fstab

arch-chroot /mnt

pacman -S vim git links

vim /etc/vconsole.conf
KEYMAP=br-abnt2
FONT=lat0-16
FONT_MAP=

vim /etc/timezone
America/Sao_Paulo

ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime

vim /etc/hostname
TempoArch

mkinitcpio -p linux

pacman -S wireless_tools wpa_supplicant wifi-menu dialog

GRUB:
pacman -S  grub
pacman -S  efibootmgr
grub-install /dev/sda
grub-mkconfig -o /boot/grub/grub.cfg

VIDEO:
pacman -S xorg-server xorg-xinit

AUDIO:
pacman -S alsa-utils

SUDO:
pacman -S sudo 

visudo
## Uncomment to allow members of group wheel to execute any command
# %wheel ALL=(ALL) ALL
%wheel ALL=(ALL) ALL

USER:
useradd -m -g users -G wheel  <user>

passwd <user>


INTERFACE:
pacman -S xfce4 gdm

systemctl enable gdm.service dhcpcd.service

GIT:
https://wiki.archlinux.org/index.php/git#Bash_completion
yaourt -S bash-completion
source /usr/share/git/completion/git-completion.bash

TROUBLE: 
systemctl enable NetworkManager.service
 systemctl start NetworkManager.service

LOCALE:
https://wiki.archlinux.org/index.php/Locale_(Portugu%C3%AAs)

XFCE:
https://www.xfce-look.org/p/1226869/
yaourt -S numix
yaourt -S numix-icon-theme-git
(lock na screen)
https://wiki.archlinux.org/index.php/Xfce#Lock_the_screen
sudo pacman -S slock

NETWORK:
sudo pacman -S network-manager-applet