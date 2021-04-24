## Requirements
* [pacman.conf](https://gist.githubusercontent.com/mozl3/0b5e0305aac6339d0576cac172bd6072/raw/0cc093326fc441b12fd1d1365bc0f41f92fc0973/pacman.conf)
* arch-install-scripts installed
* armv6hf compatible host or qemu-arm-static and binfmt support for x86
## Installing

```
# mount /dev/sdx2 /mnt # Mount SD to /mnt
# mkdir /mnt/root # Create root directory
# pacstrap -C pacman.conf -G -M /mnt/root/ base # Install arch to /mnt/root directory
```

## Installing additional packages

```
# pacstrap -C pacman.conf -G -M /mnt/root/ package-name
Example for installing python 3:
# pacstrap -C pacman.conf -G -M /mnt/root/ python
```
Check [archlinuxarm.org](https://archlinuxarm.org/packages) for a list of available packages.

## Installing 3DS specific packages (Soon™)