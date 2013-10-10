iMX6 Rex is an open source hardware project. 
Read more at: http://www.imx6rex.com/

###What has been done & How to:
* [Setup Linux virtual machine](wiki#setup-linux-virtual-machine)
* [Test your setup: Build your first uBoot](wiki#test-your-setup-build-your-first-uboot)
* Prepare uBoot for new platform
* Build your first uBoot image

***
###Setup Linux virtual machine
Follow these steps

1. [Setup Ubuntu 9.04 Host](http://www.freescale.com/infocenter/topic/LHLTIB_UBUNTU/3862020.html)

2. [Install and Build LTIB](http://www.freescale.com/infocenter/topic/IMX6DQLXUG_SSD/2079152.html)

###Test your setup: Build your first uBoot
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

###Prepare uBoot for new platform
http://www.freescale.com/infocenter/topic/IMX6DQBSPPG/2379564.html