sudo chroot /mnt/arch pacman -U --noconfirm /var/cache/pacman/pkg/linux-7.3.9.arch1-1-x86_64.pkg.tar.zst


sudo chroot /mnt/arch mkinitcpio -P



ls -lh /mnt/arch/boot/vmlinuz-linux