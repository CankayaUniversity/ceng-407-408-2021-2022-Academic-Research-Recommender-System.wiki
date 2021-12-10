## **Sofware Requirements Specification**
> ## **Academic Research Recommender System**
>> ### **HYPERCORRECT**
>>> #### **Anıl Mithatcan AKBAŞ - 201811001**
>>> #### **Başak ÇAVUŞDAĞ - 201711014**
>>> #### **Berkan Taha ÖZDEMİR - 201811402**
>>> #### **Ceren AKKUŞ - 201711401**
#### Date: 10/12/2021

***

## **CONTENTS**
**1.Introduction**	
> #### **1.1 Purpose of This Document**
> #### **1.2 Scope of This Document**
**2.General Description**	
> #### **2.1 Glossary**
> #### **2.2 User Characteristics**
> #### **2.3 Product Perspective**
> #### **2.4 Overview of Functional Requirements**
> #### **2.5 General Constraints and Assumptions**
**3.Overall Description**
> #### **3.1 Interface Requirements**
>> #### **3.1.1 Hardware Interfaces**
>> #### **3.1.2 Software Interfaces**
>> #### **3.1.3 Communication Interfaces**
>> #### **3.1.4 User Interfaces**
> #### **3.2 Detailed Description of Functional Requirements**
> #### **3.3 Non-Functional Requirements**	
**4. Analysis - UML**	
> #### **4.1 Use Case Diagram**
> #### **4.2 Use Cases**	
> #### **4.3 Functional Modeling (DFD)**	
>> #### **4.3.1 DFD Diagram**	
>> #### **4.3.2 Data Dictionary**	
**REFERENCES**
***
## **1.	Introduction**
### **1.1 Purpose of This Document**
The purpose of this document is to offer a detailed description of the system requirements as well as an overview of the project definition. In the form of diagrams, it depicts the system's restrictions as well as its characteristics. There are both user and machine interfaces. This document serves as a starting point for developing the Hypercorrects initial edition.
### **1.2 Scope of This Document**
The purpose of the “Hypercorrect” is to provide a website that helping people recommend academic paper based on user’s interests. It is able to search papers according to user’s filter. Users will be able to view current and interesting papers in line with their filters and receive e-mails. Also, users may favorite papers and vote for papers. In addition, the software requires an Internet connection to get and display data. All system data is kept in a database that may be accessed over the internet.
## **2. General Description**
### **2.1 Glossary**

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

###### _Table 1: Acronyms and Abbreviations_

### **2.2 User Characteristics**
There are three types of users that interact with the system: admin, non-member, member. Each of these three types of users has different use of the system so each of them has their own requirements.

The admin may edit site settings.

The non-members may sign up to the system. Also, the non-members may browse trending papers on the homepage and view papers by filtering them. The non-members can view the paper’s PDF and GitHub links if exist.

The member, in addition the simple filters on the homepage, s/he can see the papers that may be of interest by doing a special filtering. These filters include how many papers you want to view and interest rate similarity. The member also receives e-mail about newly published related article that may be of interest to the user. The members can vote on the papers and add them to their favorites. The members can view the paper’s PDF and GitHub links if exist.

### **2.3 Product Perspective**
**Hardware**

This website is compatible with all smartphones, tablets, and computers. To connect to the Hypercorrect, these devices must have an internet connection.

### **2.4 Overview of Functional Requirements**
**Sign Up**

_Req001_

The system shall check the necessary field whether user enter or not.

_Req002_

The system shall check whether the entered information is correct.

_Req003_

The system shall send a confirmation e-mail when the user is registering.

_Req004_

The system shall allow the user’s subscription when the mail is confirmed.

_Req005_

The system shall inform the user whether the user sign up successfully or not.

_Req006_

The system shall allocate space in the database for the user’s data.

**Login**

_Req007_

The system shall control password and email properly.

_Req008_

The system shall inform the user whether the user log in successfully or not.

**Logout**

_Req009_

The system shall inform the user whether the user log out successfully or not.

**Edit Profile**

_Req010_

The system shall allow the user to change profile information and filters.

_Req011_

The system shall inform the user whether the saving is successfully or not.

_Req012_

The system shall update the database.

**Receive Mail**

_Req013_

The system shall allow the user take e-mail about papers that may be of interest to them.

**Show the Related Papers**

_Req014_

The system shall show the related papers.

**Vote the Papers**

_Req015_

The system shall allow the members to vote the papers.

_Req016_

The system shall find the average star.

_Req017_

The system shall keep the average star in the database.

**Show the Papers You May Like**

_Req018_

The system shall show the papers that recommended by e-mail to user.

**Show the Trending Research**

_Req019_

The system shall show the trending research by recent reading.

**Filter the Papers**

_Req020_

The system shall allow the users to filter the papers.

_Req021_

The system shall show the papers by using user’s filters.

**Add to Favorites**

_Req022_

The system shall allow the members that add to favorites the papers.

_Req023_

The system shall show the papers in member’s My Favorites Page.

_Req024_

The system shall keep the favorite papers in the database.

**Show the Code**

_Req025_

The system shall redirect the GitHub link.

**View PDF**

_Req026_

The system shall redirect the paper’s PDF.

**Set the Similarity Rate**

_Req027_

The system shall allow the users to set the similarity rate for recommendation.

_Req028_

The system shall recommend papers by using similarity rate. 

_Req029_

The system shall keep the user’s similarity rate in the database.

**Set the Maximum Number of Papers**

_Req030_

The system shall allow the user to set the maximum number of papers for recommendation.

_Req031_

The system shall show the papers as many as the user wants.

_Req032_

The system shall keep the user’s number of papers setting in the database.

### **2.5 General Constraints and Assumptions**

**Constraints**

Python will be to gather and preprocess data. HTML, CSS, JavaScript and React will be used for the front-end part. Java and Spring Boot Framework will be used for the back end. Also, for recommendation system, Python will be used. The pretrained BERT model will be used to express the texts as vectors. Postgres will be used for data storage. Cosine similarity metric will be used to compare texts with each other.

**Assumptions**

The user must have at least one of the devices such as tablet, smartphone, or computer.

User’s device must have an internet connection.

User’s device must have pdf viewer software.

## **3. Overall Description**

### **3.1 Interface Requirements**
#### **3.1.1 Hardware Interfaces**

A server is required to host the website and store the data in the database. Additionally, both the devices and the server must have access to the internet.

#### **3.1.2 Software Interfaces**

Users cannot see the system's software product, which is the network software between the database and Hypercorrect.

#### **3.1.3 Communication Interfaces**

The server will be connected to the internet through the Wi-Fi or 4G. 

#### **3.1.4 User Interfaces**


