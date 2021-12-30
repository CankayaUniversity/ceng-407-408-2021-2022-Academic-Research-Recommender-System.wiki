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
**1.Introduction**	
> #### **1.1 Purpose of This Document**
> #### **1.2 Overview**
> #### **1.3 Definitions and Acronyms**
**2.System Overview**	
**3.System Design**
> #### **3.1 Architectural Design**
> #### **3.2 Decomposition Design**
>> #### **3.2.1 Login Class**
>> #### **3.2.2 Non-member Class**
>> #### **3.2.3 Member Class**
>> #### **3.2.4 Editing Class**
>> #### **3.2.5 Admin Class**
>> #### **3.2.6 Hypercorrect Class**
> #### **3.2 Detailed Description of Functional Requirements**
> #### **3.3 Non-Functional Requirements**	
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


