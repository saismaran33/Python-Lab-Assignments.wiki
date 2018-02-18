**Author:** Sai Smaran Chinthala

**Objective:** To become familiar with the basic concepts of Python language, object oriented programming concepts and use of “Numpy” library

**References:** https://www.coursera.org/learn/python-data-analysis, https://www.youtube.com/watch?v=RSl87lqOXDE, https://cognitiveclass.ai/badges/python-data-science and Stackoverflow

**Configuration:** 1) Python 3.6., 2) Pycharm2017.3.3

Each program has different features and there are no limitations

1. Consider a shop UMKC with dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by user.

**Source Code:**

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/1.PNG)


I have created a dictionary with name “UMKC” and added some books to it with their respective prices. Then by using a for loop I have printed all the books that are present in the above dictionary. Then the user gives the range of the price that he can afford to buy the books. Here I have used ordered pair notation with (k,v), where k is the key and v is the value. The value “v” is compared with the given values and the result keys or books are printed to the console.


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/2.PNG)


2. With any given number n, in any mobile, there is contact list. Create a list of contacts and then prompt the user to do the following:
 a) Display contact by name
 b) Display contact by number
 c) Edit contact by name 
 d) Exit 
Based on the above scenario, write a single program to perform the above the operations. Each time an operation is performed on the list, the contact list should be displayed.

**Source Code:**

![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/3.PNG)


Here I have created a list with names, phone numbers and mail ids for 3 different persons. Then input will be taken from the user and by using the for loop we will check each element by using “in” operator. If the “if statement” returns true, then the complete details of the person will be printed. In the same way we will take the input from the user and check each element by using the for loop and if statement, modify and display the entire details of the person.


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/4.PNG)


3. Write a python program to create any one of the following management systems. You can also pick one of your own.
 a. Library Management System (should have classes for Person, Student, Librarian, Book etc.)
 b. Airline Booking Reservation System (classes for Flight,Person,Employee,Passenger etc.)
 c. Hotel Reservation System (classes for Room,Occupants,Employee etc.)
 d. Student Enrollment System (classes for Student,System,Grades etc.)
 e. Expense Tracker System (classes for Expense, Transaction Category etc.)


**Source Code:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/5.PNG)


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/6.PNG)


The above program contains 5 classes: Hotel, Employee, Room, Guest and Manager. Each has their separate “init method” which is also known as constructor. A constructor is basically used to initialize the attributes of the class. It gets automatically called when the object is created to the class. Employee class is the derived class from the base class Hotel. Employee class has all the properties of the parent class(Hotel). We can access all the public members and public methods of the parent class from the derived class. Hotel class contains a private variable “value” which cannot be accessed from the Employee class. We will get an error if we try to access the private members of the class. Employee class has a private variable called “esalary” which can be accessed only inside the class. Here I have “super” method to call the parent class and instantiate the given variables. This super call reduces the time and space of the program. Room class a constructor and display function to print all the details of the room. Guest class is the derived class from both Hotel class and Room class. This is called Multiple Inheritance. Here the guest class has the properties of both the hotel class and room class. We can the functions and access the variables of hotel class and room class by using the object of the guest class. Manager class is the derived class from the hotel class and it has the super call to the parent class and a display function to print the given variables.


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/7.PNG)


4. Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list.


**Source Code:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/8.PNG)


Numpy is the famous python library. I have imported the numpy library. Then I have used the built-in function to print the 15 random numbers from 1-20 range. Then I have printed the list to the console and I have used other pre-defined function in the numpy library to print the most frequent number in the list. This program generates different set of numbers for each time we run. So, we may expect different outputs every time.


**Output:**


![](https://github.com/saismaran33/Python-Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/9.PNG)




