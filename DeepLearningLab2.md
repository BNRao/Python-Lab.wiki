Navya Battu
Class Id : 8 
ICP Id : 14

Objective : Implement the Text classification with CNN model with new data set 
Features :
1.	Convolution neural network
2.	Embedded layer
3.	Max pooling
4.	Softmax layer
5.	Tensor board

Configurations :
Spyder(ANACONDA)

Implementation & Deployment :

Question1:

Input :

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/1.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/3.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/4.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.1.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.2.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.3.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.4.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.5.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.6.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2.7.jpeg)


Output : 

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/2output.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/6accuracy.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/1loss_1.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/3embedded.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/7convomaxpool3.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/4convomaxpool4.jpeg)

![](https://github.com/BNRao/Python-Lab/blob/master/DLLab2/Documentation/5convomaxpool5.jpeg)

Implementation CodeExplanation:
Data helpers :
1.	Data loaded
2.	Modelled the data
3.	Trained the data
4.	Shuffled the data randomly
5.	Data splitting data for train and test
6.	Defined training procedure
7.	Kept track of gradient values and sparsity
8.	Summaries for loss and accuracy
9.	Train summaries
10.	Dev summaries
11.	Training loop for each batch

CNN text : 

12.	A CNN for text classification used an Embedded layer, followed by a convolutional, max-pooling and softmax layer

13.	Placeholders for input, output and dropout

14.	Kept track of 12 regularization loss

15.	Created a convolution and maxpool layer for each filter size

16.	Next combined all pooled features

17.	Found the scores and predictions

18.	Calculated mean cross-entropy loss

19.	Calculated Accuracy

Accuracy differs changing the Embedded size and Filter size .
 
References : 

http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/

https://towardsdatascience.com/understanding-how-convolutional-neural-network-cnn-perform-text-classification-with-word-d2ee64b9dd0b?gi=6f2045e19315

https://richliao.github.io/supervised/classification/2016/11/26/textclassifier-convolutional/
