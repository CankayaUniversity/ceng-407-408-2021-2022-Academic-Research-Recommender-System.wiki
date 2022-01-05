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

<br>

## **2. General Description**
### **2.1 Glossary**

|Abbreviation/Acronym | Definition|
|---------------------|-----------|
|PR                   |Paper recommendation aims to recommend new articles or classical articles that match researchers' interests.|
|API                  |An Application Programming Interface is a set of definitions created for a software to use its functions defined in another software. API; It can be used for web application, operating system, database, hardware or software library.|
|BERT                 |Bidirectional Encoder Representations from Transformers (BERT) is a transformer-based machine learning technique for natural language processing (NLP) pre-training developed by Google.|
|RS                   |A recommender system or a recommendation system is a subclass of information filtering system that seeks to predict the “rating” or “preference” a user would give to an item.|
|HTML                  |The HyperText Markup Language (HTML) is the standard markup language for documents designed to be displayed in a web browser. It can be assisted by technologies such as CSS and JavaScript.|
|CSS                   |Cascading Style Sheets (CSS) is a style sheet language used for describing the presentation of a document written in a markup language such as HTML.|
|SQL                 |Structured Query Language (SQL) is a standardized programming language that’s used to manage relational databases and perform various operations on the data in them.|
|UC                |Use Case (UC) is a software and system engineering term that describes how a user uses a system to accomplish a particular goal. A use case acts as a software modeling technique that defines the features to be implemented and the resolution of any errors that may be encountered.|
|UML                |The Unified Modeling Language (UML) is a general-purpose, developmental, modeling language in the field of software engineering that is intended to provide a standard way to visualize the design of a system.|

###### _Table 1: Acronyms and Abbreviations_

<br>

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

<br>

## **3. Overall Description**

### **3.1 Interface Requirements**
#### **3.1.1 Hardware Interfaces**

A server is required to host the website and store the data in the database. Additionally, both the devices and the server must have access to the internet.

#### **3.1.2 Software Interfaces**

Users cannot see the system's software product, which is the network software between the database and Hypercorrect.

#### **3.1.3 Communication Interfaces**

The server will be connected to the internet through the Wi-Fi or 4G. 

#### **3.1.4 User Interfaces**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Home_Page.png" align="center" height="500" width="700"></a>
###### _Figure 1: Home Page_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Sign_Up.png" align="center" height="500" width="700"></a>
###### _Figure 2: Sign Up_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Login.png" align="center" height="500" width="700"></a>
###### _Figure 3: Login_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Profile_Page.png" align="center" height="500" width="700"></a>
###### _Figure 4: Profile Page_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Home_Page_with_Filters.png" align="center" height="500" width="700"></a>
###### _Figure 5: Home Page with Filters_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Searching_Page.png" align="center" height="500" width="700"></a>
###### _Figure 6: Searching Page_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Paper_Detail_Page.png" align="center" height="800" width="700"></a>
###### _Figure 7: Paper Detail Page_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/My_Favorites.png" align="center" height="500" width="700"></a>
###### _Figure 8: My Favorites Page_
<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/Papers_You_May_Like.png" align="center" height="500" width="700"></a>
###### _Figure 9: Papers You May Like_

<br>

### **3.2 Detailed Description of Functional Requirements**

<br>

**Sign Up**

Inside the Sign-Up page, the system sends a form containing the information required for users to sign up. This form includes e-mail and password. There are separate labels for each of this information. The user enters her/his e-mail address. In the meantime, the system checks the e-mail address from the database. If this address is not registered in the database, it goes to homepage again but as a member. If this address is registered in the database, the system shows an error message to the user in the form of a message box. This message is as follows “This e-mail address has been used!”. The system checks after the user enters the password. When there is a missing requirement, it issues an error message to the user with a message box. The message reads, "Invalid password, missing requirement.". The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Login**

In the Login page, there is 2 different labels for email and password. The user enters her/his e-mail address and password. The system controls if the e-mail address and password match those in the database. If they are matching, the system shows a message box with “Login successful” in it and user can view her/his profile page. If they are not matching for the third time, the system shows a message box with “Did you forget your password?” in it and 2 separate buttons “Yes” and “No”. If the user chooses “No” button, the system turns back the page again. If the user choose “Yes” button, the system assigns new random password to user and sends this password to user’s email address. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Logout**

When the user clicks the “Logout” button, the system shows a message box “Logout Successfully” and the system turn to the home page. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Edit Profile**

In the Profile Page, there are four parts: Notification Preferences, General Details, Recommendation Preferences and Password. If user opens the sending emails, the system saves this choice and enables sending emails about papers that may be interest to the user. If the user clicks the “Change Name” button, the system changes name in the database and shows message box which says, “Name successfully changed.”. If the user clicks the “Change Email” button, the system changes email in the database and shows message box which says, “Email successfully changed.”. If the user clicks the “Change Password” button, the system changes password in the database and shows message box which says, “Password successfully changed.”. If the user changes the recommendation preferences, the system saves them in the database and changes the recommended papers in line with these options. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Receive E-mail**

The system considers the similarities between the user’s interests and the tasks of the papers and send e-mails about current papers. Also, it considers the number and similarity rate desired by the user and applies filtering. Repeats these events as new papers arrive. 

**Show the Related Papers**

In the Paper Detail Page, the system shows to user similar papers with the same contents. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Vote the Papers**

In each paper preview, the system shows the stars which representing the paper voting. If the user is not a member, the system will not allow voting. It shows a message box which says, “Become a member” and if user clicks this text, the system redirects to Sign Up Page. If the user is a member, the system calculates the average vote and rearranges the stars. The system saves new voting result to database. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Show the Papers You May Like**

In the Papers You May Like Page, the system shows the papers that user may like. The similarities between the user’s interests and the tasks of the papers are the main basis. Also, it considers the number and similarity rate desired by the user and applies filtering. It displays the number of papers set by the user. Besides, the system makes recommendations according to the similarity rate determined by the user. Repeats these events as user enters the Papers You May Like Page. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Show the Trending Research**

In the Home Page, the system shows the most clicked papers recently. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Filter the Papers**

In the Home Page, users can apply some filters such as best match or newest, filter by year or filter by GitHub. The system should display users with papers that match these filters and match the words they entered. And then, the system redirects them to the Searching Page. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Add to Favorites**

In each paper preview, there is “Add to Favorites” button. If the user is not a member, the system will not allow to adding favorites. The system redirects non-members to Sign Up Page if they click the add to favorites button. If the user is a member, the system updates the database and add to user’s My Favorites Page. In the My Favorites Page, there is “Delete” button. If the user clicks this button, the system deletes this paper from user’s favorites and updates the database. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

**Show the Code**

In each paper preview, there is GitHub button. If the user clicks this button, the system redirects user to GitHub page. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".


**View PDF**

In each paper preview, there is “View PDF” button. If the user clicks this button, the system redirects user to PDF. The system performs all control operations within 2 seconds at most. A possible systemic error etc. In case of malfunctions, an error message is broadcast by the system and the user is directed to the homepage within 2 seconds. If the reason for this failure is internet outage, the system sends a warning message to the user, "Check your internet connection".

### **3.3 Non-Functional Requirements**


**Usability**

Hypercorrect will be evaluated in this part for its readability, learnability, operability and attractiveness. 

_Req033_

The error messages shall include enough explanation. 

_Req034_

There shall be relevance icons of buttons and function of buttons to facilitate to understand of users.

_Req035_

Hypercorrect should work in almost every web browser.

**Reliability**

One of the criteria used to assess quality is reliability. The system must be tested during the development phase to ensure stable software. It must be delivered on schedule and in accordance with the specifications mentioned in this document.

_Req036_

The system should be available always.

_Req037_

System should display informative messages when its components doesn’t work properly.

**Performance**

_Req038_

All the functions should be performed at most 2 seconds.

_Req039_

There will be large amount of information to be handled in database such as profile information and the server will be enough space to handle this occupation.

**Supportability**

Because change is unavoidable in today's environment, these innovations must be built to accommodate any future updates.

_Req040_

Design elements should be documented well.

**Safety**

_Req041_

There should be backup disks for all data, which must be synced on a regular basis to avoid data loss on the database in the event of a disaster.

**Security**

_Req042_

System requires email confirmation when registering.

<br>

## **4. Analysis-UML**

### **4.1 Use Case Diagram**

<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/use_case_diagram.png" align="center" height="1000" width="800"></a>
###### _Figure 10: Use-case Diagram_

<br>

### **4.2 Use Cases**

<br>

|Use-case ID:| UC-001 |
|------------|--------|
|**Use-case Name:**| Sign Up to The System|
|**Actors:**| Non-Member|
|**Description:**| Non-members must sign up to the system for being a user.|
|**Trigger:**| Non-member clicks “Sign Up” button.|
|**Preconditions:**| User is not a member of system.|
|**Post Conditions:**| Non-member becomes a member of the system.|
|**Normal Flow:**| 1. Non-member clicks on “Sign Up” button. <br> 2. Non-members enter her/his necessary information and password for signing up.<br> 3. A confirmation email is sent to the user. <br> 4. User confirms email. <br> 5. A new account is created for the non-member.|
|**Alternative Flow:**| System checks the necessary information is valid. <br> -If the information is valid, then go to step 3. <br> -If the information is invalid, the system shows the error message and go to step 2 again. <br> System checks the confirmation. <br> -If the mail is confirmed, then go to step 5. <br> -If the mail is not confirmed, the system shows the error message and go to step 2 again.|
|**Exceptions:**| If the non-member enters invalid or not completed information, the system redirects the non-member to the Sign Up page.|
|**Priority:**| High|
|**Frequency of Use:**| Every time a non-member wants to sign up.|
|**Assumptions:**| If the non-member doesn’t enter the necessary information, s/he cannot be a member.|

###### _Table 2: SignUpToTheSystem_

<br>

|Use-case ID:| UC-002 |
|------------|--------|
|**Use-case Name:**| Login|
|**Actors:**| Member|
|**Description:**| User who completes the registration process, can login to the system. |
|**Trigger:**| This use case is activated when user enters e-mail and password and clicks Login button.|
|**Preconditions:**| User must have already registered.|
|**Post Conditions:**| User logins to the system successfully.|
|**Normal Flow:**| 1. User clicks on “Login” button. <br> 2. User enters his/her credentials in the are provided for that. <br> 3. System checks if the entered login parameters are valid. <br> 4. System creates a new session for the user.|
|**Alternative Flow:**| -|
|**Exceptions:**| If the user provides invalid login information, the system notifies the user and redirects him to login section. |
|**Priority:**| High|
|**Frequency of Use:**| Every time a user wants to login.|
|**Assumptions:**| If the user doesn’t enter the necessary information correctly, s/he cannot login.|

###### _Table 3: LoginToTheSystem_

<br>

|Use-case ID:| UC-003 |
|------------|--------|
|**Use-case Name:**| Edit Profile|
|**Actors:**| Member|
|**Description:**| Member can change his/her settings such as name, password etc.|
|**Trigger:**| Member clicks “Profile” button.|
|**Preconditions:**| User must have already logged in.|
|**Post Conditions:**| Settings are updated according to selections.|
|**Normal Flow:**| 1. User clicks “Profile” button. <br> 2. User choose the item that s/he wants to change its settings. <br> 3. User clicks “Change” button. <br> 4. System shows successful message.|
|**Alternative Flow:**| If a user gives up editing profile, s/he can cancel this process by clicking “Cancel” button.|
|**Exceptions:**| - |
|**Priority:**| High|
|**Frequency of Use:**| Every time a user wants to edit profile.|
|**Assumptions:**| User must be registered to the system. <br> User must login to the system with the right password.|

###### _Table 4: EditProfile_

<br>

|Use-case ID:| UC-004 |
|------------|--------|
|**Use-case Name:**| Vote the Papers |
|**Actors:**| Member|
|**Description:**| Members can vote the papers.|
|**Trigger:**| Member clicks stars.|
|**Preconditions:**| User must have already logged in.|
|**Post Conditions:**| Stars are updated according to selections.|
|**Normal Flow:**| 1. User clicks stars. <br> 2. The system finds average star. <br> 3. The system shows new average star.|
|**Alternative Flow:**| - |
|**Exceptions:**| - |
|**Priority:**| Medium |
|**Frequency of Use:**| Every time a user wants to vote a paper.|
|**Assumptions:**|User must be registered to the system. <br> User must login to the system with the right password.|

###### _Table 5: VoteThePapers_

<br>

|Use-case ID:| UC-005 |
|------------|--------|
|**Use-case Name:**| Add to Favorites |
|**Actors:**| Member|
|**Description:**| Members can add papers the favorites.|
|**Trigger:**| Member clicks “Add to Favorites” button.|
|**Preconditions:**| User must have already logged in.|
|**Post Conditions:**| Papers are added to user’s favorites.|
|**Normal Flow:**| 1. User clicks “Add to Favorites” button. <br> 2. The system shows successful message.|
|**Alternative Flow:**| - |
|**Exceptions:**| - |
|**Priority:**| Medium |
|**Frequency of Use:**| Every time a user wants to add paper the favorites.|
|**Assumptions:**| User must be registered to the system. <br> User must login to the system with the right password. |

###### _Table 6: AddTheFavorites_

<br>

|Use-case ID:| UC-006 |
|------------|--------|
|**Use-case Name:**| Filter the Papers |
|**Actors:**| Non-member, Member |
|**Description:**| Users can filter the papers.|
|**Trigger:**| User enters the filters s/he wants.|
|**Preconditions:**| - |
|**Post Conditions:**| Papers are shown by filtering.|
|**Normal Flow:**| 1. User enters the filters. <br> 2. User can see papers that match her/his filters.|
|**Alternative Flow:**| 1. User search with words only. <br> 2. User can see papers that match the default filters. |
|**Exceptions:**| - |
|**Priority:**| High |
|**Frequency of Use:**| Every time a user applies filters.|
|**Assumptions:**| -|

###### _Table 7: FilterThePapers_

<br>

|Use-case ID:| UC-007 |
|------------|--------|
|**Use-case Name:**| Show the Code  |
|**Actors:**| Non-member, Member |
|**Description:**| Users can see the code.|
|**Trigger:**| User clicks “Show the Code” button.|
|**Preconditions:**| - |
|**Post Conditions:**| User will be redirected to the GitHub.|
|**Normal Flow:**| 1. User clicks “Show the Code” button. <br> 2. The system redirects the user to the GitHub link.|
|**Alternative Flow:**| - |
|**Exceptions:**| If the link is deleted or there is a problem with the redirect, the system warns the user.  |
|**Priority:**| High |
|**Frequency of Use:**| Every time a user wants to see the code.|
|**Assumptions:**| -|

###### _Table 8: ShowTheCode_

<br>

|Use-case ID:| UC-008 |
|------------|--------|
|**Use-case Name:**| View PDF |
|**Actors:**| Non-member, Member |
|**Description:**| Users can see the PDF. |
|**Trigger:**| User clicks “View PDF” button.|
|**Preconditions:**| - |
|**Post Conditions:**| User will be redirected to the PDF.|
|**Normal Flow:**| 1. User clicks “View PDF” button. <br> 2. The system redirects the user to the PDF.|
|**Alternative Flow:**| - |
|**Exceptions:**| If the PDF is deleted or there is a problem with the redirect, the system warns the user.|
|**Priority:**| High |
|**Frequency of Use:**|Every time a user wants to see the PDF.|
|**Assumptions:**| -|

###### _Table 9: ViewPDF_

<br>

|Use-case ID:| UC-009 |
|------------|--------|
|**Use-case Name:**| Receive E-Mail |
|**Actors:**| Member |
|**Description:**| Members can receive e-mails about current and interesting papers. |
|**Trigger:**| User turns on the option to receive email.|
|**Preconditions:**| User must be registered to the system. |
|**Post Conditions:**| User starts receiving e-mail.|
|**Normal Flow:**| 1. User turns on the option to receive email. <br> 2. User applies filters.|
|**Alternative Flow:**| 1. User turns on the option to receive email. <br> 2. User can see papers that match the default filters. |
|**Exceptions:**| - |
|**Priority:**| High |
|**Frequency of Use:**|Every time a user wants to receive e-mail and there is an paper or current paper that matches the user’s interest.|
|**Assumptions:**| -|

###### _Table 10: ReceiveEmail_

<br>

|Use-case ID:| UC-010 |
|------------|--------|
|**Use-case Name:**| Set the Similarity Rate |
|**Actors:**| Member |
|**Description:**| Member can set the similarity rate for recommendation. |
|**Trigger:**| User sets the similarity rate on the Profile page.|
|**Preconditions:**| User must have already logged in. |
|**Post Conditions:**| Papers are shown by filtering.|
|**Normal Flow:**| 1. User clicks “Profile” button. <br> 2. User sets the similarity rate. <br> 3. User can see papers that match her/his filters.|
|**Alternative Flow:**| User can see papers that match the default filters.|
|**Exceptions:**| - |
|**Priority:**| High |
|**Frequency of Use:**|Every time a user wants to set the similarity rate.|
|**Assumptions:**| User must be registered to the system. <br> User must login to the system with the right password.|

###### _Table 11: SetTheSimilarityRate_

<br>

|Use-case ID:| UC-011 |
|------------|--------|
|**Use-case Name:**| Set the Number of Papers |
|**Actors:**| Member |
|**Description:**| Member can set the maximum number of papers for recommendation. |
|**Trigger:**| User sets the maximum number of papers on the Profile page. |
|**Preconditions:**| User must have already logged in. |
|**Post Conditions:**| Papers are shown by filtering.|
|**Normal Flow:**| 1. User clicks “Profile” button. <br> 2. User sets the maximum number of papers. <br> 3. User can see papers that match her/his filters.|
|**Alternative Flow:**| User can see papers that match the default filters.|
|**Exceptions:**| - |
|**Priority:**| High |
|**Frequency of Use:**|Every time a user wants to set the maximum number of papers.|
|**Assumptions:**| User must be registered to the system. <br> User must login to the system with the right password.|

###### _Table 12: SetTheNumberOfPapers_

<br>

|Use-case ID:| UC-012 |
|------------|--------|
|**Use-case Name:**| Logout |
|**Actors:**| Member |
|**Description:**| Member can logout. |
|**Trigger:**| User clicks “Logout” button. |
|**Preconditions:**| User must have already logged in. |
|**Post Conditions:**| User will be redirected to the login page.|
|**Normal Flow:**| 1. User clicks on “Logout” button. <br> 2. System shows successful message. <br> 3. System redirects the user to login page.|
|**Alternative Flow:**| - |
|**Exceptions:**| - |
|**Priority:**| High |
|**Frequency of Use:**|Every time a user wants to logout.|
|**Assumptions:**| User must be registered to the system. <br> User must login to the system with the right password.|

###### _Table 13: Logout_

<br>

### **4.3 Functional Modeling (DFD)**

#### **4.3.1 DFD Diagram**

<br>

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/dfd_diagram.png" align="center" height="700" width="1200"></a>
###### _Figure 11: DFD Diagram_

<br>

#### **4.3.2 Data Dictionary**

<br>

| Access | Type | Name | Description |
|--------|------|------|-------------|
|private |string|userName|User's name.|
|private |string|mailAddress|User’s mail address.|
|private |string|password|User’s password.|
|private |int	|userID	|User’s unique ID.|
|private |string|role	|User’s role. (Admin, member)|
|private |int	|paperNumber|User’s filter for recommendation.|
|private |double|similarityRate	|User’s filter for recommendation.|

###### _Table 14: User_

<br>

| Access | Type | Name | Description |
|--------|------|------|-------------|
|private |string|paperTitle|Papers’s title.|
|private |string|paperAuthors|Paper’s authors.|
|private |date  |paperDate|Paper’s publish date.|
|private |int	|paperID|Paper’s unique ID.|
|private |string|GithubLink|Paper’s GitHub link.|
|private |string|paperPDF|Paper’s PDF link.|
|private |double|starRate|Paper’s rate.|
|private |string|paperAbstract|Paper’s abstract.|
|private |int	|viewCounter|Paper’s click counter.|
|private |int array|task_types|Connects task and paper.|

###### _Table 15: Paper_

<br>

| Access | Type | Name | Description |
|--------|------|------|-------------|
|private |int   |taskID|Task’s unique ID.|
|private |string|taskName|Task’s name.|
|private |string|description|Task’s description.|
|private |int   |areaType|Connects task and area.|

###### _Table 16: Task_

<br>

| Access | Type | Name | Description |
|--------|------|------|-------------|
|private |int   |areaID|Area’s unique ID.|
|private |string|areaName|Area’s name.|

###### _Table 17: Area_

<br>

## **REFERENCES**

**[1]** “Software Requirements Specification Prepared by BlueQuotersfor the project QuoteShot”, [Online]. Available: [https://senior.ceng.metu.edu.tr/2016/bluequoters/docs/BlueQuoters-SRS.pdf](https://senior.ceng.metu.edu.tr/2016/bluequoters/docs/BlueQuoters-SRS.pdf)

**[2]** “Use Case Diagrams (Register & Login)” [Online]. Available: [https://sites.google.com/site/louismccallapcp/home/development/use-cases/use-case%20diagram](https://sites.google.com/site/louismccallapcp/home/development/use-cases/use-case%20diagram)

**[3]** “Data flow diagram of a system” [Online]. Available: [https://www.researchgate.net/figure/Data-flow-diagram-of-a-system-login-and-registration-feature_fig17_262014927](https://www.researchgate.net/figure/Data-flow-diagram-of-a-system-login-and-registration-feature_fig17_262014927)
