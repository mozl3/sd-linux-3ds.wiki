## What works
* Mounting SD as read only
* Framebuffer (for O3DS)
* Most CLI programs
* Battery/AC status (/sys/class/power_supply)
## What doesn't work
* Wifi
* Mounting SD as read write
* N3DS models (likely a framebuffer problem)
* Hotswapping SD
* Xorg (Mostly due to read only SD)
* Systemd (kernel panic)
* Buildroot udev
## Untested
* Buttons
* Bottom screen framebuffer
* Systemd udev