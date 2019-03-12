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
 
