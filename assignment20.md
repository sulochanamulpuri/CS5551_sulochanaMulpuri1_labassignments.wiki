**# LAB ASSIGNMENT 2**

### Author
Name## -Sulochana Rani Mulpuri
Class id-31
Umkc mail-srmvb4@mail.umkc.edu

Deadline- 2/16/2018
***

**LabAssignment Tasks**
objective:To perform all the basic python operations.

Features:

    1. Proper indentation

    2. Easy understanding

    3. Loops

    4. Usage of inbuilt keywords

**Task 1**

_Objective_:1.Consider a shop UMKC with dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by user.  

_Input and Output:_

given input as lower range to 10 and upper range to 30 
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/first.PNG)

output will be the books in the range of 10 and 30 ,i.e here it is python and c
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/second.PNG)


_Code snippet:_

Here, we are using dictionary d where the book name is 'key' and price is the value.And from the user the range of input is taken .For loop is used and find out the keys i.e books which are in the range specified by the user.The result key will be added to the list using append function and list is printed.
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/third.PNG)


References:
stackoverflow

**Task 2**

_Objective_:Need to implement a python program which will ask user to enter a sentence and finds out the longest,middle,reverse of a sentence.

_Features_:Pythonfunction that accepts a sentence of words from user and display the following:
a)Middle word
b)Longest word in the sentence
c)Reverse all the words in sentence 

_Configuration_:  Pycharm , python 3.6.4

_Input and Output:_

given input as hello i am sulochana,it will print 
The longest word is sulochana
The reverse of a sentence is olleh i ma anahcolus
The middle of a sentence is i am

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/2nd1.PNG)

given input as hello i am sulochana rani
The longest word is sulochana
The reverse of a sentence is olleh i ma anahcolus inar 
The middle of a sentence is am

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/2nd2.PNG)


_Code snippet:_

I have taken input from the user using input function ,and for the longest word i have created an variable longest and i have divided the sentence into words and found the length of every word and compared with each other and found the longest word ,for the reverse just reversed the list[::-1].For the middle word if the sentence have even number of word the the middle word will be 2 words in the middle ,if it  is odd the middle word will be displayed.

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/2nd3.PNG)


References:
stackoverflow

**Task 3**

_Objective_:Write a python program to create any one of the following management systems. You can also pick one of your own. 
* I choose Student enrollment system.
* Prerequisites: Your code should have atleast five classes. 
* Your code should have _init_ constructor in all the classes 
* Your code should show inheritance atleast once Your code should have one super call Use of self is required
*  Use at least one private data member in your code. 
* Use multiple Inheritance atleast once 
* Create instances of all classes and show the relationship between them. 
* Your submission code should point out where all these things are present.


_Input and Output:_

I have created classes and followed all prerequisites and instatiated them ,first user will be prompted to enter institution which is a method of system class , and then institution name will be printed and then Enter the Name:sulochana
Age?21 and again Enter the Name:sulochana
Age?21 along with Enter the Roll Number:16251248 as Student class inherits the properties of person class. and as i given average as 75 grade is c will be printed .

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/nineth.PNG)



_Code snippet:_

I have created 5  classes namely system,person, student which is a inherited class from person ,gradstudent again inherited from student which shows multilevel inheritence,grades which is a multiple inheritance from system and student.I have used all the prereqs and i highlighted them and described them in the below screenshots.

![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/tenth.PNG)


References:
geekforcodes

**Task 4**

_Objective_:Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list..


_Input and Output:_
randomly it will generate vector of size 15 here 
Original array: [ 8  8 23  8 16 14 19 20  6 12  9 11  0 20 14]
Most Frequent item in the list:
8
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/seventh.PNG)


_Code snippet:_

I have imported numpy package and using random.randint i generated random integers in the range 0-25.Used for bincount function to get value which is used to Count number of occurrences of each value in array of non-negative int  in the vector and used argmax to get the value having highest bincount which means occured more times and printed it. 
![1st](https://github.com/sulochanamulpuri/python-deep-learning-labassignments/blob/master/lab1/documentation/eigth.PNG)


References:
w3schools


**# Deployment:** 
Code has executed in IDE pycharm environment using Python 3 language by creating folder which has all the pycharm files with .py extension

**# limitation**:version compatibility.

source code link:

https://github.com/sulochanamulpuri/python-deep-learning-labassignments/tree/master/lab1/source/lab1sulochana



**Thankyou**










































