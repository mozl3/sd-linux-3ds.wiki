Create 2 partitions on SD using the following partition scheme (using something like cfdisk):

```
/dev/sdx1: 100/150MB (FAT32)
/dev/sdx2: 1000MB+ (Ext4)
```
Format the partitions:
```
# mkfs.vfat /dev/sdx1
# mkfs.ext4 /dev/sdx2
```

Continue to [[Installing Linux-3DS]]