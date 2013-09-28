Occupy.here will run on [any wifi router supported by OpenWrt](http://wiki.openwrt.org/toh), but the documentation is currently limited to a specific router, the [TP-Link TL-WR703N](http://wiki.openwrt.org/toh/tp-link/tl-wr703n). It is light, portable, and runs off a 5V USB connection. Note that the default firmware is in Chinese only. That won’t be a problem, though, even if you aren’t proficient reading Chinese. The English-language [TP-Link TL-WR3020](http://wiki.openwrt.org/toh/tp-link/tl-mr3020) can also be substituted.

### Hardware requirements

* A wifi router [supported by OpenWrt](http://wiki.openwrt.org/toh). Recommended: [TP-Link TL-WR703N](http://wiki.openwrt.org/toh/tp-link/tl-wr703n) ([buy on Amazon](http://www.amazon.com/gp/product/B005VEJ3GM/))
* A USB stick, anything over 1GB should work. Recommended: [Sandisk Cruzer Fit 8GB](http://www.sandisk.com/products/usb/drives/cruzer-fit/) ([buy on Amazon](http://www.amazon.com/SanDisk-Cruzer-SDCZ33-008G-B35-Flash-Drive/dp/B005FYNSUA))
* A computer with an Ethernet port
* An ethernet cable
* Optional: portable 5V battery ([buy on Amazon](http://www.amazon.com/dp/B005IHDVLU/))

### Preparing the USB stick

Your USB stick should be formatted as FAT 32, with a single partition. This is the default on most USB sticks, so you shouldn't have to do anything special.

1. Download occupy.here-r1.zip and unzip the contents. You should see a folder called "occupy.here".
2. Plug in your USB stick and copy the occupy.here folder onto it. Keep the original occupy.here folder on your computer, we'll need it in a minute.
3. Eject the USB stick and plug it into your wifi router.

### Preparing the wifi router

1. Turn off your computer's wifi and connect it via Ethernet cable to the wifi router.
2. Power up the wifi router by connecting the micro USB connector (next to the Ethernet) to a power source. When the blue light stops flashing, and stays solidly lit, you should be ready to continue.
3. (DHCP?) Load http://192.168.1.1/ in a browser to access the default web admin interface, username **admin** password **admin**. (On the TL-MR3020 router, the URL is http://192.168.0.254/)
4. You should see a web interface in Mandarin Chinese. Don’t panic, this will be easy! Click the **last option** in the left-hand menu, then the **third sub-option** below that. (On the TL-MR3020 router, go to System Tools, then Firmware Upgrade.)
5. You should see a thin rectangular box with a button next to it. That is the **file selection box**. Click on it to browse for the firmware to flash onto the router. (On the 
6. Browse to the **occupy.here** folder on your computer, then look inside the **firmware** folder. Choose the file **tl-wr703n-factory.bin**.
7. Click the **lavendar button** below and to the left of the file selection box. Confirm by clicking **OK** and wait for the firmware to flash onto the router.
8. The router will automatically reboot and the default admin interface will attempt to reload (and fail), leaving you on a browser error page.

### Bootstrapping Occupy.here

