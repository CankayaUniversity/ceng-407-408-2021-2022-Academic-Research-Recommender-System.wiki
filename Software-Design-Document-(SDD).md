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

|Abbreviation/Acronym | Definition|
|---------------------|-----------|
|PR                   |Paper recommendation aims to recommend new articles or classical articles that match researchers' interests.|
|API                  |An Application Programming Interface is a set of definitions created for a software to use its functions defined in another software. API; It can be used for web application, operating system, database, hardware or software library.|
|Java                   |Java is an open-source, object-oriented, ground-independent, high-throughput, multi-functional, high-level, step-by-step language.|
|JavaScript                   |JavaScript is a dynamic programming language that is widely used in web browsers.|
|React                   |React is an open-source JavaScript library for creating user interfaces.|
|BERT                 |Bidirectional Encoder Representations from Transformers (BERT) is a transformer-based machine learning technique for natural language processing (NLP) pre-training developed by Google.|
|Postgres                   |PostgreSQL or Postgres is a free and open source, SQL supported relational database management system.|
|HTML                  |The HyperText Markup Language (HTML) is the standard markup language for documents designed to be displayed in a web browser. It can be assisted by technologies such as CSS and JavaScript.|
|CSS                   |Cascading Style Sheets (CSS) is a style sheet language used for describing the presentation of a document written in a markup language such as HTML.|
|Spring Framework                   |The Spring Framework is an application framework and inversion of control container for the Java platform.|
|Python                   |Python is interpreted high-level general-purpose programming language.|
|UC                 |Use-case|

###### _Table 1: Definitions and Acronyms_

## **2.	System Overview**

The system's overall design is based on both functional and non-functional criteria.

We examined best practices and valuable use cases in the functional requirements section and implemented them throughout the project. Then, within the framework of the primary structure and principles we defined in this part, we built the necessary diagrams for the project.

To keep running, our system relies on various backend and frontend programs and structures. Python will be to gather and preprocess data. HTML, CSS, JavaScript and React will be used for the front-end part. Java and Spring Boot Framework will be used for the back end. Also, for recommendation system, Python will be used. The pretrained BERT model will be used to express the texts as vectors. Postgres will be used for data storage. Cosine similarity metric will be used to compare texts with each other.

## **3.	System Design**
### **3.1 Architectural Design**

Client-server architecture is appropriate for our system because it is a web-based solution.

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Architectural_design.png" align="center" height="350" width="850"></a>
###### _Figure 1: Architectural Design_
<br>

****Web Server:**** The web server's primary goal is to store, process, and distribute web pages to users, as well as to display website content. The Hypertext Transfer Protocol (HTTP) is used for this intercommunication.

****Application Server:**** A server that hosts apps and is used to execute web applications and process data supplied from another server is known as an application server.

****Database Server:**** The data or backend layer of a web application is the database server, which handles system data and transports data to and from the system database.

### **3.1 Decomposition Design**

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

##### **3.2.1.1 Functions**
• **isRegistered:** When a user clicks the register button on the registration page, this function is invoked.

• **isSuccessful:** This function is called when a user attempts to log in but the system only allows registered users to do so.

• **LoginToSystem:** This function is called when a user wants to log in. This function calls isRegistered, mailApproved, isSuccesful if all of them is true user can log in to the system.

#### **3.2.2 Non-member Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/non-member_class.png" align="center" height="150" width="200"></a>
###### _Figure 5: Non-member Class_

##### **3.2.2.1 Functions**
• **signUp:** This function is called when a non-member hits “Sign Up” button in the “Sign Up” page.

• **browseTrending:** This function is called when a non-member hits “Home Page” button.

• **viewPDF:** This function is called when a non-member hits “View PDF” button.

• **viewGitHubLinks:** This function is called when a non-member hits “GitHub” button.

• **filterPapers:** This function is called when a non-member searches by applying filter. 

#### **3.2.3 Member Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/member_class.png" align="center" height="250" width="200"></a>
###### _Figure 6: Member Class_

##### **3.2.3.1 Fields**
• **userID:** This is an integer value that is unique for every user. This id is chosen by the system.

• **userName:** This is the name of the user.

• **mailAddress:** This is e-mail of the user. Every user must have unique e-mails.

• **password:** Every user has his/her own password that is selected by him/her.

• **role:** This is the role of user. (Admin, member)

• **paperNumber:** This is the filter of user for recommendation. It represents how many papers should be recommended on a page.

• **similarityRate:** This is the filter of user for recommendation. It represents the similarity ratio between papers and user interests.

##### **3.2.3.2 Functions**
• **viewPDF:** This function is called when a non-member hits “View PDF” button.

• **browseTrending:** This function is called when a member hits “Home Page” button.

• **viewGitHubLinks:** This function is called when a member hits “GitHub” button.

• **filterPapers:** This function is called when a member searches by applying filter. 

• **addFavorites:** This function is called when a member hits “Add to Favorites” button.

#### **3.2.4 Editing Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/editing_class.png" align="center" height="150" width="200"></a>
###### _Figure 7: Editing Class_

##### **3.2.4.1 Functions**
• **changePassword:** This function is called when a user hits “Change Password” button.

• **changeEmail:** This function is called when a user hits “Change E-mail” button.

• **changeName:** This function is called when a user hits “Change Name” button.

• **changePaperNumber:** This function is called when a user changes her/his Paper Number filter.

• **changePaperNumber:** This function is called when a user changes her/his Similarity Rate filter.

#### **3.2.5 Admin Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/admin_class.png" align="center" height="100" width="200"></a>
###### _Figure 8: Admin Class_

##### **3.2.5.1 Functions**
• **editSettings:** This function is called when admin changes the site settings.

#### **3.2.6 Hypercorrect Class**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/hypercorrect_class.png" align="center" height="400" width="500"></a>
###### _Figure 9: Hypercorrect Class_

##### **3.2.6.1 Fields**
• **userID:** This is an integer value that is unique for every user. This id is chosen by the system.

• **userName:** This is the name of the user.

• **mailAddress:** This is e-mail of the user. Every user must have unique e-mails.

• **password:** Every user has his/her own password that is selected by him/her.

• **role:** This is the role of user. (Admin, member)

• **paperNumber:** This is the filter of user for recommendation. It represents how many papers should be recommended on a page.

• **similarityRate:** This is the filter of user for recommendation. It represents the similarity ratio between papers and user interests.

##### **3.2.6.2 Functions**
• **getRegister:** This function is called when user hits “Sign Up” button in Sign Up Page.

• **setRegister:** This function is called when user hits the “Sign Up” button and fill out the form in the Sign-Up Page. 

• **similarityRateInfo:** This function is called when user apply similarity rate filter.

• **paperNumberInfo:** This function is called when user apply paper number filter.

• **favoritedPapers:** This function is called when user add a paper to her/his favorites.

• **getPapers:** This function is called when a user hits the “Search” button in the Home Page.

• **papersInfo:** This function is called when a new paper is added to the database.

• **memberInfo:** This function is called when a non-member fill out the form in the “Sign Up” page and approve the e-mail.

• **votingResult:** This function is called when a member votes a paper.

## **4.	User Interface Design**
### **4.1 Home Page User Interface**
