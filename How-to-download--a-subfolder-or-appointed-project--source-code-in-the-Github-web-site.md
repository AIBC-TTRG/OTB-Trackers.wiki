**Question:比如别人把一些资料传到 GitHub 上做分类归档，我怎么才能下载单一分类文件夹？**

### method:
1.点击链接：http://kinolien.github.io/gitzip/

2.输入单个文件夹的路径（也就是文件夹的链接），直接点击Download

3.下载完成后，在跟目录的Downlads那里得到一个压缩包，解压即可得到所需要的文件夹。

--------------------- --------------------- --------------------- 

**Question:如何通过git命令行从github上下载指定branch的项目源码？**

### method:

不下载主线代码，只下载支线代码:

     输入命令：git clone -b 分支名 git地址

例如：主线是hydro-devel，我们想下载indigo-devel版本，命令如下：

      git clone -b indigo-devel https://github.com/AaronMR/Learning_ROS_for_Robotics_Programming_2nd_edition.git




