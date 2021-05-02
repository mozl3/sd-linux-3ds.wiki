# Introduction
Overlays simplify the building of multiple rootfs (currently) based on busybox.

# Building an overlay
```
$ ./scripts/build_overlay_image.sh overlay_name
$ ls output/
nintendo3ds_ctr_overlay_name.dtb nintendo3ds_ktr_overlay_name.dtb  zImage_overlay_name
```

# Creating an overlay
Create directory structure:

``
$ mkdir overlays/overlay_name/rootfs -p
``

You can put some stuff (e.g. scripts and static linked binaries) in rootfs folder.

You also need to create an init script (don't forget chmod +x):
```
$ cat overlays/overlay_name/rootfs/init
#!/bin/ash
echo Hello world!
sleep 100000
```

Create cmdline file to override default cmdline (Optional).
```
$ cat overlays/overlay_name/cmdline
keep_bootcon fbcon=rotate:1 rdinit=/init
```