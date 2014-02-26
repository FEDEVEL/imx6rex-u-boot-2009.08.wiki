iMX6 Rex is an open source hardware project. 
Read more at: http://www.imx6rex.com/

###What has been done & How to:
* [Setup Linux virtual machine](wiki#setup-linux-virtual-machine)
* [Setup uBoot](wiki#setup-uboot)
* [Build initial uBoot](wiki#build-initial-uboot)
* [Customize uBoot code](wiki#customize-uboot-code)

***
###Setup Linux virtual machine
Follow these steps:

1. [Download Ubuntu 9.04] (http://old-releases.ubuntu.com/releases/9.04/ubuntu-9.04-desktop-i386.iso)
2. Download documentation [L3.0.35_4.1.0_LINUX_DOCS]
(https://www.freescale.com/webapp/Download?colCode=L3.0.35_4.1.0_LINUX_DOCS&location=null&fpsp=1&Parent_nodeId=1337695836026701499367&Parent_pageType=product&Parent_nodeId=1337695836026701499367&Parent_pageType=product)
3. Read and follow: Setting_Up_LTIB_Host.pdf
4. Download Source codes [L3.0.35_4.1.0_SOURCE_BSP](https://www.freescale.com/webapp/Download?colCode=L3.0.35_4.1.0_ER_SOURCE_BSP&appType=license&location=null&fpsp=1&WT_TYPE=Board%20Support%20Packages&WT_VENDOR=FREESCALE&WT_FILE_FORMAT=gz&WT_ASSET=Downloads&sr=74&Parent_nodeId=1337695836026701499367&Parent_pag)
5. sudo apt-get install texinfo
6. sudo apt-get install texlive-latex-base
7. sudo gedit /etc/texmf/fmt.d/10texlive-latex-base.cnf (comment out the two lines which are there)
8. sudo apt-get install texlive-latex-base
9. sudo apt-get install texlive
10. Read and follow: i.MX_6Dual6Quad_SABRE-SD_Linux_User's_Guide.pdf


###Setup uBoot

1. [Get uBoot source code](http://www.freescale.com/infocenter/topic/IMX6DQBSPPG/2379564.html)

2. [Prepare uBoot for new iMX6 Rex platform] (http://www.freescale.com/infocenter/topic/IMX6DQBSPPG/2379564.html)

###Build initial uBoot
I have created a script. To compile your uBoot just run this 
```
cd ltib/rpm/BUILD/u-boot-2009.08/

./build_u-boot.sh 
```

Here is, what is inside the script
```
./ltib -m prep -p u-boot

cd rpm/BUILD/u-boot-2009.08

make ARCH=arm 
CROSS_COMPILE=/opt/freescale/usr/local/gcc-4.6.2-glibc-2.13-linaro-multilib-2011.12/fsl-linaro-toolchain/bin/arm-none-linux-gnueabi- distclean

make ARCH=arm 
CROSS_COMPILE=/opt/freescale/usr/local/gcc-4.6.2-glibc-2.13-linaro-multilib-2011.12/fsl-linaro-toolchain/bin/arm-none-linux-gnueabi- mx6q_sabresd_config

make ARCH=arm 
CROSS_COMPILE=/opt/freescale/usr/local/gcc-4.6.2-glibc-2.13-linaro-multilib-2011.12/fsl-linaro-toolchain/bin/arm-none-linux-gnueabi-
```
This initial build was successful and the code was uploaded to Github as "Initial version".

### Customize uBoot code
Note: iMX6 Rex machine has been registered at: [http://www.arm.linux.org.uk/developer/machines/](http://www.arm.linux.org.uk/developer/machines/)

Machine ID info: mx6q_rex / MACH_MX6Q_REX / MX6Q_REX / 4777

Follow [Customize iMX6 Board Code](http://www.freescale.com/infocenter/topic/IMX6DQBSPPG/2379555.html)

### Flashing uBoot to SPI via Serial console
```
//BE AWARE OF U-BOOT FILE LENGTH, YOU MAY WANT TO CHANGE THE 0x80000!!!
mw.b 0x10800000 0xFF 0x80000 //fill the part of the DRAM where u-boot image will be loaded wit 0xFF
loadb //enter u-boot into 
//now use in your terminal: Load file -> Kermit -> Send -> select u-boot.bin file
sf probe 3:2 //iMX6 Rex Boot SPI Flash is on ECSPI3 and CS2
sf erase 0x0 0x80000 //erase SPI memory
sf write 0x10800000 0x0 0x80000 //flash the u-boot from ram to SPI
```
### Flashing uBoot to SPI via Ethernet
```
//BE AWARE OF U-BOOT FILE LENGTH, YOU MAY WANT TO CHANGE THE 0x80000!!!
mw.b 0x10800000 0xFF 0x80000 //fill the part of the DRAM where u-boot image will be loaded wit 0xFF
tftp 0x10800000 u-boot.bin //download uboot from your server
sf probe 3:2 //iMX6 Rex Boot SPI Flash is on ECSPI3 and CS2
sf erase 0x0 0x80000 //erase SPI memory
sf write 0x10800000 0x0 0x80000 //flash the u-boot from ram to SPI
```
or use one line command
```
mw.b 0x10800000 0xFF 0x80000;tftp 0x10800000 u-boot.bin;sf probe 3:2;sf erase 0x0 0x80000;sf write 0x10800000 0x0 0x80000
```
### Programming eFUSES - Example
```
//UNLESS YOU ARE 100% SURE WHAT YOU ARE DOING, NEVER EVER USE THIS COMMAND
//IF YOU DO SOMETHING WRONG, YOUR BOARD MAY NEVER BOOT AGAIN!!!
//Note: The index is: eFUSE Address - 0x400 / 10 e.g. address 0x400 = index 0; 
//address 0x450 = index 5; address 0x620 = index 22

//read eFuses
$ imxotp read 0

//write eFuses
$ imxotp blow --force 22 0x11223344 //program MAC address
```

### Programming eFUSES - MAC Address
```
//!!BEAWARE: Once you blow a bit to 1, it can NOT be changed back to 0!!
// Voipac MAC addresses start from 00:0d:15
// iMX6 Rex available MAC Addresses from 00:0d:15:00:bc:4a to 00:0d:15:00:bc:53

// example MAC Address: 00:0d:15:00:bc:4a
imxotp blow --force 22 0x1500bc4a
imxotp blow --force 23 0x000d
```
### Programming eFUSES - iMX6 Rex Booting from SPI
```
//!!BEAWARE: Once you blow a bit to 1, it can NOT be changed back to 0!!
//BE SURE YOU ARE DOING IT RIGHT - THIS IS THE CORRECT SETTING FOR iMX6 REX SPI BOOT
//THE iMX6 REX SPI IS CONNECTED TO ECSPI3 and CS2
$ imxotp blow --force 5 0x2A000030
$ imxotp blow --force 6 0x10
```

### Booting from Ethernet
```
//Be sure you have these defined, otherwise Ethernet will not work
setenv netdev eth0
setenv ethprime FEC0
setenv ethact FEC0
setenv ethaddr 00:01:02:03:04:05 //you can use this for testing, but a proper mac address should be used
setenv fec_addr 00:01:02:03:04:05 

//be sure that your nfsroot is correct, check the IP and path were your 
//filesystem is located - should point to the machine where you compile the Linux and uBoot
setenv bootargs 'console=ttymxc0,115200 root=/dev/nfs ip=dhcp nfsroot=192.168.0.86:/home/fedevel/ltib/rootfs,v3,tcp'
setenv nfsroot '/home/fedevel/ltib/rootfs'
saveenv
//REBOOT now
```

My latest printenv - boots from Ethernet
```
Rex U-Boot > printenv
baudrate=115200
netmask=255.255.255.0
loadaddr=0x10800000
rd_loadaddr=(0x1300000)
netdev=eth0
uboot=u-boot.bin
kernel=uImage
bootargs_base=setenv bootargs console=ttymxc0,115200
bootcmd_net=run bootargs_base bootargs_nfs; tftpboot ${loadaddr} ${kernel}; bootm
bootargs_mmc=setenv bootargs ${bootargs} ip=dhcp root=/dev/mmcblk0p1 rootwait
bootcmd_mmc=run bootargs_base bootargs_mmc; mmc dev 3; mmc read ${loadaddr} 0x800 0x2000; bootm
bootcmd=run bootcmd_net
bootdelay=5
ethact=FEC0
ethprime=FEC0
ipaddr=192.168.0.150
serverip=192.168.0.86
bootargs_nfs=setenv bootargs ${bootargs} root=/dev/nfs rootdelay=4 ip=dhcp nfsroot=${serverip}:${nfsroot},v3,tcp
nfsroot=/home/fedevel/ltib/rootfs
stdin=serial
stdout=serial
stderr=serial
bootargs=console=ttymxc0,115200 root=/dev/nfs rootdelay=4 ip=dhcp nfsroot=192.168.0.86:/home/fedevel/ltib/rootfs,v3,tcp
ethaddr=00:01:02:03:04:05
fec_addr=00:01:02:03:04:05

Environment size: 900/8188 bytes
Rex U-Boot >
```
### Booting from SD
```
run bootargs_base bootargs_mmc; mmc dev 2; ext2load mmc 2 0x10800000 uImage 3850776; bootm 0x10800000
```
Printenv - boots from SD
```
Rex U-Boot > printenv
baudrate=115200
netmask=255.255.255.0
loadaddr=0x10800000
rd_loadaddr=(0x1300000)
netdev=eth0
uboot=u-boot.bin
kernel=uImage
bootargs_base=setenv bootargs console=ttymxc0,115200
bootcmd_net=run bootargs_base bootargs_nfs; tftpboot ${loadaddr} ${kernel}; bootm
bootdelay=5
ethact=FEC0
ethprime=FEC0
serverip=192.168.0.86
ethaddr=00:01:02:03:04:05
fec_addr=00:01:02:03:04:05
nfsroot=/home/fedevel/boundary_fs
ipaddr=192.168.10.100
gatewayip=192.168.10.1
bootargs_nfs=setenv bootargs ${bootargs} root=/dev/nfs rootdelay=4 ip=dhcp nfsroot=${serverip}:${nfsroot},v3,tcp video=mxcfb0:dev=ldb,LDB-XGA,if=RGB666 vmalloc=400M fbmem=28M fbcon=28M
bootcmd=run bootcmd_mmc
bootargs=console=ttymxc0,115200 ip=dhcp root=/dev/mmcblk0p1 rootwait
bootcmd_mmc=run bootargs_base bootargs_mmc; mmc dev 2; ext2load mmc 2 0x10800000 uImage 3850776; bootm 0x10800000
bootargs_mmc=setenv bootargs ${bootargs} ip=192.168.10.100:::255.255.255.0 root=/dev/mmcblk0p1 rootwait
stdin=serial
stdout=serial
stderr=serial

Environment size: 989/8188 bytes
Rex U-Boot >
```
### Booting - kernel downloaded from SD, filesystem used from SATA
```
setenv bootcmd_mmc 'run bootargs_base bootargs_mmc; mmc dev 1; ext2load mmc 1 0x10800000 uImage 3850776; bootm 0x10800000'
setenv bootargs_mmc 'setenv bootargs ${bootargs} ip=192.168.10.99:::255.255.255.0 root=/dev/sda1 rootwait'
```
### Booting - kernel downloaded from server, filesystem used from SD
```
Rex U-Boot > tftp 0x10800000 uImage
Rex U-Boot > run bootargs_base bootargs_mmc; bootm 0x10800000
```
### Booting - kernel downloaded SD, filesystem used from SATA
```
Rex U-Boot > setenv bootargs_sata 'setenv bootargs ${bootargs} ip=dhcp root=/dev/sda1 rootwait'
Rex U-Boot > setenv bootcmd_sata 'run bootargs_base bootargs_sata; mmc dev 1; ext2load mmc 1 0x10800000 uImage 3850776; bootm 0x10800000'
Rex U-Boot > setenv bootcmd 'ping 192.168.10.1; run bootcmd_sata'
```