### **Issue 1:**
**IndexError: arrays used as indices must be of integer (or boolean) type**
![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/Py-MDNet/others/error1.png)

Reason:

     矩阵的索引必须是整形而不是bool类型，由于python的版本问题导致相关代码写法不一样。

Conclusion: 

      1. 切换一下python的版本(将python的版本从python3切换到python2.7才能正常运行MD Net)
          1) `sudo update-alternatives --config python`;
          2) 输入数字0或1或2来进行切换python的版本;

### **Issue 2（CT）:**
**IndexError:Unable to read file '*'. No such file or directory.**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CT_Matlab/img/issue1.png)

Reason:
 
     没有找到相关的文件，或者是文件的路径出错。

Conclusion:

     load这里需要输入数据集文件的正确的路径。

### **Issue 3（CT）:**
**IndexError:Index exceeds matrix dimensions.**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CT_Matlab/img/isuue2.png)

Reason:
     
     引用矩阵元素超过界限了。比如矩阵A是4*4的，却引用了A(4,5)。

Conclusion:

     点击错误行的img_dir，往前找到相同的img_dir，并进行修改路径，路径是图片所处位置的路径。

### **Issue 4（CT）:**
**IndexError:Invalid file identifier. Use fopen to generate a valid file identifier.**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CT_Matlab/img/issue3.png)

Reason:

     执行的命令打开的文件无效。

Conclusion:

     输出需要写入的文件的路径错误，寻找到最终文件的路径，此路径是存储输出结果文件的路径。

### **Issue 5（CT）:**
**Question:如何测试一个数据的内容**

Conclusion:

     加入语句：disp(需要测试的内容相对应的变量)

### **Issue 6（CT）:**
**Question:如何测试出全部的数据内容**

Conclusion:

     加入语句：disp(代表全部测试内容的变量)

### **Issue 7（CT）:**
**Question:如何把数据输出到txt文件(此时只输出最后一帧的数据)**

Conclusion:

      加入下面的程序代码： 

       fid1=fopen('/home/zcl/CT_MATLAB/CT_code_v0/result/skating.txt'%存储输出结果的txt文件的路径,'w');
                                
       count=fprintf(fid1,' %f \n',initstate); 

### **Issue 8（CT）:**
**Question:如何把动态图像的所有帧的数据以列向量的形式输出**

Conclusion:

     在if条件语句里加入：fid1=fopen('/home/zcl/CT_MATLAB/CT_code_v0/result/skating.txt'%存储输出结果的txt文件的路径,'w'); 
     在循环语句里加入：count=fprintf(fid1,' %f \n',initstate); 
      此时输出的数据为列向量的形式，如图：

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CT_Matlab/img/answer7.png)

### **Issue 9（CT）:**
**Question:如何把动态图像的所有帧的数据以行向量的形式输出**

Conclusion:

     条件语句中加入程序 ：
       fp = fopen(filess,'wt');
         fprintf(fp, '%10d', initstate);
      fprintf(fp,'\n');
    循环语句中加入程序：
        [b1 b2]=size(initstate);
    % fprintf(fp,'%10d',i);
    %  fprintf(fp,'%10d',' ');
        for k = 1:b1
            for l = 1:b2
                fprintf(fp, '%10d', initstate(k,l));
            end
        end
     fprintf(fp,'\n'); 
     此时输出的数据为行向量的形式，如图：

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CT_Matlab/img/answer8.png)

### **Issue 10（KCF）:**

**IndexError:运行的程序没有成功且没有报错。**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/KCF_Matlab/img/issue10.png)

Reason:

    主程序的base_path的路径出错，识别不到视频序列。

Conclusion:

     修改路径为存储视频序列的文件夹的路径。

### **Issue11(KCF):**

**IndexError:No initial position or ground truth to load ("/home/zcl/KCF/sequence/bicycle/groundtruth_.txt.txt").**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/KCF_Matlab/img/issue11.png)

Reason:

    视频加载的文件夹路径错误。

Conclusion:

    点击load_video_info的程序文件，找到视频文件的路径并修改。

### **Issue12(KCF):**

**Question: 如何把目标跟踪的跟踪框的坐标点的数据输出到命令框里**

Conclusion:

    找到定义跟踪器的变量，然后加入语句：disp(测试的变量)

### **Issue13(KCF):**

**Question:如何把目标跟踪的跟踪框的坐标点的数据和跟踪框的宽度以及跟读的数据输出到命令框里**

Conclusion:

    找到定义跟踪框可视化的位置，在加入语句：disp(测试的变量)，这样就把整个跟踪框的数据打印出来了。

### **Issue14(BIT):**

**IndexError:运行程序后没有任何的响应**

Reason:

     检查主程序的base_path和addpath的路径是否正确。

Conclusion:

     修改base_path的路径为存储视频序列的文件夹的路径，addpath的路径为BIT文件夹的路径。

### **Issue15(BIT):**

**IndexError:弹出如图所示的命令窗口**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/BIT_Matlab/img/issue15.png)

Conclusion:

     需要输入命令窗口中的号码，按回车键即可。

### **Issue16(BIT):**

**IndexError:Invalid file identifier. Use fopen to generate a valid file identifier.**
![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/BIT_Matlab/img/issue16.png)

Reason:

     找不到存储输出结果的文件。

Conclusion:

     先找到定义存储输出结果文件的程序，然后修改路径即可。

### **Issue17(BIT):**

**Question:如何把目标跟踪的跟踪框的坐标点的所有数据输出到命令框里**

Conclusion:

      找到定义跟踪框可视化的位置，再加入语句：disp(测试的变量)，这样就把整个跟踪框的数据打印到命令框里。
      输出结果与源文件groundtruth_rect.txt的数据一致(输出部分结果如图)。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/BIT_Matlab/img/issue17.png)

### **Issue17(BIT):**

**Question:如何把目标跟踪的跟踪框的坐标点的所有数据输出到命令框里**

Conclusion:

      找到定义跟踪框可视化的位置，再加入语句：disp(测试的变量)，这样就把整个跟踪框的数据打印到命令框里。
      输出结果与源文件groundtruth_rect.txt的数据一致(输出部分结果如图)。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/BIT_Matlab/img/issue17.png)

### **Issue18(SRDCF):**

**IndexError:The file '/home/zcl/SRDCFdecon_Matlab/sequences/Couple/groundtruth_rect.txt' could not be opened because: No such file or directory.**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/SRDCFdecon_Matlab/img/issue19.png)

Reason:

     文件的路径出错。

Conclusion:

     修改文件路径，找到video_path，并进行修改。

### **Issue19(SRDCF):**

**IndexError:Invalid MEX-file '/home/zcl/SRDCFdecon_Matlab/mexResize.mexa64':
/home/zcl/MATLAB2016/R2016/bin/glnxa64/../../sys/os/glnxa64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found(required by /home/zcl/SRDCFdecon_Matlab/mexResize.mexa64).**

Conclusion:

     (1).先在路径Computer/usr/lib下搜索 libstdc++.so.6

     (2).搜索完后就会找到 libstdc++.so.6.21移动到 /home/zcl/MATLAB2016/R2016/sys/os/glnxa64 (也就是matlab安装的路径)

     (3).然后分别执行命令:

         命令1：cd /home/zcl/MATLAB2016/R2016/sys/os/glnxa64/

         命令2：sudo ln -s ./libstdc++.so.6 /home/zcl/MATLAB2016/R2016/sys/os/glnxa64/libstdc++.so.6

### **Issue20(COT):**

**IndexError:Unable to read file '/home/zcl/COT_Matlab/feature_extraction/lookup_tables/imagenet-vgg-m-2048.mat'. No suchfile or directory.**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/COT_Matlab/img/issue20.png)

Reason:

     在'/home/zcl/COT_Matlab/feature_extraction/lookup_tables/imagenet-vgg-m-2048.mat'.这个路径下没有imagenet-vgg-m-2048.mat模型。

Conclusion:

     下载imagenet-vgg-m-2048.mat模型，并放到上面的路径下。

### **Issue21(COT):**

**IndexError:Invalid file identifier. Use fopen to generate a valid file identifier.**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/COT_Matlab/img/issue21.png)

Reason: 

     fprintf函数打开的路径不对。

Conclusion:

     修改finalPath的路径为存储输出结果的路径。

### **Issue22(COT):**

**Question:如何把输出结果的数据显示到命令框上？**

Conclusion:

     找到fprintf函数，然后利用disp打印输出结果数据的变量。运行程序，如果命令框显示的数据与groundtruth_rect.txt的数据一致即完成。

### **Issue23(CSK_C++):**

**Question:在路径/home/zcl/CSK_C++ 下如何完成build文件夹的创建？**

Conclusion:

     1.在当前路径/home/zcl/CSK_C++下打开终端，输入命令 mkdir build 然后按回车键即可完成（终端的状态如图）。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue23.png)

     2.输入命令 ls 然后回车键，查看build文件夹。

     3.输入命令 cd build+Tab键，进入文件夹build

     4.输入命令 cmake .. （表示退回上一级的文件夹cmake），且运行cmake命令可以自动生成对应Makefile，从而控制make的编译过程（如图）。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue24.png)

     5.输入命令 ls 可以看到build文件夹里生成的内容（如图）。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue25.png)

     6.此时处于build文件夹下，输入命令 make 对Makefile文件进行编译（如图）。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue26.png)

     7.输入命令 cd bin+Tab键，进入bin文件夹

     8.输入命令 ls 查看bin文件夹下的内容，此时生成一个 csk 文件（如图），到此文件夹 build 的创建完成。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue27.png)

     9.输入命令 ./csk+Tab键，运行程序。

### **Issue24(CSK_C++):**

**IndexError:could not open groundtruth file: /home/zcl/Csk_C++/build/bin/sequence/OTB-100//subway/groundtruth_rect_handle2.txt**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue28.png)

Reason:

     groundtruth_rect_handle2.txt 文件的路径出错。

Conclusion:

     在主程序 main.cpp 修改路径 root_path 为 groundtruth_rect_handle2.txt 文件的路径即 /home/zcl/CSK_C++/build/bin/sequence/OTB-100/

### **Issue25(CSK_C++):**

**IndexError: open() error**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue29.png)

Reason:

     存储输入结果的文件打不开，路径出错。

Conclusion:

     打开主程序，搜索 open 函数，找到 resultFS.open 的路径，并进行修改。（/home/zcl/CSK_C++/build/bin/sequence/OTB-100/Subway/init_rect.txt）

     修改完成后运行程序，成功后如图。

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/CSK%20_C%2B%2B/img/issue30.png)

### **Issue26(OpenTLD_C++):**

**IndexError:执行cmake时产生Cannot find source file.**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/OpenTLD_OpenCV_C%2B%2B/img/issue26-1.png)
![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/OpenTLD_OpenCV_C%2B%2B/img/issue26-2.png)

Reason:

     找不到源文件，头文件链接不成功。

Conclusion:

     根据报错的提示，把每个程序的头文件的路径改成绝对路径，使其链接成功。

### **Issue27(OpenTLD_C++):**

**IndexError:capture device failed to open!**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/OpenTLD_OpenCV_C%2B%2B/img/issue27.png)

Reason:

     捕获设备失败，找不到视频图像。

Conclusion:

     执行视频图像的路径的命令，把路径改成绝对路径，如：./run_tld -p /home/zcl/OpenTLD_OpenCV3/parameters.yml -s /home/zcl/OpenTLD_OpenCV3/dataset/BlurBody/BlurBody.mp4 -b /home/zcl/OpenTLD_OpenCV3/dataset/BlurBody/init_rect.txt

### **Issue28(Struck_C++):**

**IndexError:could not load config file: config.txt**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/Struck_C%2B%2B/img/issue28.png)

Reason:

     没有找到文件config.txt，路径出错。

Conclusion:

     在src文件里找到主程序 main.cpp,把string configPath的路径改为config.txt的绝对路径。


### **Issue29(Struck_C++):**

**IndexError:could not parse sequence frames file**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/Struck_C%2B%2B/img/issue29.png)

Reason:

     无法解析视频帧文件，string framesFilePath的路径出错。

Conclusion:

     在src文件里找到主程序 main.cpp,把string framesFilePath的路径修改，如：把路径改为Woman_image_name.txt的绝对路径。


### **Issue30(Struck_C++):**

**IndexError:could not read frame: /home/zcl/Struck_C++/sequences/Woman/img/   1.jpg**

![](https://github.com/AIBC-TTRG/OTB-Trackers/blob/master/Struck_C%2B%2B/img/issue30.png)

Reason:

     图片输出的格式不对。

Conclusion:

     在src文件里找到主程序 main.cpp里定义图片格式的位置,打开数据集的文件夹查看图片格式，并修改成对应的格式。

**C语言里的输出格式：**

     1.“\n”表示换行 “%d”表示：按十进制整型数据的实际长度输出（结束之后不换行）。
     2.“%4d”表示：输出一个十进制整形数据，该数在输出的时候占4位，输出之后继续在后面做其他的两者的区别在于一个换行，一个没有换行。
     3.“%4d\n”表示：输出一个十进制整型数据，该数在输出的时候占4位，并在输出之后换行。
     4.“%4d\n”表示：输出一个十进制整型数据，该数在输出的时候占4位，并在输出之后换行。 


