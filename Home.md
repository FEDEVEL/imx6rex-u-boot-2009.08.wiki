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

1. [Setup Ubuntu 9.04 Host](http://www.freescale.com/infocenter/topic/LHLTIB_UBUNTU/3862020.html)

2. [Install and Build LTIB](http://www.freescale.com/infocenter/topic/IMX6DQLXUG_SSD/2079152.html)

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