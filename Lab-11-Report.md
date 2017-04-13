## Show and Tell
•a deep neural  network that learns how to describe the content of images

•an example of anencoder-decoderneural network

•first "encoding" an image into a fixed-length vector representation

•"decoding" the representation into a natural language description

•We will use inception v3 for image encoding

•The decoder is a long short-term memory (LSTM) network.

•LSTM network is trained as a language model conditioned on the image encoding

•Words  in the captions are represented with an embedding  model. Each word in the vocabulary is associated with a fixed-length vector representation  that is learned during training.

**First Phase of Training**
•parameters of theInception v3model are kept fixed

•it is simply a static image encoder function

•A single trainable layer is added on top of theInception v3model to transform the image embedding into the word embedding vector space

•The model is trained with respect to the parameters of the word embeddings, the parameters of the layer on top ofInception v3and the parameters of the LSTM


The program is executed using the models generated from the first phase training on the images.

Here are the screenshots:
![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/252600.jpg)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/258391.3.jpg)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/img_000089.jpg)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/img_5_00022038.jpg)


Instead on creating 3 captions as per the source code, this lab is done on generating 4 captions for a single image:
![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/lab11a1.png)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/lab11a2.png)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/lab11a3.png)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/lab11a4.png)


![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/lab11a5.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/lab11a6.png)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/lab11a7.png)

The accuracy turned out to be good enough, but not high enough because of the models are from only the first phase training. The above images generated fairly accurate captions.


## Heroku Web Conversation-Tensor Flow
The second part of the program is Web Conversation using tensor flow, node js, api.ai and google conversation.

Here are the screenshots for the program:
![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/heroku%20deploy1.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/heroku2.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/heroku3.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/heroku4.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/heroku5.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/heroku6.JPG)

![](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/documentation%20lab%2011/Screens%20lab11/heroku7.JPG)

Source:[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Source/Lab11](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/tree/master/Source/Lab11)

Documentation:
[https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20big%20data%20analytics%20and%20apps%20LAB11.pdf](https://github.com/KVRaghava93/Big-Data-Analytics-Spring-17/blob/master/Documentation/CS5542%20big%20data%20analytics%20and%20apps%20LAB11.pdf)