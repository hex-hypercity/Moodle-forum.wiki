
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

## Case diagram
![Case diagram(1)](https://user-images.githubusercontent.com/30465580/57184109-b1f16000-6eb6-11e9-82b1-df5c84fe609c.png)

![Case diagram2](https://user-images.githubusercontent.com/30465580/58669443-8db16380-833c-11e9-98e8-1cce39d7bcc0.png)


## Deployment Diagram
![image](https://user-images.githubusercontent.com/47977371/57226756-fb08f780-700f-11e9-8f5f-4dcd59e91664.png)


## Component Diagram
![image](https://user-images.githubusercontent.com/47977371/57038556-7bb7a480-6c5a-11e9-87a8-6d579c378307.png)

## Activity Diagrams

Login Activity Diagram

![image](https://user-images.githubusercontent.com/47977371/57225475-bf206300-700c-11e9-90f2-9fc0f68af16f.png)


Activity Diagram to see how a user logs into the system and if authenticated redirected to their respective homepage

![image](https://user-images.githubusercontent.com/47977371/57181177-b2770000-6e90-11e9-99a4-ab6ce38682ec.png)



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

## 6 Quality
### 6.1 Correctness
The lecture and students will login into the system.They then access the forum where they can post,comment and like a post.

### 6.2 Reliability and Efficiency
Since moodle forum is a web-application,the reliability of the system is reliant on the performance and response time of the server and internet connection.

### 6.3 Usability and Portability

We want to implement the user interface to be as simple and user friendly as we can make it,to promote ease-of-use over ease-of-learning. We will make use of HCI principles and keep consistency throughout the web-application's interfaces.
This will allow users to become comfortable and familiar within using the system. Since moodle forum is an online web-application it can be used on all supporting wed browsers(PC and mobile devices) and this will allow the user to access moodle forum wherever they may be,granted they have good internet connection

### 6.4 Maintainability,Flexibility and Re-usability

Throughout implementation, we will develop the back-end and front-end software in a logical and consistent way so that we may easily make software changes if needed and if a problem occurs, we may locate and fix the issue easily. This also allows us to adequately reuse some parts of the software.

### 6.5 Testability

To ensure that our system is implemented correctly we have utilised test driven development and continuous integration throughout the Software Development Life Cycle(SDLC). As well we have made sure to also make use of interface, validation and database testing.

Test Driven Development and Continuous Integration has been utilised complimentary to one another by the fact that we only provided resources or developed a component if we knew how it was to be tested. All of our documentation and code, with tests, have consistently been pushed and stored on our GIT repository. This means that every new component that was being made and added to GIT would be tested as whole and see of the system worked as a whole with each unit working with one another.

Interface testing will be used to check that all UI components (such as buttons) work and trigger their respective processes such as passing data from the forms to the database, changing pages, etc.

Validation testing will be used to check and ensure that all data entered and passed from the interface forms to the database is of correct data type and format.

Database testing will be used to check and ensure that data is captured and stored correctly within their respective data stores and attributes.





