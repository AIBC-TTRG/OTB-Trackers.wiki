**Author:** Zhu Chunli

### Envoiroment:

(1).System:Ubuntu system

(2).Software:Working with a Terminal Command

(3).Language:C++ language

### Running：

`1.Complete the installation of the environment;`

`2.Download the project named OpenTLD_OpenCV_C++;(https://github.com/AIBC-TTRG/OTB-Trackers/tree/master/OpenTLD_OpenCV_C%2B%2B)`

`3.Push your dataset into /dataset/, like:(/home/zcl/OpenTLD_OpenCV3/dataset/Basketball/Basketball.mp4);`

`4.cd OpenTLD;`

`5.mkdir build;`

`6.cd build;`

`7.cmake ../src/`

`8.make`

`9.cd ../bin/`

`10. ./run_tld -p /home/zcl/OpenTLD_OpenCV3/parameters.yml -s /home/zcl/OpenTLD_OpenCV3/dataset/Basketball/Basketball.mp4 `

`11. ./run_tld -p /home/zcl/OpenTLD_OpenCV3/parameters.yml -s /home/zcl/OpenTLD_OpenCV3/dataset/Basketball/Basketball.mp4 -b /home/zcl/OpenTLD_OpenCV3/dataset/Basketball/init_rect.txt `

**That's how the operating system works. Problems encountered during operation in a problem set folder.**