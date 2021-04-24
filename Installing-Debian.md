## Requirements
* debootstrap installed
* armv4 compatible host or qemu-arm-static and binfmt support for x86
## Installing (armv4 compatible host)

```
# mount /dev/sdx2 /mnt # Mount SD to /mnt
# mkdir /mnt/root # Create root directory
# debootstrap --variant=minbase --arch=armel bullseye /mnt/root
```

## Installing (second stage on 3DS) (When SD R/W works)

Download zImage_debsecondstage

```
# mount /dev/sdx1 /mnt
# mv /mnt/linux/zImage /mnt/linux/zImage_old
# cp zImage_debsecondstage /mnt/linux/zImage
# umount /mnt
# mount /dev/sdx2 /mnt
# mkdir /mnt/root # Create root directory
# debootstrap --foreign --variant=minbase --arch=armel bullseye /mnt/root
# umount /mnt
```

Boot and wait for second stage to complete.

Put SD back to PC

```
# mount /dev/sdx1 /mnt
# rm /mnt/linux/zImage # not needed anymore
# mv /mnt/linux/zImage_old /mnt/linux/zImage
# umount /mnt
```

## Installing additional packages

```
# chroot /mnt/root
# apt install package
```

## Installing 3DS specific packages (Soon™)