Occupy.here will run on [any wifi router supported by OpenWrt](http://wiki.openwrt.org/toh), but the documentation is currently limited to a specific router, the [TP-Link TL-WR703N](http://wiki.openwrt.org/toh/tp-link/tl-wr703n). It is light, portable, and runs off a 5V USB connection. Note that the default firmware is in Chinese only. That won’t be a problem, though, even if you aren’t proficient reading Chinese. The English-language [TP-Link TL-WR3020](http://wiki.openwrt.org/toh/tp-link/tl-mr3020) can also be substituted.

### Hardware you will need

* A wifi router [supported by OpenWrt](http://wiki.openwrt.org/toh). Recommended: [TP-Link TL-WR703N](http://wiki.openwrt.org/toh/tp-link/tl-wr703n) ([buy on Amazon](http://www.amazon.com/gp/product/B005VEJ3GM/))
* A USB stick, anything over 1GB should work. Recommended: [Sandisk Cruzer Fit 8GB](http://www.sandisk.com/products/usb/drives/cruzer-fit/) ([buy on Amazon](http://www.amazon.com/SanDisk-Cruzer-SDCZ33-008G-B35-Flash-Drive/dp/B005FYNSUA))
* A computer with an Ethernet port
* An ethernet cable
* Optional: portable 5V battery ([buy on Amazon](http://www.amazon.com/dp/B005IHDVLU/))

### Prep the USB stick

Currently these instructions have only been tested in OS X 10.8, but they should also work in other platforms. If you're interested in helping improve the documentation on other platforms, please [get in touch](mailto:dan@phiffer.org)!

Overview: first we're going to figure out what the device name for the USB stick is, then we're going to partition it using fdisk. Finally, we'll 

1. Plug in the USB stick