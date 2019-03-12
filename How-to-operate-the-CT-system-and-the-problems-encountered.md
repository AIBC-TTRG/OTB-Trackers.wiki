### Envoiroment:

(1).System:Ubuntu system

(2).Software:MATLAB R2016b 
              
(3).Language:matlab language,assemble language,C language


### Procedures:

`(1).Open matlab;`

`(2).Add the path of project;`

`(3).Put the video sequences into file “/home/zcl/CT_MATLAB/CT_code_v0/data2/Walking”;`

`(4).Initialize the position in the first frame in “\data2\Walking\groundtruth_rect.txt”;The setup has the format [x y  width height] where “x,y ” are the coordinate of left top point of the rectangle.`

`(5).run “Runtracker.m”`

`(6).The parameters in the main function “Runtracker.m” can be tuned as follows.`

1.“trparams.init_postrainrad” is the search radius for the positive sample; This parameter can be set 4~8. If the object moves very fast, a large parameter should be used to contain more positive samples.

2.“trparams.srchwinsz” is the search radius for the search window at the new frame; This parameter can be set 15~35. If the object moves fast, a larger parameter should be used to contain the object.

3.“lRate” is the learning rate parameter. This parameter can be set 0.7~0.95; If the object changes fast, a small “lRate” should be used to    weight more on the new frames.

4.“ftrparams.maxNumRect” is the maximum number of nonzero entries at each row of the random matrix. The parameter can be set 4 or 6. If the appearance of the object varies much, 6 should be used to contain more discriminative features.

> That's how the operating system works. Problems encountered during operation in a problem set folder.