### Lab 3 Report:
**Part 1**:Linear Regression Model on the Chimpanzee data set is built. There are several parameters that are used in the data for building a linear model. The data set contains five parameters, the outcome parameter is the amount sleep in hours for a chimpanzee based on the temperature, number of active hours, number of fighting hours, number of pounds of food consumed per day. The data is in a brief form, with minimum number of observations, less than 30. The class is the predefined class LinerRegressionwithSGD( ). 
####chimapnzeedata.txt
*  3,20 4 2 1.4 
*  5,20 6 4.5 0.24
*  7.4,40 6.1 5.3 0.12
*  7,40 7.23 2.35 0.98
*  8.3,45 5.2 1.23 0.87
*  7,55 5.1 4.22 0.23
*  4,65 2.3 7.12 1.2
*  2.8,-10 5 5.98 0.67
*  3,-13 4 6.12 1.32
*  8,65 6.45 3.98 0.32
*  8.5,70 6 6.123 0.67
*  6,68 3.78 6.2 0.765
*  7,70 4.43 3.234 1.98
*  4.1,70 4 7.3 1.43
*  3,32 6 5.4 1.54
*  9,12 8.21 5.64 0.89
*  10,34 9 3.4 3.4
*  6.5,12 7.34 2.45 0.89
*  4.6,-10 5.09 5.67 1.56
*. 6.6,23 4.37 4.98 0.976
*  4.3,45 3.28 8.98 2.4
*  11.2,50 7.1 2.4 1.56

The left most column is the prediction output i.e, the number of sleep hours of a chimpanzee. The next are temperature, food intake in pounds, number of active hours, number of hours fighting (from left to right in order). The linear model takes 65% of the data as training data and the remaining 35% of the data as test data. There are 110 iterations and the step size is taken as 0.00000002. The model is in the form Y=β0+β1X1+β2X2+β3X3+β4X4. With 47.11% train MSE and 39.4% test MSE. The ChimpLinearRegModel contains the data and metadata of the output.

**Part 2**: Running the K-means clustering algorithm on the data set. The k-means clustering is done with number of clusters as 3 and number of iterations as 15. The data is chimpanzeedata2.txt. The data is divided into 3 clusters 0,1 and 2, the WSSE is 2389.227. 
####chimpanzeedata2.txt
* 3 20 4 2 1.4
* 5 20 6 4.5 0.24
* 7.4 40 6.1 5.3 0.12
* 7 40 7.23 2.35 0.98
* 8.3 45 5.2 1.23 0.87
* 7 55 5.1 4.22 0.23
* 4 65 2.3 7.12 1.2
* 2.8 -10 5 5.98 0.67
* 3 -13 4 6.12 1.32
* 8 65 6.45 3.98 0.32
* 8.5 70 6 6.123 0.67
* 6 68 3.78 6.2 0.765
* 7 70 4.43 3.234 1.98
* 4.1 70 4 7.3 1.43
* 3 32 6 5.4 1.54
* 9 12 8.21 5.64 0.89
* 10 34 9 3.4 3.4
* 6.5 12 7.34 2.45 0.89
* 4.6 -10 5.09 5.67 1.56
* 6.6 23 4.37 4.98 0.976
* 4.3 45 3.28 8.98 2.4
* 11.2 50 7.1 2.4 1.56

####Video Annotation:
A sample video sample4.mkv is taken as input and key frame detection and video annotation codes are run on the input video. There are 270 frames, 35 main frames generated from a video of 10 seconds length. The video output files are taken into folders frames and main frames.


**Summary:**
The video contains a total number of 270 frames out of which 35 frames are the main/key frames. The video annotation is based on these key/main frames. The video is a mixture of several outdoor sceneries and the total length of the video is 10 seconds. The video starts with main frame image 0 as seen above contains mountain, sky, nature, hike etc as described above. The video is about exploring the nature. The example summary for image 0 – The image contains video of hike travelling on mountain top with a mountain on the background and the video is horizontally filmed, it is scenic and made as a travel video with a panoramic view. Similarly, all the key frames can be summarized with the annotations extracted from each frame.  

###The links for the source and documentation of Lab 3 are given below:
**Source:** [https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Source/Lab3.rar](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Source/Lab3.rar)


**Documentation:** [https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20Big%20Data%20Apps%20and%20Analytics-Lab3%20Report.pdf](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20Big%20Data%20Apps%20and%20Analytics-Lab3%20Report.pdf)
