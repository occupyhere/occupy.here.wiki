If you have a router that's already running OpenWrt, these are the instructions of how you can install Occupy.here on it (or upgrade a router that's already running Occupy.here). You'll need SSH login credentials to the router, and an Ethernet cable to connect to it.

### Step 1: Connecting to the router

Turn off your computer's wifi and connect your computer to the router via Ethernet. You should make sure your Ethernet is configured to use an IP address like 192.168.1.2 (anything in the 192.168.1.XXX address space will work), subnet mask 255.255.255.0, and a router/gateway of 192.168.1.1. On OS X you can configure these in System Preferences > Network.

* Login via SSH: `ssh root@192.168.1.1`
* Once you're logged in, check on the router's mounted filesystems: `df -h`

If you see /usb in the resulting list of filesystems, and can navigate to the folder '/usb/occupy.here' (i.e., `cd /usb/occupy.here`), then you're in business. Go to Step 2A: Flashing the firmware from USB. If not, go to Step 2B: Flashing the firmware from a download.

***
### Step 2A. Flashing the firmware from USB

Login to SSH and run the following to flash flash the sysupgrade firmware onto your router (substitute `tl-mr3020-sysupgrade.bin` if your router is the [TL-MR3020](http://wiki.openwrt.org/toh/tp-link/tl-mr3020).

`mtd -r write /usb/occupy.here/firmware/tl-wr703n-sysupgrade.bin firmware`

That command will flash a fresh install of OpenWrt onto the router and then automatically reboot it. Continue onto Step 3: Running the bootstrap script.

***
### Step 2B: Flashing the firmware from a download

If you didn't see /usb mounted, or don't have an occupy.here folder on the USB stick, *or* if you just want to update to a new version of the firmware, you'll need to [download the latest release](http://downloads.occupyhere.org/occupy.here-latest.zip), unzip it, and then run these commands from your computer to transfer the firmware onto the router. (Substitute `tl-mr3020-sysupgrade.bin` in the next two commands if your router is the [TL-MR3020](http://wiki.openwrt.org/toh/tp-link/tl-mr3020).)

```
cd /path/to/occupy.here
scp firmware/tl-wr703n-sysupgrade.bin root@192.168.1.1:/tmp/
```

Next, log back into the router via SSH and install the firmware.

```
ssh root@192.168.1.1
mtd -r write /etc/tl-wr703n-sysupgrade.bin firmware
```

That command will flash a fresh install of OpenWrt onto the router and then automatically reboot it. Continue onto Step 3: Running the bootstrap script.

***
### Step 3: Running the bootstrap script

* Login to the router via telnet: `telnet 192.168.1.1`
* Enter `df -h` and make sure you have both /usb and /opt listed in the mounted filesystems. If you don't see them, just reboot the router. If they're still not appearing after a reboot something is probably going wrong.
* Run the bootstrap script:  
```
cd /usb/occupy.here/bootstrap
./install.sh
```

Installing the dependencies and configuring services may take a few minutes. If your /opt partition has been used before, you may get some warning messages about configuration files being backed up and symlinks already existing. Those are safe to ignore. Once the install process finishes, you should be able to start using Occupy.here.