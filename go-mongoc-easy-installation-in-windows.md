mgo依赖[go-mongoc](https://github.com/go-mongoc/mongoc)，该包在linux/mac os下可参照原[文档](https://github.com/go-mongoc/mongoc#linuxunixosx)进行安装

在windows下需要按照以下步骤安装：
1. 安装mingw-64并将安装后的mingw64下的bin目录加入系统变量PATH
2. 下载编译好的[mongo-c-driver.zip](http://pb.dev.jxzy.com/mongo-c-driver_release.zip)并解压至C盘根目录（或根据[原文档](https://github.com/go-mongoc/mongoc#windows)自行编译最新版的mongo-c-driver），将`C:\mongo-c-driver\bin`加入系统变量PATH
3. 执行`go get gopkg.in/mongoc.v1`