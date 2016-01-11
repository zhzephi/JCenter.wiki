# 使用指南
在项目目录下有local.properties文件，打开看到如下

`sdk.dir=D\:\\Android-sdk`

`bintray.user=[bintray.user]`

`bintray.apikey=[bintray.apikey]`

`bintray.gpg.password=[bintray.gpg.password]`

上面内容为bintray的user、apikey写成自己的，gpg.password为自己的加密密钥，如果不写导致生成的文件不能同步

在Terminal中执行如下命令进行bintray上传环境的安装

`gradlew install`

在Terminal中执行如下命令进行bintray的上传

`gradlew bintrayUpload`

