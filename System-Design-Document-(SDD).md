# Table of Contents

* [1. Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#1-introduction)

  * [1.1. Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#11-purpose)

  * [1.2. Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#12-scope)

  * [1.3. Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#13-glossary)

  * [1.4. Overview of the Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#14-overview-of-the-document)

  * [1.5. Motivation](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#15-motivation)

* [2. Design Overview](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#2-design-overview)

  * [2.1. Description of the Problem](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#21-description-of-the-problem)

  * [2.2. Technologies Used](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#22-technologies-used)

  * [2.3. Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#23-architecture-design)

     * [2.3.1. Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#231-class-diagram)

     * [2.3.2. Home Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#232-home-page)

     * [2.3.3. Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#233-activity-diagram)

     * [2.3.4. Project Plan](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#234-project-plan)

   * [2.4. System Operation](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#24-system-operation)

* [3. Use Case Realizations](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#3-use-case-realizations)

  * [3.1. Spam SMS Detection Mobile Application System](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#31-spam-sms-detection-mobile-application-system)

     * [3.1.1. UI Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#311-ui-design)

     * [3.1.2. Database Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#312-database-design)

     * [3.1.3. User Function Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#313-user-function-design)     

     * [3.1.4. Admin Panel Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#314-admin-panel-design)

  * [3.2. User Interface](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#32-user-interface)

     * [3.2.1. Register Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#321-register-page)

     * [3.2.2. Login Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#322-register-page)

     * [3.2.3. All Messages Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#323-all-messages-page)     

     * [3.2.4. Spam Box Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#324-spam-box-page)

     * [3.2.5. Settings Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#325-settings-page)

     * [3.2.6. Spam Box Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#326-blocked-users-page)

* [4. References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document-(SDD)#4-references)

# 1. Introduction

This report intends to inform and guide the user regarding the design of our software. The software design description and working procedures of our spam SMS detection mobile application will be presented throughout the report, in detail.

## 1.1. Purpose 

The purpose of our Spam SMS Detection Mobile Application software is to maintain a safe, private and relevant text messaging environment in the world of telecommunication. None of us want to receive SMS messages that are not relevant with respect to our interests. The proposed software will detect and filter spam text messages received by the user, and allow for a more relevant and understandable SMS inbox. In addition, the personal and confidential information of the users of our software will be protected against the malicious intentions of SMS spammers, who are constantly trying to unwillingly access and obtain this information. With that said, we hope to contribute to the text messaging experience of our users in a way that is most user-friendly and convenient for them.

## 1.2. Scope

The spam SMS detection model will be based on the Naive Bayes classifier algorithm, which will be implemented in the Python programming language. Text preprocessing, tokenization and feature extraction techniques will be performed in cooperation with the Naive Bayes algorithm. The mobile application will be developed inside a computer environment, with the help of the React Native tool and JavaScript. The mobile application will rely on a server (computer) to carry out rapid spam SMS detection and filtration tasks.

Registered users will be given access to two different SMS inboxes: one that contains all SMSs and one that contains solely the spam SMSs. The contents of a spam SMS will be hidden, unless the registered user would like to see it. For each spam SMS, registered users will be given a choice:

* Delete the spam SMS.
* Delete the spam SMS and block the sender.

The user interface will include a settings page where registered users will be able to get help regarding the use of the application, update their personal information and see a list of the senders they have chosen to block. Here, they will be able to unblock senders that they had previously blocked. The user interface will be designed in a clear and user-friendly fashion that will allow registered users to benefit from the services of our application with ease.
There will be a database within the server. The database will contain:

* The registered users and their personal information that they have given to register to the system.
* The SMSs of all registered users.
All data inside the database will be kept strictly confidential for the privacy and security of our registered users.

## 1.3. Glossary

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/glossary.PNG)

## 1.4. Overview of the Document

Part 1 of this document has served as an introduction to the software design description of our project. Part 2 will focus on the problem that the project intends on resolving and the architecture of the system. Part 3 will concentrate on the block diagrams, which have been drawn based on the information gain that we have acquired throughout the Software Requirements Specification period of our project.

## 1.5. Motivation

As also mentioned in the Literature Review and Software Requirements Specification documents, our motivation for this project is to provide a safe and convenient text messaging environment for mobile phone users. The popularity and widespread use of SMS messaging has unfortunately created an opportunity for SMS spammers to exploit from mobile phone users and intrude their privacy. SMS spammers are on the quest to obtain the personal/confidential information (such as credit card numbers, passwords, contact lists, ...) of mobile phone users via the malware that they try to place inside their mobile phones. Links inside spam SMSs oppose a threat to mobile phone users because they may direct mobile phones to viruses or malware. In addition to SMS spam being a threat, it is also a waste of time and space for mobile phone users. It is possible to say that we all want to receive text messages that are legitimate with respect to our interests or potential interests. The mobile application we intend on developing is bound to create a safe, private and relevant SMS inbox and offer a convenient text messaging environment to all our registered users.

# 2. DESIGN OVERVIEW

## 2.1. Description of the Problem

The problem that served as a driving factor for this project was the increase in the SMS traffic throughout the world. This increase brought along an increase in SMS spam. We carried out a thorough research during the Literature Review for our project and gained valuable information regarding what SMS spam is and how it can be handled. The negative effects of SMS spam have been discussed in detail, above in Part 1 of this document. With the mobile application that we are developing, we aim to get in the way of SMS spam and protect our registered users from the threats opposed to them by SMS spammers and keyloggers while allowing for a convenient and legitimate text messaging environment for everyone.

## 2.2. Technologies Used

The Naïve Bayes classifier for the spam SMS detection task will be implemented in the Python programming language. We will use Jupyter Notebook as the program development environment for Python. Once the spam SMS detection and filtration model is ready, we will use the React Native tool along with JavaScript to develop our spam SMS detection mobile application.

## 2.3. Architecture Design

Before proceeding any further, we would like to restate some of the contents that are inside our Literature Review and Software Requirements Specification documents in order to briefly discuss our dataset, and spam detection/filtration model. The proposed spam SMS detection mobile application will be developed for the English language, as this will allow us to appeal to the widest range of users. Our dataset will be the SMS Spam Collection Dataset from the UCI Machine Learning repository. [16] For the generation of our model:

* Text preprocessing will be performed on the raw data,
* Tokenization of words will be done,
* Feature extraction and vectorization (via the Bag of Words method in Python) will be done,
* The dataset will be proportioned into 70:30 (in terms of training/testing),
* 70 percent of the data will be used to train the model with the Naïve Bayes machine learning classifier,
* 30 percent of the data will be used to test the trained model.

The spam SMS detection model will be located inside a computer environment (which will be our server) and spam detection/filtration will be performed here. This will ultimately necessitate an efficient utilization of a database, which will also be located inside the server. There will be a client-server model in the system, where all mobile phones (that are using our application) will be clients that are acquiring services from the server. The SMSs of all registered users will stored inside the database, as they are received on mobile phones. Each SMS will be accessed from the database and put through our spam SMS detection model at the server. The value of the IsSpam Boolean variable (will be provided in the Class Diagram) for each SMS will be updated depending on the output of the spam SMS detection model. Based on the value of the IsSpam variable of a given SMS, that SMS will be shown to the registered user (who will be using the application on his/her mobile phone) as either spam or legitimate. Spam SMSs will be placed inside the Spam Box while legitimate SMSs will be placed inside the All SMSs box. 

The general structure of our spam SMS detection model has been given above. Just for clarification, our application will not be designed for messaging (conversation) purposes. The application will be designed for detecting potential spam content inside the text messages that our registered users will have received. Thus, registered users will not be able to generate any kind of reply to the SMSs that they have received, by using our application

### 2.3.1. Class Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/ClassDiagram.JPG)

*Figure 1: The class diagram displaying the functions of the spam SMS detection mobile application.*

Figure 1 shows the User and Message classes that are necessary for the operations of our spam SMS detection mobile application. First, let’s start with the User class. The Register() function will enable the user to register to the system using his/her username, phone number and email address. This information will be stored in the Username, PhoneNumber and Email variables respectively, for each user. During registration, the user will pick a password for himself/herself which will be stored in the Password variable. Once registered to the system, the registered user will be able to login to the system with the Login() function, using his/her username and password. With the UpdateInformation(User) function, the user will be able to update his/her personal information. 

The ShowUserBlacklist() function is for the user to view the list of the registered users that he/she has blocked. The status variable is to distinguish whether a registered user is banned from the system (by the admin) or not. If the Status variable is 1 for a given registered user, that registered user is active. If the value of the Status Variable is 0 for a given registered user, this means that the registered user has been banned from the system by the admin. Thus, the UpdateUserStatus(User) function is for the admin to update the Status variable of the registered users. Finally, the Logout() function will enable the registered user to logout from the system. (For clarification, the ID variable will not be asked from the user during registration and will only be utilized inside our database as the PRIMARY KEY of the table that stores the registered users.)

The second class is the Message class. Similar to the ID variable in the User class, each message will also be stored in our database with its own ID. This ID variable will serve as the PRIMARY KEY of the table that will store all SMSs in the system. The MessageText variable is the variable that will hold the contents of a given SMS. The UserId variable will hold the ID of the user who received that particular SMS. The Sender is a User object and will contain the information of the sender of that particular SMS. If the sender is not a registered user, he/she will be automatically assigned a guest username. The IsSpam variable will be used to distinguish whether a given SMS is spam or not. If the value of the IsSpam variable is 0, this means that the SMS is legitimate. If the value of the IsSpam variable is 1, then that SMS is spam. The SeeAllSMSs() function will enable the registered user to see all of the SMSs in his/her inboxwhile the SeeSpamSMSs() function will only view the spam inbox. Lastly, the SeeHamSMSs() function will show the registered user, only the legitimate SMSs.

### 2.3.2. Home Page

Actor(s): Admin, Registered User

**Precondition:** The application must be launched and running.

Upon launching the application, the registered user will be face to face with the home page. The home page is actually the page where his/her inbox is presented to the registered user. There will be buttons that can direct the registered user to the spam inbox page and settings page. The registered user will be able to benefit from the services of the system from the home page (main inbox page), spam inbox page and settings page.

**Basic Sequence:**

**1.** After launching the application, the home page (inbox page) will be visible to the registered user.

**2.** The sender (will be shown with his/her name in the contact list or just his/her phone number, given that he/she is not in the contact list) of each SMS will be seen as a label on the SMS. The first few words of the contents of the text messages will be visible as a preview.

**3.** Clicking on an SMS will open the contents of it.

**4.** In the home page, each SMS will have a trash can icon next to it. The registered user can choose to delete a given SMS by clicking on this trash can.

**5.** Via the buttons on the home page, the registered user can navigate between the home page (inbox page), spam inbox page and the settings page.

### 2.3.3. Activity Diagram

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/ActivityDiagram.JPG)

*Figure2: The activity diagram for the spam SMS detection mobile application*

Upon launching the application, the registered user will be face to face with the home page where he/she can see all of the SMSs that he/she has received. Once he/she clicks the spam inbox button, he/she will be directed to the spam SMS inbox. If there are spam SMSs present at the moment, they will be displayed. Otherwise, an empty spam inbox will be displayed and the registered user will exit the system. In the case where spam SMSs are present, a choice as to whether he/she wants to delete a given spam SMS will be given to the registered user for each spam SMS. This will be possible through the trash can icon that will be placed next to each spam SMS. Once the registered user has deleted the SMS(s) that he/she had chosen to delete, he/she will exit the system.

### 2.3.4. Project Plan


*The Gantt chart of our work plan is given below:*

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/workplan.JPG)

*Figure 3: The Gantt chart of the project work plan.*

There will be various tasks and assignments throughout the software development process. As team members, we will participate in all of these tasks and assignments together, as a team. However, dividing the workload between team members is bound to increase our efficiency and raise self-awareness for us all. We have shown the dividing of the workload on the above Gantt chart and aim to follow the given project work plan.

**Code Lookup and Research:** The task in which we will research new algorithms, code snippets and techniques that are of potential use for our project.

**Review of Codes:** The task in which we will review and reconsider our code for accuracy and compatibility.

**Preparing Workload Plan:** The preparation of the weekly and monthly workload distribution between team members. This will be updated as the tasks and assignments are completed.

**SRS and SDD Finalization:** Making updates to the SRS and SDD documents based on change of needs and design renewals.

**Preparing Test Plan:** The preparation of the test cases in the Test Design Specifications document once they are properly designed and classified.

**Testing and Maintenance:** Checking for errors and testing undesired conditions.

**Software Design:** User interface and functionality design based on user requirements.

**Software Implementation and Testing:** Forming the components of the software and testing their functionality.

**Testing and Release:** Final tests for functionality, fixing bugs and making possible improvements. Release of the final product.

**Final Project Report and Demo Video:** Recording a video of the developed software in demo format. The video will then be uploaded to Youtube.

**Project Presentation Preparation:** Preparation of the presentation slides and presentation rehearsals.

## 2.4. System Operation

For each spam SMS, the registered user will be given a choice as to whether he/she wants to simply delete the spam SMS or block the sender also. This functionality will be provided with the aid of a pop-up window. The window will include two buttons with one labeled “Delete” and the other labeled “Delete and Block”. In the future, the registered user may want to unblock a sender whom he/she had blocked previously. This functionality is also provided. From the home page, navigation to the settings page is possible through an icon that represents settings. At the settings page, the registered user will be offered a button. By pressing this button, the registered user will be able to see a list of the senders that he/she had blocked in the past. Next to each sender, an icon will be present. Clicking on that icon will unblock that sender.

In addition to registered users being able to block each other, the admin has the privilege of banning registered users of his/her choice, from the system. If the admin suspects any threats from a given registered user, he/she will update the Status variable of that registered user via the UpdateUserStatus(User) function. Once the value of the Status variable for a given registered user has been updated to 0 by the admin, that registered user will be banned from the system and will not be able to benefit from the services provided by the system.

Finally, changes in the personal information of registered users need to be known and updated in the database. Username, password, phone number and email changes will be handled with a personal information button (that will direct the registered user to a page where he/she can update the changes in his/her personal information) in the settings page. The registered user will be able to update his/her personal information there. Updates in the personal information of the registered user will be automatically transferred to our database on our server.

# 3. Use Case Realizations

## 3.1. Spam SMS Detection Mobile Application System

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/ssdmas.JPG)

*Figure 4: The Spam SMS Detection Mobile Application System*

Above, Figure 4 displays the block diagram of our spam SMS detection mobile application system. The block diagram is composed of four main components (UI Design, Database Design, User Function Design and Admin Panel Design) and their sub-systems. Each of the main components is discussed below:

### 3.1.1 UI Design

The User Interface (UI) design is made to explain the interactions between the user (not registered) / registered user and the system. The UI design has six sub-systems:

 * **Register Page Design:** Designed for users to register to the system using their personal information. Users who have registered to the system will become registered users.
 
 * **Login Page Design:** Designed for registered users to login to the system with their usernames and passwords.

 * **All SMS Page Design:** Designed for registered users to see all of the legitimate text messages that they have received.

 * **Spam Box Page Design:** Designed for registered users to see all of the spam text messages that they have received.

 * **Settings Page Design:** Designed for registered users to update their personal information, see the list of other registered users that they have blocked, get help regarding the use of the application and possibly delete their account (if they do not wish to use the application anymore).

 * **Blocked Users Page Design:** Designed for registered users to see the list of other registered users whom they have blocked.

### 3.1.2 Database Design

The Database Design is made in order to efficiently plan the storage of the data that is necessary for the operation of the system. The three sub-systems for the database design are: entities, tables and relations. We will have two entities: User and Message. The tables used for storing the User and Message entities will be related to each other.

### 3.1.3 User Function Design

The User Function Design describes the possible functions of the registered user. The six sub-systems indicate that registered users are able to update their personal information, delete a selected spam SMS, block a selected spam SMS sender, unblock a spam SMS sender that they had previously blocked, search for a sender of their choice and search for a certain keyword.

### 3.1.4 Admin Panel Design

The Admin Panel Design is used to explain the functions of the admin. The admin is capable of performing all of the functions that are done by the registered user (as also stated in the Software Requirements Specification document). In addition to these functions, the admin has two privileges. These privileges are shown with the sub-systems of the Admin Panel Design: See All Registered Users and Ban Registered User. The admin is able to view a list of all registered users (with their personal information such as phone number and email) along with their Status variable. Furthermore, the admin is able to ban registered users from the system by updating their Status variable to 0. Inversely, the admin can reactivate the account of a previously banned registered user by updating his/her Status variable to 1 again.

## 3.2. User Interface

This section of our report will concentrate on the buttons and layouts of the user interface pages. The design of these pages has been made in order to maintain a user-friendly user interface. The pages are the: Register Page, Login Page, All Messages Page, Spam Box Page, Settings Page and the Blocked Users Page.

### 3.2.1. Register Page

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/RegisterPage.JPG)

*Figure 5: The Register Page.*

The Register Page is presented above, in Figure 5. This page has been designed for non-registered users to register to the system, and thus become registered users. During registration, the users select a username and password for themselves. Their username and password pair will be used by registered users to login to the system and benefit from its services. Phone number and e-mail are the two other pieces of information that are required for registration. Registered users will be able to change/update their username, password, phone number and/or email in the future; if necessary.

### 3.2.2. Login Page

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/LoginPage.JPG)

*Figure 6: The Login Page.*

Figure 6 displays the Login Page. This page is for registered users to login to the system and start benefiting from its services. Registered users who are viewing this page will have already registered to the system and decided on their username and password. They will enter their username and password, and click on the “Login” button. Then, they will be logged in to the system.

### 3.2.3. All Messages Page

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/AllMassagePage.JPG)

*Figure 7: The All Messages Page.*

Above, Figure 7 shows the All Messages Page. Upon logging in, this is the page that the registered users will be face to face with. Thus, the All Messages Page will also serve as the home page of the application. In this page, the registered users will be able to view the legitimate text messages that they have received. The first few words of each SMS will be shown as a preview of that SMS. Clicking on an SMS will open it and view its full contents. Next to each SMS, there is a trash can icon. Clicking on the trash can icon that is next to a particular SMS will delete that SMS. Above the “All Messages” text, there are two buttons: All SMSs and Spam Box. The “All SMSs’’ button is used to navigate to the All Messages Page while the “Spam Box” button is used to navigate to the Spam Box Page (will be presented below). Next to the “All Messages” text, there is a gear icon. Clicking on this gear icon will take the registered user to the Settings Page (which will also be presented below). These are the functionalities of the All Messages Page.

### 3.2.4. Spam Box Page

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/SpamBoxPage.JPG)

*Figure 8: The Spam Box Page.*

Figure 8 shows the Spam Box Page. This page has been designed for registered users to be able to view the spam text messages that they have received. Navigation between the All Messages Page and the Spam Box Page is possible with the help of the “All SMSs” and “Spam Box” buttons. As mentioned previously, the “All SMSs” button will take the registered user to the All Messages Page, while the ‘Spam Box” button will take the registered user to the Spam Box Page. Unlike legitimate text messages, the first few words of spam SMSs are not displayed as a preview. Instead, the string “SPAM!” is displayed for each spam SMS. Similar to legitimate SMSs, each spam SMS has a trash can icon next to it. The functionality of the trash can icon that is next to spam SMSs is a bit different than the functionality of the one next to legitimate SMSs. Clicking on the trash can icon that is next a particular spam SMS will open up a pop-up window. This pop-up window will give the registered user a choice as to whether he/she wants to simply delete that particular spam SMS, or block its sender in addition to deleting it. Finally, the gear icon that is next to the “Spam Box” text is used to navigate to the Settings Page, which is presented below in section 3.2.5 of this document.

### 3.2.5. Settings Page

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/SettingsPage.JPG)

*Figure 9: The Settings Page.*

The Settings Page, which is given in Figure 9, has been designed to enhance the functionality of our spam SMS detection mobile application. Similar to the All Messages Page and Spam Box Page; the “All SMSs” button, “Spam Box” button and the gear button (icon) are present. As mentioned previously, these three buttons are for navigation between the All Messages Page, Spam Box Page and the Settings Page. The Settings Page contains four different options: Personal Information, Blocked Users, Help and Delete My Account. Clicking on the “Personal Information” option will take the registered user to a page where he/she can change or update his/her personal information such as username, password, phone number and/or e-mail. The “Blocked Users” option will navigate the registered user to a page where he/she can view a list of the registered users that he/she had previously blocked. The “Help” option is for registered users to obtain information regarding the use of the application. Lastly, the “Delete My Account” option will enable registered users, which do not want to benefit from the services of the system anymore, to delete their accounts.

### 3.2.6. Blocked Users Page

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/BlockedUserPage.JPG)

*Figure 10: The Blocked Users Page*

Above in Figure 10, the Blocked Users Page is given. The Blocked Users Page is reachable through the Settings Page. To navigate back to the Settings Page, the registered user needs to click on the gear icon that is next to the “Blocked Users” text. At the Blocked Users Page, the list of the registered users that he/she had previously blocked is shown to the registered user. Next to each blocked registered user, there is an icon. By clicking on the icon that is next to a particular blocked registered user, that registered user can be unblocked. These are the functionalities of the Blocked Users Page.

# 4. References

**[1]** Nagwani, N. K., &Sharaff, A. (2017). SMS spam filtering and thread identification using bi-level text classification and clustering techniques. Journal of Information Science, 43(1), 75–87.

**[2]** D. Delvia Arifin, Shaufiah and M. A. Bijaksana, "Enhancing spam detection on mobile phone Short Message Service (SMS) performance using FP-growth and Naive Bayes Classifier," 2016 IEEE Asia Pacific Conference on Wireless and Mobile (APWiMob), Bandung, 2016, pp. 80-84.

**[3]** Bakliwal, Aditya & Agarwal, Shubhangi&Mehndiratta, Pulkit. (2018). A Comparative Study of Spam SMS Detection Using Machine Learning Classifiers. 1-7.

**[4]** M. Jameel, Noor. (2018). SMS spam detection using association rule mining based on sms structural features. Journal of Theoretical and Applied Information Technology. 96.

**[5]** Kaya, Yilmaz. (2018). Spam SMS’lerinfiltrelenmesindeyenibiryaklaşım: Motif örüntüler. GaziÜniversitesi Fen BilimleriDergisi Part C:TasarımveTeknoloji. 6. 436-450.

**[6]** Bäckman, D. (2019). EVALUATION OF MACHINE LEARNING ALGORITHMS FOR SMS SPAM FILTERING (Dissertation).

**[7]** Pradeep Kumar Roy, Jyoti Prakash Singh, Snehasish Banerjee. (2019). Deep learning to filter SMS Spam. Future Generation Computer Systems. Volume 102.Pages 524-533.

**[8]** Akshay Divakar, Sitaraa Krishnakumar. (2019). SMS Spam Detection using Tokenization and Feature Engineering. International Journal of Recent Technology and Engineering (IJRTE). Volume-8 Issue-3. Pages 6805-6807.

**[9]** Tokenize Words and Sentences with NLTK. [Online]. Available: https://www.guru99.com/tokenize-words-sentences-nltk.html.

**[10]** Sable, M.S., &Kalavadekar, P.N. (2016). SMS Classification Based on Naïve Bayes Classifier and Semi-supervised Learning.

**[11]** Ham or Spam? SMS Text Classification with Machine Learning. [Online]. Available: https://towardsdatascience.com/sms-text-classification-a51defc2361c.

**[12]** Popovac, Milivoje &Karanovic, Mirjana &Sladojevic, Srdjan&Arsenovic, Marko &Anderla, Andras. (2018). Convolutional Neural Network Based SMS Spam Detection. 1-4.

**[13]** Kim, Hwa-Yeon & Lee, Jinsu& Yeo, Na & Astrid, Marcella & Lee, Seung-Ik& Kim, Young-Kil. (2018). CNN based Sentence Classification with Semantic Features using Word Clustering. 484-488.

**[14]** Implementing a Multinomial Naive Bayes Classifier from Scratch with Python. [Online]. Available: https://medium.com/@johnm.kovachi/implementing-a-multinomial-naive-bayes-classifier-from-scratch-with-python-e70de6a3b92e.

**[15]** Introduction to Logistic Regression. [Online]. Available: https://towardsdatascience.com/introduction-to-logistic-regression-66248243c148.

**[16]** SMS Spam Collection Data Set. [Online].
Available: https://archive.ics.uci.edu/ml/datasets/sms+spam+collection.



