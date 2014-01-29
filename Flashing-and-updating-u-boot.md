Note: This page describes a process of flashing u-boot to a new module.
###Download a u-boot via USB
When the board will be flashed for the VERY FIRST time (SPI Flash does not contain any u-boot) the BOOT_MODE signal should be left open.

Explanation: When the board is run the very fist time, eFUSE BT_FUSE_SEL = 0. If in this case Serial download boot mode is used (BOOT MODE tied to GND), then the settings are controlled from the GPIO pins (The settings will be wrong, the board will not boot up - Rex have not any setting resistors). If eFuses mode is used (BOOT MODE open), the setting are controlled from the eFUSEs. For more info go to the iMX6 Quad Manual page 395 Table 8-4.

Note: If the board u-boot will be reflashed via USB Mode (but better option may by serial console), BOOT MODE must be tied to GND (because now eFUSE BT_FUSE_SEL = 1).
Make sure that USB0 is directed to the connector via the u-boot will be sent. (e.g. if Development BB is used USB0 series resistors need to connect the USB Micro connector. USB0 Micro needs to be set as a slave.)
Make sure the serial console is connected.

After powering up the current should rise from 80mA to appr. 160mA if the board goes to USB Mode.
Run the MfgTool2 (lacated at w:\WORK\FEDEVEL\iMX6 Rex Module\V1I1\Software\Mfgtools-Rel-4.0.0_130424_MX6Q_UPDATER\MfgTool2.exe).

If everything is set correct the MFG Tool will see the board (name HID-compliant device is used). Press start to load the kernel. The u-boot will run and is accesable via serial console.
###Flashing u-boot to SPI Flash Via Serial terminal
```
//BE AWARE OF U-BOOT FILE LENGTH, YOU MAY WANT TO CHANGE THE 0x80000!!!
$ mw.b 0x10800000 0xFF 0x80000 //fill the part of the DRAM where u-boot image will be loaded wit 0xFF
$ loadb //enter u-boot into 
//now use in your terminal: Load file -> Kermit -> Send -> select u-boot.bin file
$ sf probe 3:2 //iMX6 Rex Boot SPI Flash is on ECSPI3 and CS2
$ sf erase 0x0 0x80000 //erase SPI memory
$ sf write 0x10800000 0x0 0x80000 //flash the u-boot from ram to SPI
```
### Programming eFUSES - MAC Address
Update the value to be flashed according to the assigned MAC Address.
```
//!!BEAWARE: Once you blow a bit to 1, it can NOT be changed back to 0!!
// Voipac MAC addresses start from 00:0d:15
// iMX6 Rex available MAC Addresses from 00:0d:15:00:bc:4a to 00:0d:15:00:bc:53

// example MAC Address: 00:0d:15:00:bc:4a
$ imxotp blow --force 22 0x1500bc4a
$ imxotp blow --force 23 0x000d
```
### Programming eFUSES - iMX6 Rex Booting from SPI
All two command are necessary! If the second command is not used, the CPU will attempt to get the boot config from GPIO pins.
```
//!!BEAWARE: Once you blow a bit to 1, it can NOT be changed back to 0!!
//BE SURE YOU ARE DOING IT RIGHT - THIS IS THE CORRECT SETTING FOR iMX6 REX SPI BOOT
//THE iMX6 REX SPI IS CONNECTED TO ECSPI3 and CS2
$ imxotp blow --force 5 0x2A000030
$ imxotp blow --force 6 0x10
```
####The settings description:
flash to Address 0x450 0x2A000030:
* 0x450[7:0] BOOT_CFG1 - 0x30: Override Pad Settings; BT_TOGGLEMODE = 1 - Toggle-Mode NAND
* 0x450[15:8] BOOT_CFG2 - 0x00
* 0x450[23:16] BOOT_CFG3 - 0x00
* 0x450[31:24] BOOT_CFG2 - 0x2A: Port Select = 010 - eCSPI3; SPI Addressing = 1 - 3-bytes(24-bit); CS select = 10 - CS#2

flash to Address 0x460 0x10:
* 0x460[7:0] BOOT_CFG1 - 0x10: BT_FUSE_SEL = 1

From now the CPU bootloader will start u-boot from SPI Flash.
###Update u-boot
Note: This setting are used to get the kernel and filesystem from SD card.
Thing to update for each board:
* ethaddr: set MAC Address for each board different
* fec_addr: set MAC Address for each board different
* serverip: check server IP adrress (if boot from SD not used)
* ipaddr: for each board set own IP address - this IP address should be changed also in bootargs_mmc

```
$ setenv ethprime 'FEC0'
$ setenv bootdelay '5'
$ setenv ethaddr '00:01:02:03:04:09'
$ setenv fec_addr '00:01:02:03:04:09'
$ setenv serverip '192.168.0.80'
$ setenv nfsroot '/home/fedevel/linaro_fs'
$ setenv ipaddr '192.168.10.93'
$ setenv gatewayip '192.168.10.1'
$ setenv bootargs 'console=ttymxc0,115200 ip=dhcp root=/dev/mmcblk0p1 rootwait'
$ setenv bootargs_nfs 'setenv bootargs ${bootargs} root=/dev/nfs rootdelay=4 ip=dhcp nfsroot=${serverip}:${nfsroot},v3,tcp video=mxcfb0:dev=ldb,LDB-XGA,if=RGB666 vmalloc=400M fbmem=28M fbcon=28M'
$ setenv bootargs_mmc 'setenv bootargs ${bootargs} ip=192.168.10.93:::255.255.255.0 root=/dev/mmcblk0p1 rootwait'
$ setenv bootcmd_mmc 'run bootargs_base bootargs_mmc; mmc dev 2; ext2load mmc 2 0x10800000 uImage 3850776; bootm 0x10800000'
$ setenv bootcmd 'ping 192.168.10.110; run bootcmd_mmc'
$ saveenv
```
Note: The ping command is needed to temporarily fix the ethernet software issue.

Note: If the SD card will be mounted in Hinge-manual insertion SD socket replace the last two setenv commands:
```
$ setenv bootcmd_mmc 'run bootargs_base bootargs_mmc; mmc dev 1; ext2load mmc 1 0x10800000 uImage 3850776; bootm 0x10800000'
$ setenv bootcmd 'ping 192.168.10.110; run bootcmd_mmc'
$ saveenv
```