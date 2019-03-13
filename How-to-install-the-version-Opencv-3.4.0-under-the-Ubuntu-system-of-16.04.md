### 安装步骤如下：
1.在官网下载opencv安装包，我安装的是3.4.0版本的opencv，其他版本的配置方法异曲同工。 官网的下载链接http://opencv.org/releases.html，选择sources版本.

2.如果有图形界面，直接右击文件，就会有解压选项。如果右击没有解压选项，可以先安装压缩和解压功能，然后执行命令解压。

3.进入到解压后的文件包中，就会看到有3rdparty等多个文件。

4.安装依赖库和cmake。如果提醒需要apt-get update，那就先sudo su进入root权限，再sudo apt-get update，然后逐一执行下面的命令。如果没有提醒，就直接逐一执行以下的命令。

     命令1：sudo apt-get install cmake
     命令2：sudo apt-get install build-essential libgtk2.0-dev libavcodec-dev libavformat-dev libjpeg.dev libtiff4.dev libswscale-dev libjasper-dev

5.安装完cmake之后逐一执行以下命令 ,创建编译文件夹build，不创建的会提示（如下图） 

     命令1： mkdir my_build_dir 
     命令2: cd my_build_dir

6.执行以下命令进行cmake一下。

     命令：cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..

**注意：如果已经在新的文件夹中编译，但是还会出现之前的报错，把cmakecache.txt删了再编译就可**





