###Setup Github

If you are going to modify the source, you may want to setup github. This is how it can be done. 

You need to have account here. Also, before you start using github, you need to run these two commands on your PC:
```
git config --global user.name "Billy Everyteen"
git config --global user.email "username@users.noreply.github.com"
```

Now to the YOCTO. Be sure, you rename the original .git directory. As an example, we are going to setup github for uBoot placed inside "YOCTO":

```
cd ~/fsl-community-bsp/build/tmp/work/imx6qsabresd-poky-linux-gnueabi/u-boot-fslc/v2014.01-r0/git
mv .git orig.git
git init
git add .
git commit -m 'Initial version'
git remote add origin https://github.com/FEDEVEL/imx6-uboot-2014.01.git
git push -u origin master
```
If you have problems to use -u, for a new repository, you can also use 'git push -f origin master'. Do not use -f for existing repository, it may rewrite it!

Start a new branch called "initial_changes"
```
git branch initial_changes
git push origin initial_changes
git checkout initial_changes
git branch
git remote add initial_changes https://github.com/FEDEVEL/imx6-uboot-2014.01.git
```

Just to test if everything is working oki, make a change in one of the files(e.g. change name of the board):
```
gedit ~/fsl-community-bsp/build/tmp/work/imx6qsabresd-poky-linux-gnueabi/u-boot-fslc/v2014.01-r0/git/board/freescale/mx6sabresd/mx6sabresd.c
```
Find: `puts("Board:` and change it to your board name.

Now, lets try to upload the change to github, to be sure everything is working oki:
```
git add .
git branch
git diff origin/initial_changes
git commit -m 'Initial change: Board name change'
git push origin initial_changes
```

If you can see the change in github correctly, you can also try re-compile uboot. Have a look if you will see the new board name:
```
cd ~/fsl-community-bsp/build/
bitbake u-boot-fslc -c compile -f
bitbake core-image-base
```
Check if the files were compiled. See if the timestamp of the files is ok:
```
ls -la tmp/deploy/images/imx6qsabresd/
```
Insert SD card. Check how it's mounted: `dmesg | tail`. Use the correc /dev/??? and copy the images to SD:
```
sudo dd if=tmp/deploy/images/imx6qsabresd/core-image-base-imx6qsabresd.sdcard of=/dev/sdb
umount /media/Boot\ imx6qs
```

Remove the SD from PC and insert it into the iMX6 Rex SD slot placed on the edge. Connect power. Once you are in uboot, insert this command to boot from SD:
```
mw.l 0x020d8040 0x3040; mw.l 0x020d8044 0x10000000; reset
```