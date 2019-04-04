
***
### 1.1 Objective
Our objective is to create a moodle forum where users are able to downvote and upvote on a discussion.They should be able to rank according to the votes.

### 1.2 Product Overview
Our product is an extention to a plugin that allows users to post a discussion and also to vote on that discussion

### 1.3 Product Function
Our product main functions is that it'll make easier for students to find the most useful discussion by checking it's number of votes.On this platform it also gives a lecture a sense of class understanding on the module.

### 1.4 User Classes and Characteristic
Our user class will be Lectures, Students and School Administrators.A Lectures will be the main user because he/she will be the one handling the forum will be structured.

### 1.5 Operating Environment
The operating environment will be majority of browsers as we will integrate support for most big browsers, the coding environment will be dependent on the section that is being developed. This means that certain sections can or may be developed in an environment of Visual Studio, NetBeans and Eclipse and the languages could possibly be JQuery, Javascript, MySQL, PHP, Bootstrap, and Python. Travis are Coveralls will be integrated into our GitHub to allow for ease of testing and constant integration.


### 1.6 Assumptions and Dependencies
Our assumption and dependencies include the fact that we will be receiving the databases of students.We assume that we are working with dedicate users that will use the forum effectively and only post things relevant to the course.

## 2 Intended User and User Goals
Our intended users are Lectures and Students.Members should be able to acces the forum to post and vote.

### 2.1 User Level Goals
As a student should have the ability to post,comment and vote.A lecture needs to be able to manage the forum.

### 2.2 Environment
Either at home,varcity or anywhere with internet access

### 3 Architecture

![](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#R7Vpbk5owFP41PnZGCCA%2BVt3dPrSdTu20zxEiZDYQGsOq%2FfVNIOHultnxwlp8Mflycjvfd04COgHL6PDEYBJ%2BoT4iE3PqHyZgNTFNYzqdiS%2BJHHPEnrs5EDDsK6MSWOM%2FSPdUaIp9tKsZckoJx0kd9GgcI4%2FXMMgY3dfNtpTUZ01ggFrA2oOkjf7CPg8VKjZWNnxCOAjV1K6tGjbQew4YTWM138QE2%2ByTN0dQj6XsdyH06b4CgYcJWDJKeV6KDktEpG%2B12%2FJ%2Bjydai3UzFPM%2BHcDcsKfItdytYbvW1PugRniBJFW%2BWBDqPavV8qP20AtiHAuHfSQ4iAXEaTIBC6hqBG3F9ItdAj0cBz9k28otgc9Z88oske%2FKl0aGhTCR03jpBslqLg%2BhDbDwMRN8Yyon2dFUenOxpTFfq5VZoh7yiEh7UcyYQHKv03zc3Nmy4tEIe6pM4AaRRUHdkhLKRFNM42x%2Bzugz0qBgdJp9ihatEDnhFhNSsVTc52t8hBEmMiB%2BIubDGOqlq%2B2Zqt41UZtWzZOgAR0qkKL5CdEIcXYUJrpVS06F5ExV96W%2BAVBYWJF2IVWoYioohi51JQpKWj1lZo4yu0%2BZ2WBIMgOjzO5TZmBWl5lltHVmOh06M%2BxL6Mxq6WxiOjBKMjZ%2Bp1R845gjtoUeKlqYahEAkfraMFEKeBXRwFcYIQ2KxW1Kw4aQ71AtOgo9JD14psPQqcvHsNryMYwO%2BVxEPXZLPeJGnQpKm%2BwWqYRGieBHbv9EklI5CTh3JISKts%2BRQYyGBIDdloDZIQHnEhJwOhJIg3wxgnj8kVzsQ8zROpG5BKz24gnsPo%2BJSwQ%2BaAS%2BCTrOja7rySVIn41xf%2F24t5up%2F6Zx744Xh3eVP2bmkC4O8%2FHUuArrjjmgU0Orazw2rnlsWFbjgdPpCPyrHRuG0Q50P0D6vYEioc5kxR8%2B3IUZbvQgEjL%2BUb5Sb2CPWC4314isK0rkexEU%2B7oHTVCcIxV7UdMEOv15PknijqbMQ%2F%2BIFrHEAPETRur2LV34qhYYIpDjl%2FqPBOcltiODj8R2eQr04HU%2BHF7Bq7wisqH7hxI4zfBFSVU9bkfqvAeps%2BGQao2k9iDV6UGqPRxS7VdJpYyHNKAxJLdn9ow5uHZwvI1muwfN1rlpzroKf8BjxSCh4pl5Vxn5mwQqL4HsxnW%2B%2BSN5w97Umui2F4V8BaXgiq28UYPOOTX4H10KZj006A4n1czeTaq5%2BSHS57pnDiK7OPN6trBc%2B8LZwh1ldE4ZGYOQkemeVUaiWv6rLDcv%2F7oHHv4C)


###   5.1 Correctness
Users login using their credentials and are able to post questions ,upvote and downvote on discussions.They can upvote or downvote a certain discussion once and can cancel their previous vote.The lecture will decide to rank the discussions according to the upvotes or both the upvotes and downvotes. 

### 5.2 Reliability and Efficiency
With a good internet connection the system will update automatically as it depends on the internet connection

### 5.3 Usability
It works on all devices as it supports all browsers all it requires is a an internet connection

### 5.4 Maintainability
If there problems with the software or changes are needed, it will be easy to locate and fix, this allows some parts of the code to be reused.

## External interface requirements

### 6.1 User interface
Its easy for everyone and all students will be to understand and use it effectively.We plan to make stylish and interesting for all who will be using it.

### 6.2 Software interface
The languages that will be used in our program will be PHP and Javascript for style and the required objects.To access and manipulate the database we will be using Mysql

## 7. Security Requirements
System requires valid user login details and they will be unique for every user to prevent cross contamination of private user info such as personal details and password.
     
## Case diagram
![Case diagram(1)](https://user-images.githubusercontent.com/30465580/55580580-251e7f80-571b-11e9-986e-375921a6c753.jpg)