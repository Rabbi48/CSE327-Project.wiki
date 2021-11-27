# 1. Introduction

## 1.1 Purpose
The software that we aim to develop is an online web based application and a digital service that is aimed at delivering fitness related courses. The name of the project is The Athletic Metric will be a web based application project. Will have solutions to all fitness related problems like obesity, weight gain. This will be mainly an online course selling website.  

## 1.2 Intended Audience. 
This document is intended to be referred to by all the members associated with this project, including all the potential stakeholders, project managers, software developers, and testers. Other departments, specifically the marketing department, may use this document to get a clearer idea of the product. People who will be responsible for hardware setups can also refer to his document.

## 1.3 Intended Use. 
The suggestions on how to use this document effectively are described below :- 
<Purpose> All potential partners are mentioned to take a gander at this part to find out about what we intend to accomplish with our product.
<Product Scope and Overall Description> 
The advertising/deals department might suggest this to all likely and available products and solutions available as of now on the internet see how our product compares to existing products and plan techniques to do the underlying launch.
<User Needs and Classes> This data is fundamental to the task director, and different pioneers as this will permit them to direct which features will be utilized by whom and which highlights are a flat out necessary on our product. This will help the task directors decide the utilities of the product being made.
<Operating environment>   This data is fundamental to the task director, and different pioneers as this will permit them to direct which features will be utilized by whom and which highlights are a flat out must in our product. This will help the task directors decide the utilitarian prerequisites of the item.

## 1.4 Product Scope. 
This application’s primary goal is to educate the general public about fitness and also show them that changing a person’s physical appearance is not an impossible task. The main agenda of this project is done on the basis that digitalization should not be used as an excuse for idleness and obesity. Adding technology through this process will allow users who did all of this in the gym or at home. This will also give a sense of reliability and rambunctiousness to the entire process as all the information is kept in a single place. 
This also means that the maintenance costs should be kept minimum so that the customer does not get discouraged from investing in the initial set-up. 

## 1.5 Risk Definitions
There are several risk factors for this project. Our target customers are everyone in this world except for old people and newborn babies. People will be interested in buying our product because in 2016 alone 1.9 billion people were overweight and among them 650 million people were obese. Obese being slightly worse than overweight. 39 million children under the age of 5 were overweight or obese in 2020 alone. However since this is a new concept people might find it hard to accept at first.

# 2. Overall Description 
The software(a web app) that we are building is a Fitness Management System. It's not a new product entirely. There are some systems in the market but they are way too expensive and not meant for the general public. They however will not provide all the solutions. For this reason, only a fraction of all the people use these management systems. Our target is to keep the price of this product minimum. So, we will add only the most essential features. 

## 2.1 User classes and characteristics
Primary users of our product will be people looking to lose weight and gain muscle. On our website the instructors will use this to create and sell their own courses, the admins will use this to keep track of the sales and employees. Secondary users will be anyone else looking to gain weight or people trying to put on some muscle mass, tertiary users are those that will come to use our product for slight physical improvements, like gaining a few inches on their biceps or triceps.
## 2.2 User Needs
The software will be developed according to the needs of the users. There will be courses like weight training, cardio, kickboxing, yoga, diet plan courses, plyometrics and HIIT. A user would be able to choose a course according to their needs. For example a person trying to lose weight would be interested in choosing a cardio or a weight training course. A person trying to gain muscle would be interested in a weight training course. A person trying to be flexible could choose a yoga course. The admins would be responsible for managing and keeping track of all buying and selling that will occur on the website as well as add new features as well as maintain all the required databases.

## 2.3 Operating Environment
This product is a web application that can be worked from any web browser program. The web application is relied upon to be facilitated on an Apache server that is in-house (dwells on the equipment) or can be facilitated on any internet based server to get to it from anyplace. The facilitating will be chosen by the client's needs. Due to the online idea of this product, it tends to be worked from any OS that has programs like Google Chrome, Safari, Firefox. Due to the plan and nature of the product, the UI/UX may not be as engaging as it ought to be on little mobile phones as it will have many highlights, buttons, and data on each and every page.  Little gadgets like phones or smaller size tablets or android or apple smartwatches are not suggested for this product.
## 2.4 Constraints
As this will be a video-heavy and picture-heavy website we will need to optimize these features so that they can be easily loaded upon request. We might need to apply concepts from data structures and algorithms in order to achieve them. The system should have an association with the web in the event that the client decides to accept online data set services as every one of the information will be brought from the data set over the web.

## 2.5 Assumptions
We can expect that the client will have a working PC that will have connection to the internet. The PC should be competent in running the necessary programming i.e.(a web browser, internet connection and so forth) Since the application is an electronic application we expect that the client is equipped for working a PC and utilizing the web through an internet browser. we expect that the client knows English as information in the product and the names of the drugs are in English.

# 3. Requirements

##  3.1 Functional requirement
 A. Login and Create account
* Users can login using their username and password

-Success- The username & password  is valid and after that the home page is loaded.

-Failure- Display error message saying that username or password didn’t match.
* A new user can create a new user account by giving their full name, desired username, desired password, confirm password, birth date, weight and height.

-Success- The username is unique, the password is  matched with the confirmed password and all other  information is successfully stored in our database.

-Failure- Display error message saying  the username already exists and or the password does not match the confirmation password.



B. User information page

* User can see his/her existing enrolled courses and all other related information

* As a user, I want to edit existing data and add new data also
I want to delete existing data if I want.

Confirmation: All the information the user can see, he can also
update them, can add new information, and if wishes delete them.

– Normal users(trainers and clients): can add new courses, update information about the existing ones and delete the existing ones. These
alterations can be done whenever suitable by users.


C. Search option

* Confirmation: In the search bar users can search for courses by typing which type of course they are interested in.

By Name: users can search for a course by typing course name keyword.


D. Online Courses

* Users can browse through various types of courses by their respective categories and then users can select and buy from any of these courses.

-Success- Upon successful payment completion users can add these new courses onto their own pool of courses 

-Failure-If a user does not want to continue a course that he or she likes then he can have a 30 days money back guarantee. If he is a regular customer then the money 100% money back is guaranteed, if he is not then it is less than 100%. 

E. Show cart
* Confirmations: From the Course section users can add Course to their cart, they can manage them.
Quantity: In the cart, the user can checkbox the courses they will buy.

Remove: If the user doesn't want any of the courses they selected they can just uncheck them from the cart.
Clear: If the user wants to remove everything in the cart they can do it by clicking the clear cart button.

F. Payment procedure 
* Confirmations: From the cart, users can confirm the order.

Payment: Users will have to purchase the courses via PayPal.


 
# 4. Other Nonfunctional Requirements
## Minimum hardware requirements:
Processor: 1.9 gigahertz (GHz) 32bit- or 64bit dual core processor with SSE2 instruction set
Memory: 2GB RAM
Display: Super VGA with a resolution of 1024 x 768
## Recommended hardware requirements:
Processor: 3.3 gigahertz (GHz) or faster 64bit dual core processor with SSE2 instruction set
Memory: 4GB RAM
Display: Super VGA with a resolution of 1270x720
 
## Network requirements:
Bandwidth greater than 1.25 MB/s(10mbps) for playing course videos.
Latency under 300ms
 

## Supported web browsers and their descriptions:
* All modern web browsers like Google Chrome, Chromium based browsers, Mozilla Firefox, opera mini, safari, etc.

* With all those requirements fulfilled, the web website should load the pages in under 2 seconds and response time with the database should be less than 2 seconds. 

* The website should run on all kinds of systems like PCs or smartphones.

* Fair amount of people should be able to use the application simultaneously without any problem and the application should be easily accessible. No one should be able to access the data in the database without proper authentication.

* Any alteration made to the database should be updated immediately. There should not be any data inconsistency.

* There should be a backup of all the data in case of an accident. The storage capacity of a hard disk or solid-state drive should be sufficient so that the user should not have to face any issues regarding storage down the line.
