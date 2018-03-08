Navya Battu

Class Id : 8

ICP Id : 14

Objective : The following assignment focus on to make one familiar with python machine learning.  

Features : 
1.	Linear discriminant analysis
2.	Classification problems
3.	Support vector machine and its kernel models
4.	Scikit learning and sklearn datasets
5.	Natural language processing and data processing techniques

Configurations : 
Python 3.6,Anaconda(Spyder) 

Implementation :

Question1:

Input : 
![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q1.png)
![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q11.png)

Output : 


![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q1o.png)


Question2:

Input :

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q2new.png)

Output : 

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q2onew.png)

1.	For model using the linear kernel, accuracy is 0.966666666667
        For model using the RBF kernel, accuracy is   0.966666666667
        For this dataset and the split for training and test set, both the kernel have similar accuracy. 
2.	We can improve the accuracy of RBF kernel by changing the 'C' and 'gamma' parameters. For example, when I change the 'C' value to 15, I get an accuracy of 1.
3.	A lower C value makes the decision surface smooth, while a high C aims at classifying all training examples correctly by giving the model freedom to select more samples as support vectors.
4.	Also, I think RBF kernel is a better fit for this model as Class 2 and Class 3 of iris dataset are not linearly separable, and using a linear kernel is not ideal for this dataset.



Question 3 :

Input :

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q3.png)

Output : 

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q3o1.png)

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q3o2.png)

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q3o3.png)

Question 4 : 
Input : 

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q4.png)

Output : 

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q4o.png)

Implementation

Question 1 code snippet :

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q1.png)

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q11.png)

1.	Imported numpy , CSV, Linear discriminant analysis
2.	Writing the date into x-axis and y-axis
3.	Performing LDA
4.	Prediction for positive outcome and negative outcome is done


Question 2 code snippet :

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q2new.png)

1.	Sklearn iris dataset is imported 
2.	Data is divided for X,y
3.	Data is split into training and test sets with test_size 0.25 and random_state 123
4.	Applying linear kernel on training set 
5.	Predicting the test set results and assigned it to y_pred_linear
6.	Finding out the Accuracy of linear model using accuracy_score
7.	Applying RBF kernel on training set
8.	Predicting the test set results and assigned it to y_pred_rbf
9.	Finding out the Accuracy of linear model using accuracy_score

Question 3 code snippet : 

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q3.png)

1. Reading the data from text file 
2. Tokenization is done on input file by importing word_tokenize from nltk.tokenize
3. Tokenized words are used for lemmatization, bigrams
4. Lemmatization is done on tokenized words by importing WordNetLemmatizer from nltk.stem
5. Bigrams are produced by importing ngrams from nltk.util
6. For providing bigrams we need give 2 ngrams
7. Top 5 bigrams were find with the help of Frequency distribution(FreqDist)
8.Next found all sentences with the most repeated bigrams and concatenated all the sentences into summary by extracting each

Question 4 code snippet : 

![](https://github.com/BNRao/Python-Lab/blob/master/Lab3/Documentation/q4.png)

1.	Importing iris data from sklearn
2.	Splitting the data into training and test set
3.	Import metrics from sklearn
4.	Took an array of 5 numbers between 1 to 50
5.	Using KNN classifier found all the accuracy to see how it varies for each amount of k
6.      Accuracy changes only slightly for all the values between 1 to 50 of k
7.      Here accuracy did not depend much on amount of k

Limitations :

1.	Some packages are not available
2.	Accuracy checking in support vector machine was not accurate , need to take different parameter for finding the difference and for finding out which c value accuracy changes is a task
3.	Tokenized words are needed for lemmatization and bigrams


References :

http://www.tutorialspoint.com/python/index.htm
https://marcobonzanini.com/2015/01/26/stemming-lemmatisation-and-pos-tagging-with-python-and-nltk/
https://towardsdatascience.com/natural-language-processing-with-python-b3aad16f578f



