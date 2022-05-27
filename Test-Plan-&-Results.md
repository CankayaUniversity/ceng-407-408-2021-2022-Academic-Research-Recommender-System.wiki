Initial Release

## **Test Plan**
> ## **Academic Research Recommender System**
>> ### **HYPERCORRECT**
>>> #### **Anıl Mithatcan AKBAŞ - 201811001**
>>> #### **Başak ÇAVUŞDAĞ - 201711014**
>>> #### **Berkan Taha ÖZDEMİR - 201811402**
>>> #### **Ceren AKKUŞ - 201711401**
#### Date: 01/04/2022
#### _Advisor: Assist. Prof. Dr. Uğur SOPAOĞLU_ 

***

## **CONTENTS**
**1. INTRODUCTION**	
> #### **1.1 Version Control**
> #### **1.2 Overview**
> #### **1.3 Scope**
> #### **1.4 Terminology**
**2. FEATURES TO BE TESTED**
> #### **2.1 Login(LG)**
> #### **2.2 Add User(AU)**	
**3. FEATURES NOT TO BE TESTED**<br/>	
**4. ITEM PASS/FAIL CRITERIA**	
> #### **4.1 Exit Criteria**
**5. REFERENCES**<br/>
**6. TEST DESIGN SPECIFICATIONS**
> #### **6.1 Login**
>> #### **6.1.1 Subfeatures to be tested**
>> #### **6.1.2 Test Cases**
> #### **6.2 Add User (AU)**
>> #### **6.2.1 Subfeatures to be tested**
>> #### **6.2.2 Test Cases**
**7. Detailed Test Cases**
> #### **7.1 MO.LG.01**
> #### **7.2 MO.LG.02**
> #### **7.3 MO.LG.03**
> #### **7.4 MO.LG.04**
> #### **7.5 MO.LG.05**
> #### **7.6 MO.LG.06**
> #### **7.7 MO.FP.01**
> #### **7.8 MO.FP.02**
> #### **7.9 MO.EP.01**
> #### **7.10 MO.EP.02**
> #### **7.11 MO.EP.03**
> #### **7.12 MO.EP.04**
> #### **7.13 MO.EP.05**
> #### **7.14 MO.EP.06**
> #### **7.15 MO.VTP.01**
> #### **7.16 MO.AF.01**
> #### **7.17 MO.SC.01**
> #### **7.18 MO.VP.01**
> #### **7.19 MO.RE.01**
> #### **7.20 MO.RE.02**
> #### **7.21 MO.SSR.01**
> #### **7.22 MO.SSR.02**
> #### **7.23 MO.SSR.03**
> #### **7.24 MO.STP.01**
> #### **7.25 MO.STP.02**
> #### **7.26 MO.STP.03**
> #### **7.27 MO.SPL.01**
> #### **7.28 MO.SRP.01**
> #### **7.29 MO.SMF.01**
> #### **7.30 MO.STR.01**
> #### **7.31 NMO.SU.01**
> #### **7.32 NMO.SU.02**
> #### **7.33 NMO.SU.03**
> #### **7.34 NMO.FP.01**
> #### **7.35 NMO.FP.02**
> #### **7.36 NMO.SC.01**
> #### **7.37 NMO.VP.01**
> #### **7.38 NMO.SRP.01**
> #### **7.39 NMO.STR.01**




## **1.	Introduction**
### **1.1 Version Control**

|Version No |Description of Changes|Date|
|----------|-----------|---------|
|1.0                   |First Version| April 1,2022|

### **1.2 Overview**
The SRS document's use case for Hypercorrect: Academic Research Recommendation System’s users, namely member, non-member and admin will be tested.

### **1.3 Scope**
Scope refers to the most recent edition of the System Requirements Specifications and System Design Document. This document contains the use case test plan, test design standards, and test cases that match to the test plan.
### **1.3 Terminology**
|Acronym | Definition|
|---------------------|-----------|
|GUI                   |Graphical User Interface|
|LG                   |Login|
|SU                   |Sign Up|
|PR                   |Paper Recommendation|
|RS                   |Recommendation System|
|TP                   |Test Plan|
|SRS                   |Software Requirements Specification|
|SDD                   |Software Design Document|
|AI                   |Artificial Intelligence|

## **2.	FEATURES TO BE TESTED**
This section identifies and briefly describes all of the primary features that will be tested. A Test Design Specification will be appended at the end of this document for each significant feature.

### **2.1 	Member Operations**
In addition to the conventional filters on the site, the member may do a customized filtering to see the papers that may be of interest. The number of papers you wish to see and the interest rate similarity are two of the criteria available. The member is also notified by e-mail when a new relevant article is published that may be of interest to the user. Members can vote on the papers and mark them as favorites. Members can access the paper's PDF and GitHub links if they are available.

### **2.2 	Non-Member Operations**
Non-members are welcome to join the system. Non-members can also see papers by filtering them on the site and explore trending papers. Non-members can see the paper's PDF and, if available, GitHub links.

## **3.	FEATURES NOT TO BE TESTED**
We have not tested the system on mobile devices and tablets. As a web browser, we only tested on Google Chrome, we did not test it on other browsers.

## **4.	ITEM PASS/FAIL CRITERIA**
Describe the general rule to use to decide when a test case passes and when it fails.

### **4.1 	Exit Criteria ** 
Describe under what conditions the testing of the product is considered successful.  Some examples are:
•	100% of the test cases are executed
•	95% of the test cases passed
•	All High and Medium Priority test cases passed

## **5. REFERENCES**
[1] 	Group08_SRS, March 31, 2022
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/wiki/Software-Requirements-Specification-(SRS)

[2] 	Group08_SDD, March 31, 2022
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/wiki/Software-Design-Document-(SDD)

[3] 	Group08_ProjectReport, March 31, 2022 
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/Documents/Project_Report_407.pdf


## **6.	TEST DESIGN SPECIFICATIONS**

### **6.1 Member Operations**

#### **6.1.1 Sub features to be tested**

##### **6.1.1.1	Login (MO.LG)**
When the "Login" button is pressed, the user who completes the registration process can log in to the system.


##### **6.1.1.2	Filter The Papers (MO.FP)**
Members can filter papers using buttons.


##### **6.1.1.3	Edit Profile (MO.EP)**
Members can change name, password etc. settings by pressing the "Save Changes" button.


##### **6.1.1.4	Vote The Papers (MO.VTP)**
Members can vote the papers using the star icons.


##### **6.1.1.5	Add To Favorite (MO.AF)**
Members can add papers to their favorites, using the "Add to Favorites" button.


##### **6.1.1.6	Show The Code (MO.SC)**
Members can see the code using the "GitHub" button.


##### **6.1.1.7	View PDF (MO.VP)**
Members can see the PDF using the "View PDF" button.


##### **6.1.1.8	Receive E-mail (MO.RE))**
Members can receive e-mail about the recommended papers.


##### **6.1.1.9	 Set The Similarity Rate (MO.SSR)**
Members can set the similarity rate from the recommendation threshold part in the Profile Page by pressing the "Save Changes" button.


##### **6.1.1.10 Set The Number Of Papers (MO.STP)**
Members can set the number of papers from the maximum number of papers part in the Profile Page by pressing the "Save Changes" button.


##### **6.1.1.11 Show The Papers You May Like (MO.SPL)**
Members can see the papers that recommended to them by clicking the "Recommend Me" button.


##### **6.1.1.12 Show The Related Papers (MO.SRP)**
Members can see the related papers on the Paper Detail Page.


##### **6.1.1.13 Show The My Favorites (MO.SMF)**
Members can see the papers that they have previously favorited by clicking the "Favorites" button.


##### **6.1.1.14 Show Trending Research on Home Page (MO.STR)**
Members can review trending articles on the home page.


#### **6.1.2 Test Cases**
Here list all the related test cases for this feature

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/paper1.PNG" align="center"></a>
<br>
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/paper2.PNG" align="center"></a>
<br>
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/paper3.PNG" align="center"></a>
<br>
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/paper4.PNG" align="center"></a>
<br>
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/paper5.PNG" align="center"></a>
<br>


### **6.2 Non-Member Operations**

#### **6.2.1 Sub features to be tested**

#### **6.2.1.1	Sign Up (NMO.SU)**
Non-members who press the "Register" button after entering the necessary information can become a member of the system.

#### **6.2.1.2	Filter The Papers (NMO.FP)**
Non-members can filter papers using buttons.

#### **6.2.1.3	  Show The Code (NMO.SC)**
Non-members can see the code using the "GitHub" button.

#### **6.2.1.4	View PDF (NMO.VP)**
Non-members can see the PDF using the "View PDF" button.

#### **6.2.1.5 Show The Related Papers (MO.SRP)**
Members can see the related papers on the Paper Detail Page.

#### **6.2.1.6 Show Trending Research on Home Page (NMO.STR)**
Members can review trending articles on the home page.

#### **6.2.2 Test Cases**
Here list all the related test cases for this feature

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/paper6.PNG" align="center"></a>
<br>
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/paper7.PNG" align="center"></a>
<br>

 
## **7.	Detailed Test Cases**

### **7.1 MO.LG.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_1.png" align="center"></a>
<br>

### **7.2 MO.LG.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_2.png" align="center"></a>
<br>

### **7.3 MO.LG.03**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_3.png" align="center"></a>
<br>

### **7.4 MO.LG.04**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_4.png" align="center"></a>
<br>

### **7.5 MO.LG.05**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_5.png" align="center"></a>
<br>

### **7.6 MO.LG.06**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_6.png" align="center"></a>
<br>

### **7.7 MO.FP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_7.png" align="center"></a>
<br>

### **7.8 MO.FP.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_8.png" align="center"></a>
<br>

### **7.9 MO.EP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_12.png" align="center"></a>
<br>

### **7.10 MO.EP.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_13.png" align="center"></a>
<br>

### **7.11 MO.EP.03**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_14.png" align="center"></a>
<br>

### **7.12 MO.EP.04**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_15.png" align="center"></a>
<br>

### **7.13 MO.EP.05**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_16.png" align="center"></a>
<br>

### **7.14 MO.EP.06**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_17.png" align="center"></a>
<br>

### **7.15 MO.VTP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_18.PNG" align="center"></a>
<br>

### **7.16 MO.AF.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_19.PNG" align="center"></a>
<br>

### **7.17 MO.SC.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_20.PNG" align="center"></a>
<br>

### **7.18 MO.VP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_21.PNG" align="center"></a>
<br>

### **7.19 MO.RE.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_22.PNG" align="center"></a>
<br>

### **7.20 MO.RE.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_23n.PNG" align="center"></a>
<br>

### **7.21 MO.SSR.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_24.PNG" align="center"></a>
<br>

### **7.22 MO.SSR.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_25.PNG" align="center"></a>
<br>

### **7.23 MO.SSR.03**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_26.PNG" align="center"></a>
<br>

### **7.24 MO.STP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_27.PNG" align="center"></a>
<br>

### **7.25 MO.STP.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_28.PNG" align="center"></a>
<br>

### **7.26 MO.STP.03**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_29.PNG" align="center"></a>
<br>

### **7.27 MO.SPL.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_30.PNG" align="center"></a>
<br>

### **7.28 MO.SRP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_31.PNG" align="center"></a>
<br>

### **7.29 MO.SMF.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_32.PNG" align="center"></a>
<br>

### **7.30 MO.STR.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/mostr.PNG" align="center"></a>
<br>

### **7.31 NMO.SU.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_33.PNG" align="center"></a>
<br>

### **7.32 NMO.SU.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_34.PNG" align="center"></a>
<br>

### **7.33 NMO.SU.03**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_35.PNG" align="center"></a>
<br>

### **7.34 NMO.FP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_36.PNG" align="center"></a>
<br>

### **7.35 NMO.FP.02**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_37.PNG" align="center"></a>
<br>

### **7.36 NMO.SC.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_41.PNG" align="center"></a>
<br>

### **7.37 NMO.VP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_42.PNG" align="center"></a>
<br>

### **7.38 NMO.SRP.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/7_43.png" align="center"></a>
<br>

### **7.39 NMO.STR.01**
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/nmostr.PNG" align="center"></a>
<br>

## **8.	Test Results**

<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/result1%20(2).PNG" align="center"></a>
<br>
<br>
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/result2.PNG" align="center"></a>
<br>
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Academic-Research-Recommender-System/blob/main/wiki_images/testplan_images/result3.PNG" align="center"></a>
<br>