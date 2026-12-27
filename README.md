# stuffnshit
Personal repo for my shitty "indie" self-instructed projects.
(I guess that if some of them get to be decent enough they could deserve their own repos but idfk).

c4nt3l1.com website coming soon!!!


AI SLOP for one specific piece of shit:

sudo bash -c '
set -e
mkdir -p /mnt/arch
mount /dev/nvme0n1p2 /mnt/arch
mount /dev/nvme0n1p1 /mnt/arch/boot
mount --bind /dev /mnt/arch/dev
mount --bind /dev/pts /mnt/arch/dev/pts
mount -t proc proc /mnt/arch/proc
mount -t sysfs sys /mnt/arch/sys
mount --bind /run /mnt/arch/run
chroot /mnt/arch /bin/bash -c "
pacman -Syu --noconfirm linux linux-firmware intel-ucode
mkinitcpio -P
ls -lh /boot/vmlinuz-linux
"
sync
umount -R /mnt/arch
echo "RECUPERACION TERMINADA. Puedes reiniciar."
'