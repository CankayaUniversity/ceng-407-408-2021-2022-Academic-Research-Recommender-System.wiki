## **Sofware Design Document**
> ## **Academic Research Recommender System**
>> ### **HYPERCORRECT**
>>> #### **Anıl Mithatcan AKBAŞ - 201811001**
>>> #### **Başak ÇAVUŞDAĞ - 201711014**
>>> #### **Berkan Taha ÖZDEMİR - 201811402**
>>> #### **Ceren AKKUŞ - 201711401**
#### Date: 30/12/2021

***

## **CONTENTS**
**1. Introduction**	
> #### **1.1 Purpose of This Document**
> #### **1.2 Overview**
> #### **1.3 Definitions and Acronyms**
**2. System Overview**
	
**3. System Design**
> #### **3.1 Architectural Design**
> #### **3.2 Decomposition Design**
>> #### **3.2.1 Login Class**
>> #### **3.2.2 Non-member Class**
>> #### **3.2.3 Member Class**
>> #### **3.2.4 Editing Class**
>> #### **3.2.5 Admin Class**
>> #### **3.2.6 Hypercorrect Class**	
**4. User Interface Design**	
> #### **4.1 Home Page User Interface**
> #### **4.2 Sign Up User Interface**	
> #### **4.3 Login User Interface**	
> #### **4.4 Profile User Interface**
> #### **4.5 Home Page with Filters User Interface**
> #### **4.6 Searching User Interface**
> #### **4.7 Paper Detail User Interface**
> #### **4.8 My Favorites User Interface**
> #### **4.9 Papers You May Like User Interface**
**5. Requirements Matrix**

**REFERENCES**
***
## **1.	Introduction**
### **1.1 Purpose of This Document**
The purpose of this paper is to detail the features and criteria of the "Hypercorrect". It will also provide a sample program interface, which will give you an idea of how the result will look. Furthermore, the steps that will be followed during the implementation will be thoroughly discussed. As a result, the reader of this SDD report will at least have a general understanding of the project.
### **1.2 Overview**
Below is a list of the remaining sections and their contents.


The System Overview section explains the overall structure of the system as well as generic requirements.

Architectural Design is the third section, and it outlines the project development process. It also includes the system's class diagram and activity diagram, as well as the simulation's architectural design, which details actors, exceptions, basic sequences, priorities, pre-conditions, and post-conditions. In this part, a block diagram of the system is exhibited and discussed, which is developed according to the use cases in the SRS paper.

The fourth section is on the environment. We've displayed example frames of environment from the prototype and detailed the situation in this part.

The fifth section focuses on demonstrating the link between requirements and other artifacts.
### **1.3 Definitions and Acronyms**

<br>

|Abbreviation/Acronym | Definition|
|---------------------|-----------|
|PR                   |Paper recommendation aims to recommend new articles or classical articles that match researchers' interests.|
|API                  |An Application Programming Interface is a set of definitions created for a software to use its functions defined in another software. API; It can be used for web application, operating system, database, hardware or software library.|
|BERT                 |Bidirectional Encoder Representations from Transformers (BERT) is a transformer-based machine learning technique for natural language processing (NLP) pre-training developed by Google.|
|RS                   |A recommender system or a recommendation system is a subclass of information filtering system that seeks to predict the “rating” or “preference” a user would give to an item.|
|HTML                  |The HyperText Markup Language (HTML) is the standard markup language for documents designed to be displayed in a web browser. It can be assisted by technologies such as CSS and JavaScript.|
|CSS                   |Cascading Style Sheets (CSS) is a style sheet language used for describing the presentation of a document written in a markup language such as HTML.|
|SQL                  |Structured Query Language (SQL) is a standardized programming language that’s used to manage relational databases and perform various operations on the data in them.|
|UC                 |Use Case (UC) is a software and system engineering term that describes how a user uses a system to accomplish a particular goal. A use case acts as a software modeling technique that defines the features to be implemented and the resolution of any errors that may be encountered.|
|UML                |The Unified Modeling Language (UML) is a general-purpose, developmental, modeling language in the field of software engineering that is intended to provide a standard way to visualize the design of a system.|

###### _Table 1: Definitions and Acronyms_

<br>

## **2.	System Overview**

The system's overall design is based on both functional and non-functional criteria.

We examined best practices and valuable use cases in the functional requirements section and implemented them throughout the project. Then, within the framework of the primary structure and principles we defined in this part, we built the necessary diagrams for the project.

To keep running, our system relies on backend and frontend programs and structures. Python will be used to gather and preprocess data and machine learning tasks. HTML, CSS, JavaScript and React will be used for the front-end part. Java and Spring Boot Framework will be used for the back end. Postgres will be used for data storage. While pretrained BERT model will be used to express the texts as vectors, cosine similarity metric will be used to compare texts with each other.

<br>

## **3.	System Design**
### **3.1 Architectural Design**

Client-server architecture is appropriate for our system because it is a web-based solution.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Architectural_design.png" align="center" height="350" width="850"></a>
###### _Figure 1: Architectural Design_
<br>

****Web Server:**** The web server's primary goal is to store, process, and distribute web pages to users, as well as to display website content. The Hypertext Transfer Protocol (HTTP) is used for this intercommunication.

****Application Server:**** A server that hosts apps and is used to execute web applications and process data supplied from another server is known as an application server.

****Database Server:**** The data or backend layer of a web application is the database server, which handles system data and transports data to and from the system database.

<br>

### **3.2 Decomposition Design**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Activity_diagram.png" align="center" height="750" width="750"></a>
###### _Figure 2: Activity Diagram_

<br>
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Class_diagram.png" align="center" height="500" width="800"></a>
###### _Figure 3: Class Diagram_
<br>

#### **3.2.1 Login Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/login_class.png" align="center" height="100" width="150"></a>
###### _Figure 4: Login Class_

#### **3.2.1.1 Functions**

• **isSuccessful:** This function is called when a user attempts to log in but the system only allows registered users to do so.

• **LoginToSystem:** This function is called when a user wants to log in. This function calls isSuccesful and mailApproved if all of them is true user can log in to the system.

<br>

#### **3.2.2 Non-member Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/non-member_class.png" align="center" height="150" width="200"></a>
###### _Figure 5: Non-member Class_

#### **3.2.2.1 Functions**
• **signUp:** This function is called when a non-member hits “Sign Up” button in the “Sign Up” page.

• **browseTrending:** This function is called when a non-member hits “Home Page” button.

• **viewPDF:** This function is called when a non-member hits “View PDF” button.

• **viewGitHubLinks:** This function is called when a non-member hits “GitHub” button.

• **filterPapers:** This function is called when a non-member searches by applying filter. 

<br>

#### **3.2.3 Member Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/member_class.png" align="center" height="250" width="200"></a>
###### _Figure 6: Member Class_

#### **3.2.3.1 Fields**
• **userID:** This is an integer value that is unique for every user. This id is chosen by the system.

• **userName:** This is the name of the user.

• **mailAddress:** This is e-mail of the user. Every user must have unique e-mails.

• **password:** Every user has his/her own password that is selected by him/her.

• **role:** This is the role of user. (Admin, member)

• **paperNumber:** This is the filter of user for recommendation. It represents how many papers should be recommended on a page.

• **similarityRate:** This is the filter of user for recommendation. It represents the similarity ratio between papers and user interests.

#### **3.2.3.2 Functions**
• **viewPDF:** This function is called when a non-member hits “View PDF” button.

• **browseTrending:** This function is called when a member hits “Home Page” button.

• **viewGitHubLinks:** This function is called when a member hits “GitHub” button.

• **filterPapers:** This function is called when a member searches by applying filter. 

• **showInterestingPapers:** This function is called when a member hits “Papers You May Like” button.

• **receiveEmail:** This function is called when a new paper is found that might be of interest to the member.

<br>

#### **3.2.4 Editing Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/editing_class.png" align="center" height="150" width="200"></a>
###### _Figure 7: Editing Class_

#### **3.2.4.1 Functions**
• **changePassword:** This function is called when a user hits “Change Password” button.

• **changeEmail:** This function is called when a user hits “Change E-mail” button.

• **changeName:** This function is called when a user hits “Change Name” button.

• **changeNumberOfPaper:** This function is called when a user changes her/his Paper Number filter.

• **changeSimilarityRate:** This function is called when a user changes her/his Similarity Rate filter.

<br>

#### **3.2.5 Admin Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/admin_class.png" align="center" height="100" width="200"></a>
###### _Figure 8: Admin Class_

#### **3.2.5.1 Functions**
• **editSettings:** This function is called when admin changes the site settings.

<br>

#### **3.2.6 Hypercorrect Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/hypercorrect_class.png" align="center" height="400" width="500"></a>
###### _Figure 9: Hypercorrect Class_

#### **3.2.6.1 Fields**
• **userID:** This is an integer value that is unique for every user. This id is chosen by the system.

• **userName:** This is the name of the user.

• **mailAddress:** This is e-mail of the user. Every user must have unique e-mails.

• **password:** Every user has his/her own password that is selected by him/her.

• **role:** This is the role of user. (Admin, member)

• **paperNumber:** This is the filter of user for recommendation. It represents how many papers should be recommended on a page.

• **similarityRate:** This is the filter of user for recommendation. It represents the similarity ratio between papers and user interests.

#### **3.2.6.2 Functions**
• **addRegister:** This function is called when user hits “Sign Up” button in Sign Up Page.

• **Register:** This function is called when user hits the “Sign Up” button and fill out the form in the Sign-Up Page. 

• **similarityRateInfo:** This function is called when user apply similarity rate filter.

• **setNumberOfRecommendedPaper:** This function is called when user apply paper number filter.

• **favoritedPapers:** This function is called when user add a paper to her/his favorites.

• **searchPapers:** This function is called when a user hits the “Search” button in the Home Page.

• **addPaper:** This function is not accessible by system users. This function is used by an auxiliary system that adds papers to be stored in the system.

• **getMemberInfo:** This function is called when a non-member fill out the form in the “Sign Up” page and become a member.

• **setVote:** This function is called when a member votes a paper.

• **getAverageVote:** This function is called in order to get average stars of the paper.

<br>

## **4.	User Interface Design**
### **4.1 Home Page User Interface**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Home_Page.png" align="center" height="500" width="700"></a>
###### _Figure 10: Home Page User Interface_
<br>

### **4.2 Sign Up User Interface**

Sign up interface of the system has three attributes in terms of name, e-mail, and password.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Sign_Up.png" align="center" height="500" width="700"></a>
###### _Figure 11: Sign Up User Interface_
<br>

### **4.3 Login User Interface**

Login interface of the system has two attributes in terms of e-mail and password.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Login.png" align="center" height="500" width="700"></a>
###### _Figure 12: Login User Interface_
<br>

### **4.4 Profile User Interface**

User can change her/his information and filters.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Profile_Page.png" align="center" height="500" width="700"></a>
###### _Figure 13: Profile User Interface_
<br>

### **4.5 Home Page with Filters User Interface**

User can apply some filters on the home page.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Home_Page_with_Filters.png" align="center" height="500" width="700"></a>
###### _Figure 14: Home Page with Filters User Interface_
<br>

### **4.6 Searching User Interface**

This page shows recommended papers based on the user’s filters and searched words on the home page.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Searching_Page.png" align="center" height="500" width="700"></a>
###### _Figure 15: Searching User Interface_
<br>

### **4.7 Paper Detail User Interface**

This page shows detail about the paper that the user clicked.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Paper_Detail_Page.png" align="center" height="800" width="700"></a>
###### _Figure 16: Paper Detail User Interface_
<br>

### **4.8 My Favorites User Interface**

This page shows the papers that the user has favorited.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/My_Favorites.png" align="center" height="500" width="700"></a>
###### _Figure 17: My Favorites User Interface_
<br>

### **4.9 Papers You May Like User Interface**

On this page, the papers that the user may like are displayed according to the filters applied by the user.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Papers_You_May_Like.png" align="center" height="500" width="700"></a>
###### _Figure 18: Papers You May Like User Interface_
<br>

## **5.	Requirements Matrix**

|ID|Ass. ID|Requirements Description|Business Need Justification|Functional Requirement / Use Case|Priority|Test Case|
|--|-------|------------------------|---------------------------|---------------------------------|--------|---------|
|1|1.1|	Sign Up Module	|Clients require a method to access protected content.|	Sign Up to the System|High|UC-001|
|1|1.2|	Login Module	|Clients require a method to access protected content.|	Login|High|UC-002|
|1|1.3|	Logout Module	|We must log out users for security reasons.|	Logout|High|UC-012|
|2|2.1|	Notification Module	|To inform users, client need a notification system.|Receive E-mail|High|UC-009|
|3|3.1|	Edit Module	|Users can edit their profile.|	Edit Profile|High|UC-003|
|4|4.1|	Voting Module	|Users can vote the papers.	|Vote the Papers|Medium|UC-004|
|5|5.1|	Favorite Module	|Users can add papers the favorites.	|Add to Favorites|Medium|UC-005|
|6|6.1|	Filter Operation	|Users can filter the papers.	|Filter the Papers|High|UC-006|
|6|6.2|	Filter Operation	|Users can set the similarity rate for recommendation.|	Set the Similarity Rate|High|UC-010|
|6|6.3|	Filter Operation	|Users can set the number of papers for recommendation.|Set the Number of Papers|High|UC-011|
|7|7.1|	Showing Operation	|Users can see the code that related with paper.	|Show the Code|High|UC-007|
|7|7.2|	Showing Operation	|Users can see the PDF of paper.	|View PDF|High|UC-008|

###### _Table 2: Requirements Matrix_
<br>

## **REFERENCES**

**[1]** “Unified Modeling Language (UML) | Activity Diagrams”, [Online]. Available: [https://www.geeksforgeeks.org/unified-modeling-language-uml-activity-diagrams/#:~:text=An%20activity%20diagram%20is%20a,the%20activity%20is%20being%20executed.](https://www.geeksforgeeks.org/unified-modeling-language-uml-activity-diagrams/#:~:text=An%20activity%20diagram%20is%20a,the%20activity%20is%20being%20executed.)

**[2]** “UML Class Diagram Tutorial”, [Online]. Available:  
[https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/)

**[3]** “IEEE Standard for Information Technology-Systems Design-Software Design Descriptions”, [Online]. Available: 
[http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf](http://cengproject.cankaya.edu.tr/wp-content/uploads/sites/10/2017/12/SDD-ieee-1016-2009.pdf)

**[4]** “Diagram Draw Tool”, [Online]. Available: [https://app.diagrams.net/](https://app.diagrams.net/)
