# Test Plan

## QA Automation Blog
## Version 0.1

## May 10, 2017
 
 

## Table of Contents
* 1.	INTRODUCTION	3
* 1.1	TEST OBJECTIVES	3
* 1.2	SCOPE OF TESTING	3
* 1.3	SYSTEM OVERVIEW	3
* 1.4	DEFINITIONS/ACRONYMS	4
* 1.4.1	Definitions	4
* 1.5	REFERENCES	5
* 2.	APPROACH	5
* 2.1	ASSUMPTIONS/CONSTRAINTS	5
* 2.1.1	Assumptions	5
* 2.1.2	Constraints	5
* 2.2	COVERAGE	5
* 2.2.1	Item Pass/Failed Criteria	5
* 2.2.2	Suspension Criteria and Resumption Requirements	5
* 2.2.3	Test Deliverables	6
* 2.3	TEST TOOLS	6
* 2.4	TEST TYPE	6
* 3.	PLAN	7
* 3.1	TEST TEAM	7
* 3.2	ENVIRONMENTAL NEEDS	7
* 3.2.1	Test Environment	7
* 4.	FEATURES TO BE TESTED	8
* 5.	FEATURES NOT TO BE TESTED	8
* 6.	TESTING PROCEDURES	8
* 6.1	TEST EXECUTION	8
* 6.1.1	Test Cases	8
* 6.1.2	Order of Testing	8

 
## 1.	Introduction
### 1.1	Test Objectives

	The current Test plan should validate from both the requirements perspective (described in the SRS) and business perspective that:

	•	All requirements from business perspective are supported and developed.
	•	All functions work correctly.
	•	The QA Automation Blog is easy to use by the end-users.

	The objective of the Blog testing is to validate the system operation and implementation. At the conclusion of testing, the project team and the test team will have a high level of confidence that the QA Automation Blog will work according to user requirements and will meet business needs.
### 1.2	Scope of Testing

	The test of the QA Automation Blog will include the complete testing of user registration, article creation and all users experience using the blog.

	The test of the QA Automation Blog will include whole User interface testing. Unit testing is not included.
### 1.3	System Overview
In order to be competitive in the Blog applications, QA Automation blogs feels that it needs to be able to offer to the QA users the opportunity to create and comments different blog articles. This project's goal is provide a basic online blog Web site (which can be enhanced in the future).
The target will be the students, lectors or fans of SoftUni. Once the system is working successful, the students and lectors can start to join and discuss courses and programming in general. The initial release of the Web site will be known as QA Automation Blog release 0.1.
The Blog is composed of user friendly interface which consist:

1.	Home Page
2.	Register Page
3.	Log in Page
4.	Create Article Page
5.	Edit Article Page
6.	Manage Profile Page
7.	For Admin users there will be the below extra pages
### 7.1.	 Users Page
### 7.2.	Edit user Page

The Blog is a Web based application using MYSQL as database. 
The user can register to the blog, create and edit Articles or read and comment articles created form another users. 
Each article will have title, content, author and date of creation. 
The Blog also include Manage user functionality which provide possibility to edit users as set the different permissions and access. 

## 1.4	Definitions/Acronyms

### 1.4.1	Definitions

Build	A functionally independent piece of software that supports a well-defined logical subset of a system. A build can be tested independently and then integrated with other builds. Builds can be migrated from one level of testing to another and possibly installed independently of the rest of the system.
Regression Testing	Testing to ensure that unchanged parts of the software work the same as before a change was made.
Requirement	Something that the system should do or be. May be based on user, business, or technical needs.
Static Test	Verification performed without execution on a computer. For example, reviewing a document for accuracy.
Test Tool	Any tool that assists in testing.
Sanity Testing	A level of testing to check the planned functionality is working as expected.

## 1.5	References

	•	SRS_Blog.doc
	•	Test-cases_Blog.xlsx
	

## 2.	Approach
## 2.1	Assumptions/Constraints
### 2.1.1	Assumptions

The first build of the QA Automation Blog application will be ready for system integration testing on March 25, 2017. Based on this first release will be created a full UI automation tests.
All tests will be created and executed with test framework based on selenium Webdriver.
Each test case will be prioritized as, High, Medium, or Low priority and then scheduled accordingly (Highest first). 
Using TeamCity the whole project will be merged in Continuous Integration Project. When the new version and commit will be provided the Test project automatically test the old functionality. 
### 2.1.2	Constraints

	•	The test project will be covered only UI tests. Unit test will not be included.
## 2.2	Coverage

	Test coverage will be measured by:

	•	A complete matrix of testable requirements and test cases concerning the correct execution of the developed application.

## 2.2.1	Item Pass/Failed Criteria

The entrance criteria's for each phase of testing must be met before the next phase can commence.
Formal approval will be granted by the Project Manager.
The Project Manager will retain the decision as to whether the total and/or criticality of any or all detected defects warrant the delay (or rework) of the Blog release 1.0 Web site.

## 2.2.2	Suspension Criteria and Resumption Requirements

In general, testing will only stop if the Web site Under Test (WUT) becomes unavailable. If testing is suspended due to the Web site becoming unavailable, testing will be resumed once access to the Web site is re-established.
Certain individual test cases may be suspended, skipped or reduced if prerequisite tests have previously failed e.g. usability testing may be skipped if a significant number of Web page navigational tests fail.
All critical business processes will be validated completely. Critical business processes are:

•	Login to the system.
•	Register a new user.
•	Add and Edit Article.
•	Edit users permissions.

## 2.2.3	Test Deliverables
The following documents will be generated as a result of these testing activities:
· Test plan (TP - this document)
· Individual test cases provided in different document for each phase of the testing cycle (as an Appendix to the TP)
· Combination incident/test summary reports for each phase.
· Test log for each phase.
· Automated test scripts and supporting test data.
-	Defects are being reported in Bug tracking system GitHub

Note: 
With the exception of the automated test scripts, all documents will be delivered as Microsoft Office
 documents.

## 2.3	Test Tools

•	Selenium WebDriver
•	NUnit
•	Microsoft Excel
•	Visual Studio 2015

## 2.4	Test Type 

	The following types of testing will be performed during system integration testing:

	•	Functional testing, by performing test cases based on testable requirements
	•	Functional testing, by performing test cases based on business functions
	•	Regression testing, to ensure that a change to the system does not introduce new defects.
 

## 3.	Plan
## 3.1	Test Team

	The following people will be on the system integration test team:
	
Name	Title	Level of involvement	Responsibilities
Ilia Iliev	Team Leader - Independent Test Team	40 hrs/wk	Lead all testing activities, including building test framework, test planning, test execution, and status reporting.
Petat Uzunov	Test Automation Engineer Team Lead	40 hrs/wk	Lead all automation test activities, prepare the environment and test tools
Todor Peshin	Test Automation Engineer	40 hrs/wk	Design and execute test cases, create test data, write test summary report
Hristo Bahnev	Senior QA Engineer	40 hrs/wk	Designs the application, Technical assistance as needed during the test
Lyubomir Goychev	QA Engineer	40 hrs/wk	requirement validation, test execution itself and reporting result 



## 3.2	Environmental Needs
### 3.2.1	Test Environment

Hardware
    RAM: 1 GB
    Disk space: 4 GB of available hard disk space
    Processor: Minimum Pentium 2 266 MHz processor
    Browsers: Internet Explorer 9 and above, Firefox, Chrome
Software 
Windows 7 SP1 or higher
Visual Studio 2015
Selenium Webdriver 
NUnit
Selenium Chrome Webdriver
Selenium Firefox Webdriver
Selenium Webdriver GeckoDriver
TestStack Seleno
TeamCity

	All test cases will be executed on the Papay Development Server in the local QA database. 


## 4.	Features to be tested

Black-box testing 
Test cases are built around specifications and requirements, i.e., what the application is supposed to do.

## 5.	Features Not to be Tested
	Any unit tests.
## 6.	Testing Procedures
### 6.1	Test Execution
### 6.1.1	Test Cases

	For each requirement, business need, the tester will execute a set of pre-defined test cases. Each test case will have a series of actions and expected results filled in the process book. As each action is performed, the results are evaluated. If the observed results are equal to the expected results, a checkmark is placed in the “pass” column. If the observed results are not equal to the expected results, a checkmark is placed in the “fail” column. 
	All test cases will be provided in a document “test-cases.xlsx”
### 6.1.2	Order of Testing

	The order of testing will be driven primarily by the build order. Within each build, the following order of testing will be followed:
-	Smoke Test Set
-	Sanity Test Set
-	Regression Test Set
-	Additional Test Set


