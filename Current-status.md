# Check [linux-3ds's wiki for up to date information](https://github.com/linux-3ds/linux/wiki/Driver-and-platform-support)
## What works
* Mounting SD as read only
* Framebuffer
* Most CLI programs
* Battery/AC status (/sys/class/power_supply)
## What doesn't work
* Wifi
* Mounting SD as read write (ext4 issue?)
* N3DS models (likely a framebuffer problem?)
* Hotswapping SD (?)
* Xorg (xf86-video-fbdev is not compatible with 3DS framebuffer)
* Any init system
* Weston on Arch/Void/Debian
## Untested
* Buttons
* Bottom screen framebuffer