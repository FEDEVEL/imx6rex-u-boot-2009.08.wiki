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