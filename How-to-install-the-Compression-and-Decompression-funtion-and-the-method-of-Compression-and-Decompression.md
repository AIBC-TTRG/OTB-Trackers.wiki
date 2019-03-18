**Author:** Zhu Chunli 

### 安装压缩解压功能的方法如下：
   1、压缩功能

      安装 sudo apt-get install rar

      卸载 sudo apt-get remove rar

   2、解压功能

    安装 sudo apt-get install unrar

    卸载 sudo apt-get remove unrar

### 带格式的解压或压缩的方法：          

1、.rar格式：
             解压：rar x FileName.rar

             压缩：rar a FileName.rar DirName

2、.tar格式：

         解包：tar xvf FileName.tar

         打包：tar cvf FileName.tar DirName

        （注：tar是打包，不是压缩！）

3、.gz格式：

         解压1：gunzip FileName.gz

         解压2：gzip -d FileName.gz

         压缩：gzip FileName

4、.tar.gz格式：

         解压：tar zxvf FileName.tar.gz

         压缩：tar zcvf FileName.tar.gz DirName

5、.bz2格式：

         解压1：bzip2 -d FileName.bz2

         解压2：bunzip2 FileName.bz2

         压缩： bzip2 -z FileName

6、.tar.bz2格式：

         解压：tar jxvf FileName.tar.bz2

         压缩：tar jcvf FileName.tar.bz2 DirName

7、.bz格式：

         解压1：bzip2 -d FileName.bz

         解压2：bunzip2 FileName.bz

8、.tar.bz

         解压：tar jxvf FileName.tar.bz

9、.Z格式：

         解压：uncompress FileName.Z
         压缩：compress FileName

10、.tar.Z格式：

         解压：tar Zxvf FileName.tar.Z

         压缩：tar Zcvf FileName.tar.Z DirName

11、.tgz格式：

         解压：tar zxvf FileName.tgz

12、.tar.tgz格式：

         解压：tar zxvf FileName.tar.tgz

         压缩：tar zcvf FileName.tar.tgz FileName

13、.zip格式：

         解压：unzip FileName.zip

         压缩：zip FileName.zip DirName

14、.rar格式：

         解压：rar a FileName.rar

         压缩：rar e FileName.rar

15、.lha格式：

         解压：lha -e FileName.lha

         压缩：lha -a FileName.lha FileName