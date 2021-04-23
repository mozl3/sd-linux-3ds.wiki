# Mounting
```
# mount -t proc none /proc # Mount /proc to be able to mount block devices

Create a block device with major 254 (virtblk) and minor 1 (partition number)
Check /proc/devices for more details
only the second mknod is required, first was added for completeness# 

# mknod /dev/mmcblk1p1 b 254 1
# mknod /dev/mmcblk1p2 b 254 2
# mount /dev/mmcblk1p2 /mnt
# umount /proc
# mount -t proc none /mnt/root/proc
# mount -t sysfs none /mnt/root/sys
# mount -o bind /dev /mnt/root/dev
# chroot /mnt/root /bin/bash
```