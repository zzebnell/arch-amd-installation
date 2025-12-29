A continuación se explica paso a paso como lograr una instalación mínima de Arch solo con la guía de la página oficial.
## Boot del ISO
Una vez que se ha booteado el iso ejecutamos los siguientes comandos
### Tamaño de fuente
```bash
setfont ter-118b
```
### Verificar el modo de booteo
```bash
cat /sys/firmware/efi/fw_platform_size
```
Esto debería retornar 64 (en mi caso) para indicar que se booteo en UEFI de 64 bits
### Prueba de conexión a internet
```bash
ping ping.archlinux.org
```
Lo más fácil es conectarse mediante Ethernet (se asume que se está usando este último en toda la guía).
### Tiempo sincronizado
Aseguramos un reloj sincronizado y NTP service activo
```bash
timedatectl
```
## Particionado
Para ver todos los discos que podemos particionar ejecutamos
```bash
lsblk
```
En mi caso el disco electo se encuentra en `dev/nvme0n1`
### Comenzar particionado
Ejecutamos
```bash
cfdisk /dev/nvme0n1
```
Seguimos el siguiente sistema de particiones:
- 8G para SWAP
- Todo lo demás para root
Confirmamos que se ha particionado de forma correcta otra vez con `lsblk` y nos fijamos en los nombres de las nuevas particiones
## Formatear particiones
Supongamos ahora que
- root: `/dev/nvme0n1p6`
- swap: `/dev/nvme0n1p5`
- efi: `/dev/nvme0n1p1` (misma que la de Windows. NO formatear)
Formateamos cada una (excepto efi)
### root
```bash
mkfs.ext4 /dev/nvme0n1p6
```
### swap
```bash
mkswap /dev/nvme0n1p5
```
## Montar las particiones
Ejecutamos los siguientes comandos para montar todas las particiones
### root
```bash
mount /dev/nvme0n1p6 /mnt
```
### efi
```bash
mount --mkdir /dev/nvme0n1p1 /mnt/efi
```
### swap

```bash
swapon /dev/nvme0n1p5
```
## Instalación
### Seleccionar los mirrors
```bash
reflector --latest 20 --sort rate --save /etc/pacman.d/mirrorlist
```
### Instalar paquetes iniciales
```bash
pacstrap -K /mnt base linux linux-firmware vim nano man-db man-pages texinfo networkmanager sof-firmware amd-ucode
```
## Configurar el sistema 

### fstab
```bash
genfstab -U /mnt >> /mnt/etc/fstab
```
### chroot
```bash
arch-chroot /mnt
```
### tiempo
```bash
timedatectl set-timezone America/La_Paz

ln -sf /usr/share/zoneinfo/America/La_Paz /etc/localtime

hwclock --systohc
```
### Localización
Editar `etc/locale.gen` y descomentar `en_US.UTF-8`
```bash
locale-gen
```
Crea el archivo `/etc/locale.conf` y coloca
```bash
LANG=en_US.UTF-8
```
## Hostname
Crea y el archivo de hostname `/etc/hostname` y coloca
```bash
faraday
```
### Password de root
```bash
passwd
```
### Boot loader (grub)
```bash
pacman -S grub efibootmgr

grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=GRUB

grub-mkconfig -o /boot/grub/grub.cfg

pacman -S os-prober
```
Editar `/etc/default/grub` y descomentar `GRUB_DISABLE_OS_PROBER=false`
Ejecutar
```bash
grub-mkconfig -o /boot/grub/grub.cfg
```
## Reinicio
Salir del chroot con `exit` y desmontar las particiones con
```bash
umount -R /mnt
```
Finamente ejecuta `reboot`
## En el nuevo sistema Arch
Iniciamos con root y verificamos conexión con
```bash
ping ping.archlinux.org
```
En caso de que no funcione hacemos
```bash
systemctl start NetworkManager
systemctl enable NetworkManager
```
Y reiniciamos, luego volvemos a probar la conexión
### Multilib
Habilitamos multilib para 32-bits editando `etc/pacman.conf` y descomentamos
```bash
[multilib]
Include = /etc/pacman.d/mirrorlist
```
Ejecutamos
```bash
pacman -Syu
```
## Creación de un usuario
```bash
useradd -m -G wheel zebnel

passwd zebnel

pacman -S sudo
```
Editamos `etc/sudoers` y descomentamos
```bash
%wheel ALL=(ALL) ALL
```
Reiniciamos
## Instalar drivers de amd (requiere multilib)
```bash
sudo pacman -S mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon libva-mesa-driver libva-utils
```
## Instalar GNOME
```bash
sudo pacman -S gnome

sudo systemctl enable gdm

reboot
```

