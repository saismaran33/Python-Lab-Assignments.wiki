**Author:** Sai Smaran Chinthala

**Objective:** To become familiar with the basic concepts of Python language

**References:** https://www.coursera.org/learn/python-data-analysis, https://cognitiveclass.ai/badges/python-data-science and Stackoverflow

**Configuration:** 1) Python 3.6., 2) Pycharm2017.3.3

Each program has different feature and there are no limitations

1)For any web application login, the user password need to be validated against database rules. For My UMKC web application following are the criteria for valid password:

a)The password length should be in range 6-16 characters

b)Should have at least one number

c)Should have at least  one special character in [$@!*]

d)Should have at least  one lowercase and at least  one uppercase character

Use loops to write a python program for the above scenario.

**Source Code:**

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p1-1.PNG)

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p1-2.PNG)

Here I have used loops and conditional statements to check the given conditions. If all the conditions satisfy then the given password is accepted by the website else, it will not be accepted. We will take the input from the user and store it in a variable “p” and length of that is stored in “n”. Then we will check all the given conditions for the given password. I have used some predefined functions to check some conditions like islower(), isupper() etc.

**Output:**

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p1-o1.PNG)

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p1-o2.PNG)


2)Write a Python function that accepts a sentence of words from user and display the following:

a)Middle word

b)Longest word in the sentence

c)Reverse all the words in sentence 


**Source Code:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p2.PNG)

The input is taken from the user and stored in variable “s”. I have defined 3 functions here to find largest word, middle word and reverse the given sentence. Each function is called by using the “s” as argument. In reverse function we will split the sentence by using the space and we will reverse each word by list modification techniques and join them again to form a new list and return. In largest word function we will split and sort the words and return the first element.


**Output:**

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p2_o1.png)


3) Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.


**Source Code:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/P3.PNG)


Here the user inputs some random numbers into the list “a”. Then we will find the length of the list “n”. Then the func function is called by using the list “a” and length “n” as arguments. The function uses a random variable “found” to print if there are no triplets. I have used three for loops to check the triplets which gives the sum zero


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p3_o1.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p3_o2.PNG)


4) Consider the following scenario. You have a list of students who are attending class “Python” and another list of students who are attending class “Web Application”.Find the list of students who are attending both the classes. Also find the list of students who are not common in both the classes. Print it.


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p4.PNG)


Here the two lists are already given, and we will perform some set operations like intersection. First, I have used loops to find the students who are enrolled in both Python and Web Development classes. Next, I have used loops to print the names of students who are not common in both the classes


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-1/Documentation/p4_o.PNG)










