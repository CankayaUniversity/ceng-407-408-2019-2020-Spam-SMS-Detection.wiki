# Table of Contents

* [1. Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#1-introduction)

  * [1.1. Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#11-purpose)

  * [1.2. Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#12-scope)

  * [1.3. Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#13-glossary)

  * [1.4. Overview of the Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#14-overview-of-the-document)

  * [1.5. Motivation](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#15-motivation)

* [2. DESIGN OVERVIEW](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#2-design-overview)

  * [2.1. Description of the Problem](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#21-description-of-the-problem)

  * [2.2. Technologies Used](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#22-technologies-used)

  * [2.3. Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#23-architecture-design)

     * [2.3.1. Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#231-class-diagram)

     * [2.3.2. Home Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#232-home-page)

     * [2.3.3. Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#233-activity-diagram)

     * [2.3.4. Project Plan](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#234-project-plan)

   * [2.4. System Operation](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#24-system-operation)

* [3. Use Case Realizations](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#3-use-case-realizations)

  * [3.1. Spam SMS Detection Mobile Application System](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#31-spam-sms-detection-mobile-application-system)

     * [3.1.1. UI Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#311-ui-design)

     * [3.1.2. Database Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#312-database-design)

     * [3.1.3. User Function Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#313-user-function-design)     

     * [3.1.4. Admin Panel Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#314-admin-panel-design)

  * [3.2. User Interface](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#32-user-interface)

     * [3.2.1. Register Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#321-register-page)

     * [3.2.2. Login Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#322-register-page)

     * [3.2.3. All Messages Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#323-all-messages-page)     

     * [3.2.4. Spam Box Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#324-spam-box-page)

     * [3.2.5. Settings Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#325-settings-page)

     * [3.2.6. Spam Box Page](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/System-Design-Document#326-blocked-users-page)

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







