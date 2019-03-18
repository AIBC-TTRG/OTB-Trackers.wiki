**Author:** Zhu Chunli

### 安装步骤如下：
1.在官网下载opencv安装包，我安装的是3.4.0版本的opencv，其他版本的配置方法异曲同工。 官网的下载链接http://opencv.org/releases.html，选择sources版本.

2.如果有图形界面，直接右击文件，就会有解压选项。如果右击没有解压选项，可以先安装压缩和解压功能，然后执行命令解压。

3.进入到解压后的文件包中，就会看到有3rdparty等多个文件。

4.安装依赖库和cmake。如果提醒需要apt-get update，那就先sudo su进入root权限，再sudo apt-get update，然后逐一执行下面的命令。如果没有提醒，就直接逐一执行以下的命令。

     命令1：sudo apt-get install cmake
     命令2：sudo apt-get install build-essential libgtk2.0-dev libavcodec-dev libavformat-dev libjpeg.dev libtiff4.dev libswscale-dev libjasper-dev

5.安装完cmake之后逐一执行以下命令 ,创建编译文件夹build，不创建的会提示（如下图） 
![](https://github.com/AIBC-TTRG/Environment-Configuration/blob/master/img/opencv5.png)

     命令1： mkdir my_build_dir 
     命令2: cd my_build_dir

6.执行以下命令进行cmake一下。

     命令：cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..

**注意：如果已经在新的文件夹中编译，但是还会出现之前的报错，把cmakecache.txt删了再编译就可**

期间可能会下载一个东西，等待一会儿就可以（如下图）
 
![](https://github.com/AIBC-TTRG/Environment-Configuration/blob/master/img/opencv6.png)

7.执行以下命令，开始进行漫长的编译过程

     命令：sudo make

编译过程如图

![](https://github.com/AIBC-TTRG/Environment-Configuration/blob/master/img/opencv7.png)

8.执行以下命令。

     命令：sudo make install

过程如图：

![](https://github.com/AIBC-TTRG/Environment-Configuration/blob/master/img/opencv8.png)

9.上面的命令执行完毕后OpenCV编译过程就结束了，接下来配置一些OpenCV的编译环境，先把OpenCV的库添加到路径，从而可以让系统找到。

     命令:sudo gedit /etc/ld.so.conf.d/opencv.conf

执行此命令后打开的可能是一个空白的文件，不用管，只需要在文件末尾添加

     /usr/local/lib 

出现的文件如下图：

![](https://github.com/AIBC-TTRG/Environment-Configuration/blob/master/img/opencv9.png)

10.执行以下的命令，使刚才的配置路径生效

     命令：sudo ldconfig 

这个时候可能会提示错误如下图所示：

![](https://github.com/AIBC-TTRG/Environment-Configuration/blob/master/img/opencv10.png)

sbin/ldconfig.real: /usr/lib/nvidia-375/libEGL.so.1 不是符号连接 

/sbin/ldconfig.real: /usr/lib32/nvidia-375/libEGL.so.1 不是符号连接 

出现这个错误可能是由于系统BUG所致

     只需要分别输入上面图下部分的四行命令就可解决 
     命令1： sudo mv /usr/lib/nvidia-375/libEGL.so.1 /usr/lib/nvidia-375/libEGL.so.1.org 
     命令2： sudo mv /usr/lib32/nvidia-375/libEGL.so.1 /usr/lib32/nvidia-375/libEGL.so.1.org 
     命令3： sudo ln -s /usr/lib/nvidia-375/libEGL.so.375.39 /usr/lib/nvidia-375/libEGL.so.1 
     命令4： sudo ln -s /usr/lib32/nvidia-375/libEGL.so.375.39 /usr/lib32/nvidia-375/libEGL.so.1

11.执行命令，配置bash

     命令：sudo gedit /etc/bash.bashrc

在最末尾添加下面的代码:
     PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig 
     export PKG_CONFIG_PATH 

添加完成后并保存，然后执行如下命令使得配置生效

     命令：source /etc/bash.bashrc 

执行以下命令进行更新：

     命令：sudo updatedb 

**至此，opencv的安装都已经完成，接下来用一个小程序测试一下是否安装成功。**

在opencv-3.4.0/smaples/cpp/example_cmake目录下找到 cd，在这里我们可以看到这个目录里官方已经给出了一个cmake的example我们可以拿来测试下， 按顺序执行以下命令。

     命令1： cmake . 
     命令2： make 
     命令3：  ./opencv_example

**命令执行完成后，即可看到打开了摄像头，在左上角有一个hello opencv ，表示配置成功。**
