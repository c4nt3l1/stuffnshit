sudo mkdir -p /mnt/arch/dev/pts
sudo mkdir -p /mnt/arch/proc
sudo mkdir -p /mnt/arch/sys
sudo mkdir -p /mnt/arch/run


sudo mount -o bind /dev /mnt/arch/dev
sudo mount -o bind /dev/pts /mnt/arch/dev/pts
sudo mount -t proc proc /mnt/arch/proc
sudo mount -t sysfs sys /mnt/arch/sys
sudo mount -o bind /run /mnt/arch/run

sudo ls /mnt/arch/var/cache/pacman/pkg/ | grep '^linux-'