This is a diff of the `make menuconfig` default `.config` settings with what I've been using to compile the custom firmware:

```4c4
< # Sun Jan 19 23:22:57 2014
---
> # Thu Nov 28 16:14:11 2013
160c160
< CONFIG_TARGET_ar71xx_generic_Default=y
---
> # CONFIG_TARGET_ar71xx_generic_Default is not set
216c216
< # CONFIG_TARGET_ar71xx_generic_TLWR703 is not set
---
> CONFIG_TARGET_ar71xx_generic_TLWR703=y
400d399
< CONFIG_DEFAULT_kmod-ledtrig-usbdev=y
402d400
< CONFIG_DEFAULT_kmod-usb-ohci=y
460c458
< # CONFIG_BUILD_NLS is not set
---
> CONFIG_BUILD_NLS=y
529d526
< CONFIG_USE_UCLIBC=y
533d529
< CONFIG_GCC_VERSION_4_6_LINARO=y
535d530
< CONFIG_UCLIBC_VERSION_0_9_33=y
563c558
< # CONFIG_PACKAGE_block-mount is not set
---
> CONFIG_PACKAGE_block-mount=y
612d606
< # CONFIG_BUSYBOX_CONFIG_NOMMU is not set
1291d1284
< # CONFIG_BUSYBOX_CONFIG_HUSH is not set
1330c1323
< # CONFIG_PACKAGE_libpthread is not set
---
> CONFIG_PACKAGE_libpthread=y
1438,1439c1431,1432
< # CONFIG_PACKAGE_libcom_err is not set
< # CONFIG_PACKAGE_libext2fs is not set
---
> CONFIG_PACKAGE_libcom_err=y
> CONFIG_PACKAGE_libext2fs=y
1463,1464c1456,1457
< # CONFIG_PACKAGE_argp-standalone is not set
< # CONFIG_PACKAGE_libblkid is not set
---
> CONFIG_PACKAGE_argp-standalone=y
> CONFIG_PACKAGE_libblkid=y
1506c1499
< # CONFIG_PACKAGE_libuuid is not set
---
> CONFIG_PACKAGE_libuuid=y
1542c1535
< # CONFIG_PACKAGE_kmod-loop is not set
---
> CONFIG_PACKAGE_kmod-loop=y
1546c1539
< # CONFIG_PACKAGE_kmod-scsi-core is not set
---
> CONFIG_PACKAGE_kmod-scsi-core=y
1588c1581
< # CONFIG_PACKAGE_kmod-fs-ext4 is not set
---
> CONFIG_PACKAGE_kmod-fs-ext4=y
1600c1593
< # CONFIG_PACKAGE_kmod-fs-vfat is not set
---
> CONFIG_PACKAGE_kmod-fs-vfat=y
1641c1634
< # CONFIG_PACKAGE_kmod-lib-crc16 is not set
---
> CONFIG_PACKAGE_kmod-lib-crc16=y
1655c1648
< # CONFIG_PACKAGE_kmod-nls-cp437 is not set
---
> CONFIG_PACKAGE_kmod-nls-cp437=y
1660c1653
< # CONFIG_PACKAGE_kmod-nls-iso8859-1 is not set
---
> CONFIG_PACKAGE_kmod-nls-iso8859-1=y
1665c1658
< # CONFIG_PACKAGE_kmod-nls-utf8 is not set
---
> CONFIG_PACKAGE_kmod-nls-utf8=y
1857c1850
< # CONFIG_PACKAGE_kmod-usb-storage is not set
---
> CONFIG_PACKAGE_kmod-usb-storage=y
1963c1956
< # CONFIG_PACKAGE_e2fsprogs is not set
---
> CONFIG_PACKAGE_e2fsprogs=y
1988c1981
< # CONFIG_PACKAGE_blkid is not set
---
> CONFIG_PACKAGE_blkid=y
1995c1988
< # CONFIG_PACKAGE_swap-utils is not set
---
> CONFIG_PACKAGE_swap-utils=y
2032c2025
< # CONFIG_PACKAGE_rng-tools is not set
---
> CONFIG_PACKAGE_rng-tools=y```