### Introduction
Implementing the Text Classification with CNN model with new data-set and displaying the graphs in the tensor board.

### Objectives
To perform the text classification with Convolutional Neural Networks model and display the results in tensor board.

### Approaches/Methods
In the beginning, I choose the consumer complaints as the input file. Here we will develop a model of multi-layers where the layers perform the convolution of embedded words then the convolution layer is converted into a long feature vector. Then the feature vector is used from the max pooling by solving the matrix multiplication and choose the class with more score.

### Workflow
1-> Select the data-set
2-> Import the data-set
3-> Convert the characters to strings
4-> Collect the most frequent words and build the vocabulary and store every word as key value pair 
5-> Build the model and loss function which is optimized by using the Gradient Descent Optimizer
6-> Train the model and plot the graph on tensor board

### Dataset
Consumer complaints Dataset

### Parameters
•	Vocabulary size
•	Number of classes
•	Embedding size
•	Filter sizes
•	Number of filters
•	R2 lambda value and classify the model into eleven classes

### Evaluation

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/one.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/two.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/three.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/four.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/five.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/six.PNG)


### Predicting the CNN


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/P1.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/P2.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/P3.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/P4.PNG)



### DataHelpers


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/D1.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/D2.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/D3.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/t1.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/t2.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/t3.PNG)


### Graph in Tensor Board


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/ts3.jpeg)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/tensorboard.jpeg)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/ts2.jpeg)


### Output


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/DL/DL-2/Documentation/output.jpeg)


### Conclusion

We conclude that metrices are not smooth because we have used small batch sizes for training