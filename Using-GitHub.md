Initial commit:
```
git init

git add .

git commit -m 'Initial version'

git remote add origin https://github.com/FEDEVEL/imx6rex-u-boot-2009.08.git

git push -f origin master //-f can be used only for very first time!!! Do not use it later
```

Adding readme.md file:
```
vi readme.md

touch readme.md

git add readme.md

git commit -m 'Readme update'

git push origin master
```

Creating branch
```
//be sure your master is be uptodate
$ git pull origin master

//Create the branch on your local machine :
$ git branch <name_of_your_new_branch>

//Push the branch on github :
$ git push origin <name_of_your_new_branch>

//Switch to your new branch :
$ git checkout <name_of_your_new_branch>

//When you want to commit something in your branch, be sure to be in your branch.
//You can see all branches created by using
$ git branch 

//Add a new remote for your branch :
$ git remote add <name_of_your_remote> <url>
```

Upload the changes to GitHub
```
//Check current user name
$ git config user.email

//Check current branch
$ git branch 

//Add file contents to the staging area
$ git add .

//Commit the changes
$ git commit -m 'your comment here'

//Check the changes before uploading them
$ git diff origin/uboot_initial_changes

//Push changes from your commit into your branch :
$ git push origin uboot_initial_changes
```
Synchronize your local source code from github, keep your local changes
```
$ git pull origin uboot_initial_changes
```

Download the latest code from github
```
$ git fetch origin
$ git reset --hard origin/master
```
Delete branch
```
//only use these if you know what you are doing :)
//Delete a branch on your local filesytem :
$ git branch -d <name_of_your_new_branch>

//Delete the branch on github :
$ git push origin :<name_of_your_new_branch>
//The only difference it's the : to say delete.
```

Change github user
```
//check current user
$ git config user.email
//change user
$ git config --global user.email "me@here.com"
```

Clone specific branch from github (e.g. first source code installation)
```
fedevel@fedevel-ubuntu:~/ltib/rpm/BUILD$ git clone -b uboot_initial_changes https://github.com/FEDEVEL/imx6rex-u-boot-2009.08.git
Cloning into 'imx6rex-u-boot-2009.08'...
remote: Reusing existing pack: 7114, done.
remote: Total 7114 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (7114/7114), 28.22 MiB | 580.00 KiB/s, done.
Resolving deltas: 100% (2526/2526), done.
Checking connectivity... done.
fedevel@fedevel-ubuntu:~/ltib/rpm/BUILD$ 

//get particular commit
cd imx6rex-u-boot-2009.08
git checkout 11e7bdf1eb9643ad95aedd393da10d815a5fe126
```

"Fork" my own repository (used when I was starting Tiny, based on Rex)
```
git clone -b u-boot-2gb https://github.com/FEDEVEL/imx6rex-u-boot-2009.08.git
mv imx6rex-u-boot-2009.08 imx6tinyrex-u-boot-2009.08
cd imx6tinyrex-u-boot-2009.08/
rm -rf .git
rm -rf .gitignore
rm -rf .gitsaved/
git init
git add .
git commit -m 'Initial commit: A clone of iMX6 Rex u-boot-2gb'
git remote add origin https://github.com/FEDEVEL/imx6tinyrex-u-boot-2009.08.git
git push -f origin master
git branch u-boot-2gb
git push origin u-boot-2gb
git checkout u-boot-2gb
git branch

cd ..
cd tiny-u-boot-2009.08-updated-and-working/
rm -rf .git
cd ..
cd imx6tinyrex-u-boot-2009.08
sudo cp -prv .git ../tiny-u-boot-2009.08-updated-and-working/
cd ..
cd tiny-u-boot-2009.08-updated-and-working/
make ARCH=arm CROSS_COMPILE=/opt/freescale/usr/local/gcc-4.6.2-glibc-2.13-linaro-multilib-2011.12/fsl-linaro-toolchain/bin/arm-none-linux-gnueabi- distclean
git branch
git add .
git commit -m 'Initial changes from Rex to Tiny'
git diff origin/u-boot-2gb
git push origin u-boot-2gb
git pull origin u-boot-2gb

TEST IT
git clone -b u-boot-2gb https://github.com/FEDEVEL/imx6tinyrex-u-boot-2009.08.git
cd imx6tinyrex-u-boot-2009.08/
./build_u-boot.sh
```