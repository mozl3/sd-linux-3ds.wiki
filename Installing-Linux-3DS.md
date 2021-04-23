## Requirements
* [firm_linux_loader.firm](https://github.com/linux-3ds/firm_linux_loader/releases/download/latest/firm_linux_loader.firm)
* [arm9linuxfw.bin](https://github.com/linux-3ds/arm9linuxfw/releases/download/latest/arm9linuxfw.bin)
* zImage

    * [sdboot](https://github.com/mozl3/sd-linux-3ds/releases/latest/download/zImage) 

    * [standard](https://github.com/linux-3ds/linux/releases/latest/download/zImage) ([[Using standard zImage]])

* A Device Tree Blob for your device 

    Old 2DS/3DS:
    * [sdboot](https://github.com/mozl3/sd-linux-3ds/releases/download/latest/nintendo3ds_ctr.dtb) 
    * [standard](https://github.com/linux-3ds/linux/releases/download/latest/nintendo3ds_ctr.dtb) 

    New 2DS/3DS:
    * [sdboot](https://github.com/mozl3/sd-linux-3ds/releases/download/latest/nintendo3ds_ktr.dtb) (Currently unsupported)
    * [standard](https://github.com/linux-3ds/linux/releases/download/latest/nintendo3ds_ktr.dtb) 

## Installation

Mount /dev/sdx1

`# mount /dev/sdx1 /mnt`

Create linux directory

`# mkdir /mnt/linux`

Copy downloaded files to SD:

```
Replace with nintendo3ds_ktr.dtb for N3DS
# cp nintendo3ds_ctr.dtb /mnt/linux 
# cp zImage /mnt/linux
# cp arm9linuxfw.bin /mnt/linux
# cp firm_linux_loader.firm /mnt
```

Unmount /dev/sdx1

`# umount /dev/sdx1`

### Linux-3DS is now installed.

Continue to [[Choosing an OS]]