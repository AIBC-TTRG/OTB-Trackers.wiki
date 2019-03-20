**Author:** Zhu Chunli 

**Envoiroment:**

(1).System:Ubuntu system

(2).Software:MATLAB R2016b 
              
(3).Language:matlab language

**Procedures:**

(1).Open matlab;

(2).Add the path of project;

(3).Put the video sequences into file ‘/home/zcl/BIT_Matlab/sequence12/Woman/img’;

(4).Initialize the position in the first frame in ‘/home/zcl/BIT_Matlab/sequence12/Woman\groundtruth_rect.txt’; The setup has the format  [x y width height] where “x,y ” are the coordinate of left top point of the rectangle.

(5).run “run_tracker.m”

**Introduction:**

`Visual tracking is challenging due to image variations caused by various factors, such as object deformation, scale change, illumination change, and occlusion. Given the superior tracking performance of human visual system (HVS), an ideal design of biologically inspired model is expected to improve computer visual tracking. This is, however, a difficult task due to the incomplete understanding of neurons’ working mechanism in the HVS. This paper aims to address this challenge based on the analysis of visual cognitive mechanism of the ventral stream in the visual cortex, which simulates shallow neurons (S1 units and C1 units) to extract low-level biologically inspired features for the target appearance and imitates an advanced learning mechanism (S2 units and C2 units) to combine generative and discriminative models for target location. In addition, fast Gabor approximation and fast Fourier transform are adopted for real-time learning and detection in this framework. Extensive experiments on large-scale benchmark data sets show that the proposed biologically inspired tracker performs favorably against the state-of-the-art methods in terms of efficiency, accuracy, and robustness.`

**That's how the operating system works. Problems encountered during operation in a problem set folder.**