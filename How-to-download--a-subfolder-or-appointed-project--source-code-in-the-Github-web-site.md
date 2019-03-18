**Author:** Zhu Chunli 

**Question:比如别人把一些资料传到 GitHub 上做分类归档，我怎么才能下载单一分类文件夹？**

### method:
1.在ubuntu系统下，点击下载链接：http://kinolien.github.io/gitzip/ 

2.在Download旁边的输入框输入单个文件夹的路径（也就是文件夹的链接），直接点击Download

3.下载完成后会弹出一个框，选择保存，在跟目录的Downlads那里即可得到一个压缩包，解压即可得到所需要的文件夹。

--------------------- --------------------- --------------------- 

**Question:如何通过git命令行从github上下载指定branch的项目源码？**

### method:

当我们只需要下载支线代码，不需要下载主线代码时，我们可以通过如下的命令来完成。

     输入命令：git clone -b 分支名 git地址

下面我举个例子来进一步说明。

例如：主线是hydro-devel，需要下载indigo-devel版本时，命令如下：

      git clone -b indigo-devel https://github.com/AaronMR/Learning_ROS_for_Robotics_Programming_2nd_edition.git




