
***
### 1.1 Objective
Our objective is to create a moodle forum where users are able to downvote and upvote on a discussion.The admin should be able to rank discussions according to the votes.

### 1.2 Product Overview
Our product is an extension to a plugin that allows users to post a discussion and also to vote on that discussion

### 1.3 Product Function
Our product main functions is that it'll make it easier for students to find the most useful discussions as they will be above on the discussion list because they will have the most votes.On this platform it also gives a lecture a sense of class understanding on the module.

### 1.4 User Classes and Characteristic
Our user class will be Lectures, Students and School Administrators.A Lectures will be the main user because he/she will be the one handling the forum will be structured.

### 1.5 Operating Environment
The operating environment will be majority of browsers as we will integrate support for most big browsers, the coding environment will be dependent on the section that is being developed. This means that certain sections can or may be developed in an environment of Visual Studio, NetBeans and Eclipse and the languages could possibly be JQuery, Javascript, MySQL, PHP, Bootstrap, and Python. Travis and Coveralls will be integrated into our GitHub to allow for ease of testing and constant integration.


### 1.6 Assumptions and Dependencies
Our assumption and dependencies include the fact that we will be receiving the databases of students.We assume that we are working with dedicate users that will use the forum effectively and only post things relevant to the course.

## 2 Intended User and User Goals
Our intended users are Lectures and Students.Members should be able to access the forum to post and vote.

### 2.1 User Level Goals
As a student should have the ability to post,comment and vote.A lecture needs to be able to manage the forum.

### 2.2 Environment
Either at home,varsity or anywhere with internet access

# 3 Architecture
## Component Diagram
![image](https://user-images.githubusercontent.com/47977371/57038556-7bb7a480-6c5a-11e9-87a8-6d579c378307.png)


## Case diagram
![Case diagram(1)](https://user-images.githubusercontent.com/30465580/55580580-251e7f80-571b-11e9-986e-375921a6c753.jpg)

## Development Diagram
![image](https://user-images.githubusercontent.com/47977371/55688670-49789700-597b-11e9-8feb-c9d167442cc7.png)




###   4.1 Correctness
Users login using their credentials and are able to post questions ,upvote and downvote on discussions.They can upvote or downvote a certain discussion once and can cancel their previous vote.The lecture will decide to rank the discussions according to the upvotes or both the upvotes and downvotes. 

### 4.2 Reliability and Efficiency
With a good internet connection the system will update automatically as it depends on the internet connection

### 4.3 Usability
It works on all devices as it supports all browsers all it requires is a an internet connection

### 4.4 Maintainability
If there problems with the software or changes are needed, it will be easy to locate and fix, this allows some parts of the code to be reused.

## External interface requirements

### 5.1 User interface
Its easy for everyone and all students will be to understand and use it effectively.We plan to make it stylish and interesting for all who will be using it.

### 5.2 Software interface
The languages that will be used in our program will be PHP and Javascript for style and the required functionality.To access and manipulate the database we will be using Mysql

## 6. Security Requirements
System requires valid user login details and they will be unique for every user to prevent cross contamination of private user info such as personal details and password.
     
