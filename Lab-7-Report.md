###Tensor Flow


Linear Regression using Tensor flow:
[1]In statistics, linear regression is an approach for modeling the relationship between a scalar dependent variable y and one or more explanatory variables (or independent variables) denoted X. The case of one explanatory variable is called simple linear regression.

Implementing Linear Regression through Tensor Flow:
Housing data set from the UCI machine Learning Repository is used. For this lab assignment only 50 rows from the data set are used for training and another 50 rows are used for the test data and those 100 rows are taken from the first two columns of the data set. The first column's first 50 rows are taken for train_X. The next 50 columns(51-100) are taken for Text_X. The second column's first 50 rows are taken for Train_Y. The next 50 columns(51-100) are taken for test_Y. May be the graph,results and the plot may not be appealing since most of the values from X are near to 0 and most of Y are either 0 or some extreme values.Since these values are contrasting, the plot happens to look a bit unusual. Here are the screen shots:

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen11.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen4.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen5.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen5.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen6.png)

Here are the results obtained from running the logistic regression program on the data set:

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen1.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen2.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/screen3.png)


The training cost came out as 102.684
The test cost came out as 403.791
The Absolute mean square loss difference: 301.107


The plots for the logistic model are:

Train:![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/plot1LR.png)

Test:![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/Lab%207%20Screenshots/plot2LR.png)


The Link for the Lab 7 Full Report:
[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20BigData%20Analytics-Lab%207%20Report.pdf](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20BigData%20Analytics-Lab%207%20Report.pdf)

The Link for the Source Code:
[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Source/Lab%207%20TensorFlow%20SourceCode.zip](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Source/Lab%207%20TensorFlow%20SourceCode.zip)

The file name is **tensorflowtest1.py**

The Link for the Screenshots:
[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Documentation/Lab%207%20Screenshots](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Documentation/Lab%207%20Screenshots)