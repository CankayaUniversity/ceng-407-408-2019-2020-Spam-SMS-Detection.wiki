# Table of Contents

* [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#abstract)

* [1. Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#1-introduction)

* [2. Related Work](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#2-related-work)

  * [2.a. A General Overview on the Necessity of Spam SMS Detection](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#2a-a-general-overview-on-the-necessity-of-spam-sms-detection)

  * [2.b. Algorithms and Methodologies used in Previous Work](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#2b-algorithms-and-methodologies-used-in-previous-work)

  * [2.c. Language and Dataset](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#2c-language-and-dataset)

  * [2.d. Results of our Research](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#2d-results-of-our-research)

* [3. Conclusion](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#3-conclusion)

* [4. References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/wiki/Literature-Review#4-references)

# Abstract

Short Message Service (SMS) is one of the basic, yet most significant means of communication in the modern world. Similar to all means of communication, the world of SMS communication is also prone to controversy. This brings us to the topic of spam SMS detection. Although the use of real-time messaging applications has a tendency to surpass the preference of SMS usage nowadays, communication via SMS is still widely used throughout the world. Thus, a necessity of sorting out and filtering different varieties of SMSs is born. In this report, we will address SMSs as either spam or legitimate. Although many definitions are possible, we can simply refer to a spam SMS as an SMS that contains unnecessary/unwanted content or puts the user at risk. The risks include loss of data, invasion of privacy and the unauthorized access of personal or confidential information. To choose between a legit SMS and an SMS as described above, spam SMS detection has proven to be vital. As a result of our research, we came to a realization that there does not exist such a mobile application which is capable of detecting whether a certain SMS is spam or not. There does exit previous work on how to detect and handle spam SMS. However, we intend to improve and contribute to this previous work by putting forth a mobile application which will assist mobile users in sorting out and filtering their SMS inboxes. Within our report, we will explain the necessary methods and algorithms for the creation of our spam SMS detection mobile application.

**Keywords:** Spam SMS Detection, Machine Learning Classifiers, Deep Learning Techniques, Data Analysis, Data Cleaning, Pre-processing. 

# 1. Introduction

With billions of mobile phone users sending trillions of text messages (SMSs) daily, SMS communication is widely utilized. The number of spam SMSs sent worldwide has shown an increase with respect to the increase in SMS utilization. So naturally, the increase in the number of spam SMSs poses a great risk for mobile phone users engaging in SMS traffic. As mentioned in the abstract, this risk can be categorized into loss of data, invasion of privacy and the unauthorized access of personal/confidential information. Data such as lists of contacts, image files, credit card numbers and passwords are vulnerable to attacks from malware and key-loggers that have hidden their true intentions behind the contents of spam SMSs. In addition to problems surrounding the security and privacy of mobile phone users that are actively taking place inside their respective SMS traffic, spam SMSs simply cause irrelevancy inside the SMS inboxes of mobile phone users by crowding the inbox with unnecessary and unwanted text messages. Similar to the e-mail environment, users do not want to see SMSs that are not of their interest or potential liking. The goal of this project is to serve as a defense wall against the security and privacy issues of the SMS environment and to provide a much more relevant and understandable SMS inbox to mobile phone users. To serve as a solid basis for our project, we conducted a thorough research evolving around the previous work related to our topic of spam SMS detection. We observed that many of the previous work surrounding the spam SMS issue was of research level and did not transform into a user-level product. We came upon various methods and algorithms related with this area of work. Mentioned here as briefly as possible, these methods/algorithms are Naive Bayes, Support Vector Machine, Convolutional Neural Network, Logistic Regression, Long Short Term Memory, Gated Recurrent Unit and Apriori. This research level previous work will be explained in detail, below in the Related Work section of this report. Aside from many research level previous work that we have encountered, we are also aware of a few user-level spam SMS detection products. However, we find them to be insufficient in terms of the ability to distinguish SMSs as either spam or legitimate in a satisfactory manner. This is mainly because they perform filtering and detection just by telephone number or keywords, which are manually entered by the user. These end products did not seem to be efficiently utilizing the concepts of machine learning and deep learning. These concepts are primarily what we want to add to the existing solutions for the spam SMS detection issue. Here in the Introduction section of our report, we tried to give an overview of our research in the spam SMS detection area and aimed to simply put forth what our goal is and how we intend to fulfill it. Throughout the rest of this report, we will give the details of our research and pave our way in terms of developing an efficient spam SMS detection mobile application. 

# 2. Related Work 

## 2.a. A General Overview on the Necessity of Spam SMS Detection 

As mentioned in the Introduction section of our report, the number of spam SMSs has shown a significant increase as the number of SMSs sent daily throughout the world has increased. As an example, we came upon a research that stated that the annual worldwide SMS traffic had risen to over 6.9 trillion all over the world at the end of 2010. This rise in the SMS traffic created an opportunity for spammers to carry out their disturbing work, this being so unfortunate for mobile phone users worldwide. [1] Furthermore, research has it that 30% of Americans received and average of 8.4 spam SMSs monthly in 2015. [4] Previously, we gave a brief explanation as to what spam SMS detection is and why it has proven to be necessary. Within the contents of the articles which we have read through for our research, the reasons behind the need for detecting spam SMSs were taken into hand in terms of different aspects. We can examine these aspects as privacy/security issues and relevancy issues. Mobile phone users obviously want to maintain their privacy, send and receive SMSs in a secure fashion and of course, receive SMSs that are relevant with respect to their interests.  

If we concentrate around the phrase “relevancy with respect to one’s interests”, we see that there are many kinds of spam SMSs that violate this will of mobile phone users. So, what are the kinds of spam SMSs that are not of most mobile phone users’ interests? Credit proposals of banks, promotion and discount notifications of various brands, misleading lottery win announcements, general advertisement messages of all kinds of companies and most importantly fraud. [2] Just for clarification, we would like to draw attention to one point. In some instances, we tend to give out our telephone numbers during surveys, at the cash registers of stores while we are paying, to sign up for websites, etc…In such situations, we are purposely handing out our telephone numbers in order to be kept up to date by the companies that we have filled out surveys for, stores that we have bought from and the websites we have signed up for. Thus, SMSs received from these kinds of senders cannot be thought of as spam SMSs, and need to be especially dealt with during the spam SMS detection process. 

Now that we have discussed the relevancy issues that comes along with the spam SMS detection concept, we need to zero in on the privacy and security threats that spammers bring in to the equation. Just like e-mail spammers, SMS spammers also pose potential of serious danger for mobile phone users. Generally speaking, SMS spammers are seeking to extract personal/confidential information from the smart phones of mobile phone users. They aim to exploit any kind of data leakage that they are able to cause and have a reach at all kinds of unauthorized data that they are able to hack into. When we say personal/confidential information or unauthorized data, we can think of many aspects. To suggest a few: list of contacts, image files, credit card numbers of individuals and passwords. [3] To access these types of data, spam SMS senders have a tendency to install malicious software into the phones of mobile phone users via the harmful text message they send. Scam, fraud, man in the middle attacks and viruses are also possible threats imposed by spam SMSs. [4] 

In addition to the relevancy and privacy/security issues resulting from the sending of spam SMSs, we also came upon a few more problems caused by such text messages. First of all, the importance of time for us all is obviously not to be discussed. Spam SMSs simply steal our time if we take into consideration the time we spend to distinguish between which SMS is spam and which SMS is not. This may not seem time consuming at first, but when thought of on a weekly or monthly basis, this causes an obvious loss of time for an average mobile phone user. Secondly, to the surprise of many, spam SMSs even have the potential to harm human health. As an example, we can mention the harmful health product (weight loss products for instance) promotions dealt out via text messages. [5] 

This section of our report concentrated on the various issues and threats that revolve around spammers and spam SMSs. After carrying out our research and encountering the information, regarding spam SMSs, that we have shared above, we have decided to develop a spam SMS detection mobile application to contribute to the solution of such a significant problem in the telecommunication world.  

## 2.b. Algorithms and Methodologies used in Previous Work 

Now that we have covered what spam SMS detection is and why it is necessary, we have come to the section of our report in which we will talk about the algorithms and methodologies used in the previous work for spam SMS detection, that we have encountered throughout the course of our research. The algorithms and methodologies that we will concentrate on are text preprocessing text preprocessing, Tokenization, feature extraction (Bag of Words), Support Vector Machine (SVM), Naive Bayes, Convolutional Neural Network, Logistic Regression, Random Forest.  

Before mentioning the algorithms and methodologies, we would like to briefly talk about text preprocessing and feature extraction. Text preprocessing is basically getting the text ready for placing it into the machine learning algorithms and methodologies as input. Since we will be working with text messages (SMSs), our data is composed of text and text only. Getting rid of non-alphabetic characters and transforming all characters into lowercase are two examples of text preprocessing.  

On the other hand, we can define feature extraction as representing documents as numerical vectors with the same size. Some features that can be utilized are nouns, adjectives, verbs, stop words, one letter words, etc… [7] For feature extraction, we plan on using the Bag of Words method. Bag of Words is a way of modeling text documents, in order to make them compatible with machine learning techniques. Text documents are often messy, as opposed to how machine learning techniques would prefer them to be. Well defined inputs and outputs of fixed length are what we need, to work with machine learning algorithms. [23] This is possible with feature extraction or feature encoding, as mentioned above. A Bag of Words representation shows the occurrence of individual words in a given text document. It involves two main aspects. These are: A vocabulary that includes known words and a certain measure of the presence of these known words. Once these aspects are satisfied, documents are transformed into vectors, as is necessary for feature extraction. [24] 

In cooperation with the Bag of Words method, we will need to perform tokenization. Tokenization can be defined as: Dividing a given textual data into meaningful pieces called “tokens” in order for them to be processed via machine learning algorithms and techniques. Tokens are grouped into types according to their sequence of characters. [8] Below, Figure 1 shows an example for tokenization in Python. As mentioned above, textual data needs to be preprocessed before being used as input for machine learning algorithms and techniques. After preprocessing, this data needs to be tokenized and converted into numerical vectors of equal sizes. Thus, we too will apply these techniques to our data before utilizing the algorithms and methodologies that we will describe below. 

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/tokenization.jpg)

Figure 1: An example of tokenization in Python. [9]

We will begin with Support Vector Machine (SVM). SVM is known as a “linear classifier” in which a training set is gathered from the data set. SVM attempts to find a hyper plane that acts as a classifying boundary that separates the training set into two different classes. The data points (in both classes) which are located as close as possible to the hyper plane are known as “support vectors”. With SVM, comes a term known as a “margin”. The margin is the distance between the support vectors. The preferred hyper plane is one that produces the greatest margin. [6] A graphical representation for Support Vector Machine (SVM): 

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/svm.jpg)

Figure 2: A graphical representation of Support Vector Machine where the dashed lines represent the support vectors and the main diagonal represents the hyper plane. [6] 

A few advantages of using the Support Vector Machine Algorithm are: 

* The use of support vectors enables for a more efficient use of the memory. 
* There are various kernel functions that can be used to form the hyperplace. This provides flexibility. [17] 
* The major advantage is that SVM transforms the classification problem into a quadratic optimization problem. This way, the number of processes in the machine learning phase can be decremented. As a result, faster solutions can be produced in comparison to other techniques and algorithms. [18] 

The next algorithm that we examined during our research was the Naïve Bayes algorithm. Naïve Bayes is a probabilistic classifier that works independent assumptions. It is based on the Bayes theorem and treats each word in a given SMS independently. The frequency of the words in the training set must be counted and these occurring words are treated independent from each other. Basically speaking, the algorithm depends on the presence or absence of words to mark a certain SMS as either spam or legitimate. Above, we mentioned the term feature extraction in which we are going to find features of the tokens that we acquire after the tokenization process. The Naïve Bayes algorithm assumes that all features are independent, just like the words themselves. Factors that make the Naive Bayes algorithm appealing are: 

* The independence of words in a given textual data. 
* Locations of words are not dependent on one another. 
* The assumption of the independence of the features of data elements with respect to each other (this is what makes the algorithm “naive”. 
* Works cooperatively with the Bag of Words method. 
* Easy to train. 
* Has a fast way of classifying data objects.[11] 

Below, Figure 3 shows an implementation of the Naive Bayes algorithm: 

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/naive_bayes.jpg)

Figure 3: An implementation of the Naive Bayes algorithm in Python. [14] 

As a third algorithm, we came upon Convolutional Neural Network (CNN). CNN is known as a deep learning classifier. We previously talked about the need for feature extraction when using machine learning algorithms. These algorithms depend on manual feature extraction, which so naturally depends on previous domain knowledge. Deep learning enables for a classifier that does not need manual feature extraction because it automatically identifies the hidden features from the data set. [7] 

The algorithm works in three phases, these being: word matrix formation, hidden feature identification and classification.  Below, we have shared Figure 4, which shows the Word matrix formation for the Convolutional Neural Network algorithm.  

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/cnn.jpg)

Figure 4: The word matrix formation phase of a CNN based sentence classification with semantic features using word clustering. [13] 

After this phase, the newly formed word matrices are used to identify the hidden features of the data set. Once the features are extracted, the Convolutional Neural Network algorithm will be able to classify the data objects into the previously defined classes. [12] 

If we have to mention a few advantages of using the Convolutional Neural Network, we could say that: 

* CNNs have the ability to capture and learn features at various levels, just like the human brain. 
* In terms of memory and complexity, CNNs are more efficient when compared to NNs (Neural Networks), because they enable weight sharing. 
* As mentioned above, CNNs are significantly successful feature extractors. Thus, they provide the benefit of not having to manually extract features from the data. Instead, 
hidden features of the data set are automatically identified. [10] 

One other algorithm that we encountered was the Logistic Regression algorithm. Logistic regression, like the Naive Bayes algorithm, is also a machine learning algorithm. It provides an analysis based on prediction and is used for classification purposes (in our case, text classification). Like Naive Bayes, Logistic Regression is also based on probabalitity, thus making it a probabilistic classifier.  

Logistic Regression shows similarity to Linear Regression but utilizes a much more complex cost function, called the sigmoid function (also known as the logistic function). The cost function is necessary because it represents an objective of optimization. The minimization of the cost function enables for the formation of a model with minimum error. To minimize the cost value, Gradient Descent is used. Due to the hypothesis of Logistic Regression, the cost function is limited between 0 and 1. Just as in other machine learning algorithms, the sigmoid function in Logistic Regression maps a given prediction to a probability value between 0 and 1. Thus, we obtain a probabilistic classifier that takes inputs that are previously passed through a prediction function and returns probability score between 0 and 1 as an output. Below, Figure 5 shows a graphical representation of the sigmoid function used in the Logistic Regression algorithm. [15] 

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/sigmoid.jpg)

Figure 5: A graphical representation of the sigmoid function. [15] 

Before moving on, we would like to mention a few advantages of using the Logistic Regression algorithm. These are:  

* It is robust in the sense that independent variables do not have to be normally distributed. 
* It has the ability to handle nonlinear cases. 
* It provides a maximum likelihood estimation by transforming dependent variables into logit variables (with respect to the independent variables). [16] 

The final algorithm that we concentrated on was the Random Forest algorithm. Just like the name states, the algorithm produces a wide range of decision trees that form a “random forest”. Each decision tree in the forest gives a slightly different prediction than the other trees. By combining all of the predictions that have been acquired from the decision trees in the forest, the algorithm enables for a significant improvement in the final overall prediction. To put it more simply, the combination of many decision trees produces a better result than relying on just one tree. To mention some advantages of the Random Forest Algorithm, we can say: [19] 

* The Random Forest algorithm relieves us of the overfitting problem that is very common in decision trees. [20] 
* It is robust to outliers and uses binning to handle them. 
* When compared to regular decision trees, the Random Forest Algorithm is faster to train. Additionally, prediction speed is also faster than decision trees, given that we are able to save previously generated trees for later use in the future. [21] 

A graphical representation for the Random Forest algorithm is given below in Figure 6:

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/random_forest.jpg)

Figure 6: The graphical representation of the application of the Random Forest algorithm for classification and regression purposes. [22] 

In this section of our report, we aimed to give a thorough explanation of our research on the algorithms and methodologies used in the previous work done on spam SMS detection. After examining the various algorithms and techniques, we were able to gain an insight on how other researchers and project teams approached the topic of spam SMS detection and filtration. We concentrated on the working principles and implementations of these algorithms and methodologies and had a chance to compare and contrast between them. At the end of our research, we were able to come up with an idea as to how we are going to approach the topic and carry on with our project. We will talk about the results we acquired and the algorithm we decided on using, in the next (Results of our Research) section of our report. 

## 2.c. Language and Dataset

Our spam SMS detection mobile application will be developed for the English language. There are two reasons behind our choice of English. These are:

* We would like to appeal to the widest range of users possible. Given that English is the lingua franca of our modern day, basing our application on the English language will allow us to gain the maximum number of users.
* Datasets that contain ham-spam (a “ham” SMS refers to any SMS that is legitimate) SMSs are most commonly encountered for the English language. Altough datasets for other languages are also present, they are not as detailed as those in English. Once again, this encourages us to develop our application for the English language. 

As our dataset, we will be using the SMS Spam Collection Dataset from the UCI Machine Learning Repository. [26]

## 2.d. Results of our Research 

With our research coming to an end, we were finally able to decide on which machine learning algorithm suited the work area of spam SMS detection the best. While making our decision, we also gave a great deal of importance to the compatibility of the algorithm of our choice, with the feature extraction model (Bag of Words Model) that we have already decided on utilizing. With that said, we concluded that we will carry on with our project with the Naïve Bayes classifier. Below is a figure that shows a comparison between the accuracies of Naïve 
Bayes, Random Forest and Logistic Regression in means of SMS spam detection and filtration (all of which, we included in our report):  

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/comparison.jpg)

Figure 7: A comparison of the accuracies of Naive Bayes, Random Forest and Logistic Regression algorithms in terms of SMS spam detection. [25] 

As can be seen in Figure 7, the accuracies of the three algorithms are analyzed in two cases: one in which only the information gain matrices are considered, and the other in which both the information gain matrices and the message lengths are taken into account. In both cases, the accuracy of the Naïve Bayes algorithm surpasses the accuracies of the Random Forest and the Logistic Regression algorithms. 

Aside from the accuracy advantage of the Naïve Bayes algorithm (which is, of course, a significant determinant), the cooperation of the Naïve Bayes algorithm with the Bag of Words feature extraction model also acts as a deciding factor behind our choice of this particular algorithm. The figure below shows the cooperation of the Naïve Bayes algorithm with the Bag of Words, Bigram and Word2Vec feature extraction models.  

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/comparison2.jpg)

Figure 8: A comparison of the cooperation of the Naive Bayes algorithm with the Bag of Words, 
Bigram and Word2Vec models in terms of accuracy and F1-score. [6] 

Bigram and Word2Vec are two other feature extraction models. However, they are shown here merely for comparison purposes. As can be seen in Figure 8, the Naïve Bayes algorithm’s cooperation with the Bag of Words feature extraction model is better in means of accuracy and F1-score in comparison to the Bigram and Word2Vec models. 

In addition to its compatibility to the Bag of Words method and the fact that it surpasses the other machine learning algorithms in terms of accuracy, the Naïve Bayes algorithm provides various other advantages that we have covered in the previous sections of our report.  

With these said, we have formed a data classification model for our spam SMS detection mobile application, which we will go through step by step. Our model includes text preprocessing, text tokenization, feature extraction/vectorization and training/testing the Naive Bayes machine learning classifier. We will take a proportion of 70:30 for the training:testing phase. To better represent our classification model, we have created a graphical representation of it. This graphical representation is given below:

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Spam-SMS-Detection/blob/master/img/text_classification_model.jpg)

Figure 9: A graphical representation of our text classification model.

# 3. Conclusion

In this report, we attempted to define the concept of spam SMS detection, as well as explain the necessity towards such a topic. After conducting our research on the previous work based on spam SMS detection, we were able to gather significant information regarding the algorithms and methodologies that other researchers and project teams put to use in their different approaches to the subject. This information that we gathered enabled us to compare and contrast between various techniques and create our own approach to the work area of spam SMS detection. We included all of our thought steps in this report and formed the basis for our spam SMS detection mobile application. 

To conclude, we would like to restate the importance of spam SMS detection for the telecommunication world in the modern day. With the extensive use of text messaging, mobile phone users are constantly face to face with the threats imposed onto them by spammers, who are on the quest to confiscate their personal/confidential information. In addition to them imposing threats, spam SMSs are simply a waste of time and result in SMS inboxes that are irrelevant with respect to the interests of mobile phone users. With these said, we would like to sum up our report by emphasizing on our goal, which is: to develop a spam SMS detection mobile application for the iOS and Android mobile operating systems, that will provide the users a much more convenient text messaging service that is user-friendly, safe, tidy and relative to their needs and interests.  

# 4. References 

**[1]** Nagwani, N. K., & Sharaff, A. (2017). SMS spam filtering and thread identification using bi-level text classification and clustering techniques. Journal of Information Science, 43(1), 75–87. 

**[2]** D. Delvia Arifin, Shaufiah and M. A. Bijaksana, "Enhancing spam detection on mobile phone Short Message Service (SMS) performance using FP-growth and Naive Bayes Classifier," 2016 IEEE Asia Pacific Conference on Wireless and Mobile (APWiMob), Bandung, 2016, pp. 80-84. 

**[3]** Bakliwal, Aditya & Agarwal, Shubhangi & Mehndiratta, Pulkit. (2018). A Comparative Study of Spam SMS Detection Using Machine Learning Classifiers. 1-7.
 
**[4]** M. Jameel, Noor. (2018). SMS spam detection using association rule mining based on sms structural features. Journal of Theoretical and Applied Information Technology. 96.  

**[5]** Kaya, Yilmaz. (2018). Spam SMS’lerin filtrelenmesinde yeni bir yaklaşım: Motif örüntüler. 
Gazi Üniversitesi Fen Bilimleri Dergisi Part C: Tasarım ve Teknoloji. 6. 436-450. 

**[6]**	Bäckman, D. (2019). EVALUATION OF MACHINE LEARNING ALGORITHMS FOR SMS SPAM FILTERING (Dissertation). 

**[7]**	Pradeep Kumar Roy, Jyoti Prakash Singh, Snehasish Banerjee. (2019). Deep learning to filter SMS Spam. Future Generation Computer Systems. Volume 102. Pages 524-533. 

**[8]**	Akshay Divakar, Sitaraa Krishnakumar. (2019). SMS Spam Detection using Tokenization and Feature Engineering. International Journal of Recent Technology and Engineering (IJRTE). 
Volume-8 Issue-3. Pages 6805-6807. 

**[9]**	Tokenize Words and Sentences with NLTK. [Online].                                           
Available: https://www.guru99.com/tokenize-words-sentences-nltk.html. 

**[10]** Sable, M.S., & Kalavadekar, P.N. (2016). SMS Classification Based on Naïve Bayes Classifier and Semi-supervised Learning.
 
**[11]** Ham or Spam? SMS Text Classification with Machine Learning. [Online].        
Available: https://towardsdatascience.com/sms-text-classification-a51defc2361c. 

**[12]** Popovac, Milivoje & Karanovic, Mirjana & Sladojevic, Srdjan & Arsenovic, Marko & Anderla, Andras. (2018). Convolutional Neural Network Based SMS Spam Detection. 1-4. 

**[13]** Kim, Hwa-Yeon & Lee, Jinsu & Yeo, Na & Astrid, Marcella & Lee, Seung-Ik & Kim, Young-Kil. (2018). CNN based Sentence Classification with Semantic Features using Word Clustering. 484-488. 

**[14]** Implementing a Multinomial Naive Bayes Classifier from Scratch with Python. [Online]. Available: https://medium.com/@johnm.kovachi/implementing-a-multinomial-naive-bayesclassifier-from-scratch-with-python-e70de6a3b92e. 

**[15]** Introduction to Logistic Regression. [Online].                                                      
Available: https://towardsdatascience.com/introduction-to-logistic-regression-66248243c148. 

**[16]** Logistic regression – introduction and advantages. [Online].                               Available: https://www.oreilly.com/library/view/statistics-formachine/9781788295758/a56cd46a-b5db-44a8-962e-c0528f07bb9b.xhtml. 

**[17]** Makine Öğrenimi Bölüm-4 (Destek Vektör Makineleri). [Online].                      Available: https://medium.com/@k.ulgen90/makine-%C3%B6%C4%9Frenimib%C3%B6l%C3%BCm-4-destek-vekt%C3%B6r-makineleri-2f8010824054.     

**[18]** Abdalla, Sevgi & Erdoğmuş, Şenol. (2014). Destek Vektör Makineleriyle Sınıflandırma Problemlerinin Çözümü için Çekirdek Fonksiyonu Seçimi. Eskişehir Osmangazi Üniversitesi İktisadi İdari Bilimler Fakültesi Dergisi. 9. 175-198. 

**[19]** Jain, Gauri. (2017). Spam Detection on Social Media Text. INTERNATIONAL JOURNAL OF COMPUTER SCIENCES AND ENGINEERING. 5. 

**[20]** P. Sethi, V. Bhandari and B. Kohli, "SMS spam detection and comparison of various machine learning algorithms," 2017 International Conference on Computing and Communication Technologies for Smart Nation (IC3TSN), Gurgaon, 2017, pp. 28-31. 

**[21]** Why Random Forest is My Favorite Machine Learning Model. [Online].           Available: https://towardsdatascience.com/why-random-forest-is-my-favorite-machinelearning-model-b97651fa3706. 

**[22]** Verikas, Antanas & Vaiciukynas, Evaldas & Gelzinis, Adas & Parker, James & Olsson, 
M. Charlotte. (2016). Electromyographic Patterns during Golf Swing: Activation Sequence Profiling and Prediction of Shot Effectiveness. Sensors. 16. 592. 

**[23]** Nazirova, S. (2011). Survey on Spam Filtering Techniques. Communications and Network, 3, 153-160. 

**[24]** A Gentle Introduction to the Bag-of-Words Model. [Online].                              
Available: https://machinelearningmastery.com/gentle-introduction-bag-words-model/. 

**[25]** P. Sethi, V. Bhandari and B. Kohli, "SMS spam detection and comparison of various machine learning algorithms," 2017 International Conference on Computing and Communication Technologies for Smart Nation (IC3TSN), Gurgaon, 2017, pp. 28-31. 

**[26]** SMS Spam Collection Data Set. [Online].                                                                 Available: https://archive.ics.uci.edu/ml/datasets/sms+spam+collection.

