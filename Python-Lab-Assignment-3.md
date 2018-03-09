
**Q1. Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis*. Some examples are:
a.In the report provide convincible explanations about the difference of logistic regression and Linear Discriminant Analysis.
b.You can also pick data set of your own.**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q1.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q1-1.PNG)


**Output**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q1-output.PNG)


**Deployment and Implementation:** All the required libraries are imported in the beginning of the program. Here I have applied linear discriminant analysis to predict either the loan is issued to the person or not. It depends on the remaining variables in the dataset. Different variables of values are provided, and output is checked. Here we have more than two classes so logistic regression cannot be applied.



**Q2. Implement Support Vector Machine classification,
1)Choose one of the dataset using the datasets features in the scikit-learn
2)Load the dataset
3)According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)
4)Apply SVC with Linear kernel
5)Apply SVC with RBF kernel
6)Report the accuracy of the model on both models separately and report their differences if there is
7)Report your view how can you increase the accuracy and which kernel is the best for your dataset and why**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q2.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q2-1.PNG)


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q2-output.PNG)



**Deployment and Implementation:** Here I have imported all the required libraries for support vector machines. The dataset is loaded and split into two parts. The size of the test data is 20% and remaining is taken as training data. Then SVM model is applied with linear kernel and model is fit with training data. Then we will predict the future and accuracy is tested by using the remaining test data. In the similar way the model is applied with RBF kernel and accuracy is tested. The accuracy will be improved if the data is increased in the dataset and the linear kernel has highest accuracy.



**Q3. Write a program  Take an Inputfile. Use the simple approach below to summarize a text file:
-Read the file
-Using Lemmatization, apply lemmatization on the words
-Apply the bigram on the text-Calculate the word frequency (bi-gram frequency) of the words(bi-grams)
-Choose top five bi-grams that has been repeated most
-Go through the original text that you had in the file
-Find all the sentences with those most repeated bi-grams
-Extract those sentences and concatenate**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q3.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q3-1.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q3-2.PNG)



**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q3-output.PNG)



**Deployment and Implementation:** All the required libraries are imported in the beginning of the program. Then open the file with read mode and print all the lines. Then all the text in the above file is divided into tokens. Then lemmatization can be done by using the parts of speech. Lemmatization removes the inflectional words and normalizes the words to the nearest form. Then bi-grams are produced by taking the n value as two and most frequent word is found in bi-grams and sentences with top five bi-grams are found by using all the predefined functions.



**Q4. Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.
For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q4.PNG)


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/q4-output.PNG)



**Deployment and Implementation:** K-nearest neighbors algorithm is a non-parametric method which is more used for regression and classification. It is much like the travelling sales person problem. The accuracy depends on the k value. A small value for K provides the most flexible fit. Larger values of K will have smoother decision boundaries. So to get the most flexible fit we should take lower values of k. Here in the above program, the accuracy is 0.9 when K=1 and accuracy is 0.866 when k=50. So the accuracy is high when the k values are low.
