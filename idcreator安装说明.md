# idcreator安装步骤与说明 

1.  准备一个linux操作系统的服务器，ub，centos都可以；
2.  git clone https://github.com/crosg/idCreator.git，下载最新版本的id生成器到当前目录，进入idCreator目录；
3.  cd lib，首先安装id生成器需要使用的一个网络库：libev。
4.  tar zxvf libev-4.15.tar.gz 解开压缩包，进入libev-4.15目录；
5.  执行./configurtion && make && make install 安装libev；
6.  安装完libev后，退出lib目录，进入idcreator目录，执行直接执行make，即可得到id生成器的可执行文件Idcreator；
7.  执行./Idcreator config/idcreator.config 即可启动id生成器；

说明：
    你也可以将Idcreator文件和配置文件cp到你想要的任何地方。这个没有关系。

## 出错说明
在安装完libev后，到目录idcreator执行make的时候，可能会出现libev.so找不到的情况（在某些系统上就出现了，比如centos），这是因为系统的ld缓存未更新，你只要给这个缓存刷新一下即可：

1. 执行命令：echo "/usr/local/lib" >> /etc/ld.so.conf.d/x86_x64_linux_libev.conf ；
2. ldconfig -v

如果你自定义了你的libev路径，请根据实际情况指定；

## 随系统启动
你需要在 /etc/rc.d/rc.local 文件中，添加如下代码：
   id生成器的绝对位置路径/Idcreator id生成器配置文件的绝对路径/idcreator.config
