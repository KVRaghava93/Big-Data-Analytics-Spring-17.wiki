## Image Classification
The spark program for image classification is run on several data sets including data set provided from the source code. The program is run on three different data sets: data, data2, DataLab4. The data set data contains images of 10 categories, namely bibimap, jiaozi, omelet, oden, rice, sausage, spaghetti, sushi, tempura and toast. These are partitioned into two test sets test and test2 and train set train. The program uses RANDOM FORESTS for classification of the features extracted from the SIFT and SURF. K-means clustering is used, the data is divided into trees (10). The below are the screen shots of the output generated on this **data** data set:
![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data/1.JPG)










![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data/2.JPG)





![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data/3.JPG)



![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data/4.JPG)


From the confusion matrix obtained, the accuracy is 0.24 i.e 24 % accuracy on the test data sets. The data2 data set contains 9 categories of images like airplanes, bonsai, Buddha, airplanes etc.The outputs form data sets data2:

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data2/Capture.JPG)




![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data2/2.JPG)




![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data2/3.JPG)



![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data2/4.JPG)



![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data2/5.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data2/8.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20data2/9.JPG)

The data set could not provide full output, but models were generated. The output for DataLab4 is also obtained with DataLab4 containing 6 categories of images namely airplane, apple, cats, eggs, noodles, wolves. Here are the screen shots from the output for DataLab4:

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20DataLab4/1.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20DataLab4/2.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20DataLab4/3.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20DataLab4/4.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20DataLab4/5.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20DataLab4/6.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20for%20DataLab4/7.JPG)



## Client Application using Spark API

The client application program is run on data set data, the data set contains images from 4 categories omelet, rice, spaghetti, sushi. These are divided into train and test data sets. The input for this client app are the models generated from the previous program. The models, features and all the other models are taken as input for generating output.  The output generated may not be right for every image since the accuracy for the data set is only 24%. Here are the screen shots for the output of the program:

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/1.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/2.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/3.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/4.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/5.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/6.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/7.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/8.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/13.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/image%20classification%20Client%20API%20for%20data/14.JPG)



## Google Conversation API
The google conversation api is executed using the summary from the summary generated from the annotations from the video form tutorial lab 3. Here are the screen shots from the Google API conversation:

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/4.JPG)



![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/6.JPG)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/7.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/8.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/9.JPG)

Created an app in heroku, but there were issues so the Google Api conversation is done without Webhook:

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/1.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/2.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%205%20screens/Google%20Conversation%20API/3.JPG)





## Here is the Link for all the screen shots from the Lab 5:
[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Documentation/Lab%205%20screens](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Documentation/Lab%205%20screens)

## Here is the Link for the Complete Documentation/Report for Lab 5:
[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20Big%20Data%20Apps%20and%20Analytics-Lab%20Report%205.pdf](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20Big%20Data%20Apps%20and%20Analytics-Lab%20Report%205.pdf)

## Here is the Link for the Source Code for Lab 5:
[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Source/Lab%205%20Source](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Source/Lab%205%20Source)


