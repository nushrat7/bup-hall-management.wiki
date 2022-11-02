
**1. Introduction **

**1.1 Purpose**  
The most reason of this SRS is to portray the functionalities of BUP Hall Management System. The record gives the nitty gritty depiction of the both useful and non-functional necessities proposed by the client. The reason of this venture is to supply a neighborly environment to make confirmation framework of BUP Hall for the understudies of BUP. It gives diverse offices to the clients and make the framework secure and mistake free. It diminishes labor and give the same functionalities as of the manual framework but with less time wastage and fast reaction.

**1.2 Document Conventions** 

The following are the documentation used in this document:
•	This document was created based on the IEEE template for System Requirement Specification Documents
•	Entire document is aligned justified
•	Main heading: Times New Roman, 18 size, Bold
•	Sub-heading: Times New Roman, 14 size, Bold
•	Body: Times New Roman, 12 size

**1.3 Intended Audience and Reading Suggestions** 

This SRS document is designed for the developers of the system, the documentation writer, the designer and BUP Hall. This document needs to be read sequentially. Below is a brief overview of each part of the document.
	This section has the summary of the BUP Hall Admission system project including purpose, project scope, and general system details.
	This section describes the functionalities, characteristics and environment of the product
	In this section the user interface and other interfaces like hardware and software are described.
	Here are the features of the project and the additional constrains and attributes are discussed.

**1.4 Product Scope **

BUP Hall Management System is essentially overhauling the manual hall framework of BUP into an internet-based application so that the clients can know the points of interest of their accounts, accessibility of seats and greatest constrain of seats, affirmation charge and online installment etc. The venture is particularly planned for the utilize of BUP understudies and Hall clients of BUP Hall.
The product will work as a total client interface for BUP hall affirmation handle. BUP hall admission framework can be utilized to oversee hall framework, checking the understudies of hall additionally clients can see their points of interest data of BUP hall. The venture can be effectively actualized under various situations. We are able to add new highlights as and when we require, making reusability conceivable as there is adaptability in all the modules.

**1.5 References **

1.	https://github.com/aravindvnair99/Hall-Management-System
2.	https://github.com/topics/hall-management

**2. Overall Description **
**2.1 Product Perspective **

This online BUP Hall administration system may be a web-based benefit as an elective to the paper-based confirmation framework. This framework will enormously advantage not as it were the understudies but moreover the staff of the hall. This system will empower the client to look for a situate & check whether the situate is accessible or not. It'll moreover give a few other offices. Compared to a paper-based framework keeping track of the situate will be two times less demanding for the understudies.

**2.2 Product Functions **

1.	Students have to register and login for accessing the  seat application form.
2.	Students will be able to apply primarily for having seat in hall.
3.	Students will be able to see whether seats are available or not.
4.	If any student gets a seat in hall, the info will get updated
5.	If primary application is granted, students have to fill up the form to get seat in hall and must know the rules to get in hall.
6.	Students can view the available facilities in hall only after logging in.
7.	Students will be given seats based on the serial of application for seat in hall.
8.	Students can send any feedbacks or query to the concerned authority.

**2.3 User Classes and Characteristics** 

The students of BUP will be the desired users of our system. The staff of hall will also have administrative access to this. The existing method of the Hall admission system has some limitations. 
Users of the system:
1.	BUP students 
2.	Hall staff

**2.4 Operating Environment **

The operating environment for the hall management system help service is as listed below.
•	Operating System: Windows 10
•	Database: MYSQL.
•	Platform: PHP

**2.5 Design and Implementation Constraints**

•	The system must be usable for every current student of the university
•	Adding empty seats and the details information of the students of hall to the database will need a lot of memory
•	The system must be developed within a given period of time
•	The codes must be error-free

**2.6 User Documentation** 

User documentation includes:
•	The help button will be available everywhere
•	Users will be able to download the user manual from the help section 

**2.7 Assumptions and Dependencies** 

There are a few suspicions & conditions with respect to this venture. The client must have a gadget that bolsters a web association. All the clients must be recognizable with web browsing. Users also got to have a web association to utilize our item.

**3. External Interface Requirements **
**3.1 User Interfaces **

In this project we have 2 levels of user:
Administration Module:
•	Admin can login to the system.
•	Admin can view user information. 
•	Admin can control and imposed on user.
•	System can send notification to user.
•	Admin can control user’s transaction.
•	Admin can send message to user.
User Module:
•	User can register through the system.
•	User can login to the system.
•	User can request for seat of the BUP hall.
•	User can send message to admin.

**3.2 Hardware Interfaces** 

•	The Intel Center i5 2nd Era processor is utilized since it is quicker than other processors, guarantees solid and steady execution, and permits us to run our PC for expanded periods of time. With the assistance of this processor, we may proceed working on our extend without any concerns. 
•	The utilization of 1 GB of Slam permits for speedy perusing and composing, which makes a difference with processing.

**3.3 Software Interfaces** 

Underpins more highlights and is more client friendly -Windows 10 is utilized as Working Framework because it is more steady, underpins more highlights and, more client friendly. MYSQL is utilized as a database since it is clear to oversee and recover passages utilizing English-language inquiries that are basic to get it and construct. The whole code is composed in Laravel, and websites are created utilizing Cascading Style Sheets (CSS), Java Script for styling, and PHP for server-side scripting.

**3.4 Communications Interfaces** 

GUI will be the standard for communications. Because the user running the system won't have any assistance, the interface needs to be extremely intuitive or engaging. Anyone with only a very basic understanding of computers may utilize the interface because it is so user-friendly. Asterisks on the password panel can be used to make a password private if you choose.

**4. System Features **
**4.1 Log in**

Users
This feature is used by both user and admin. The user and admin log in to the system using this feature. Before they can access the system, they must provide their user id and password. The user ID and password will be checked, and if either is found to be invalid, the user will not be permitted to access the system.
Input-Output
•	Input: Enter the User-ID and password provided.
•	Output: User will be able to use the features of software.
REQ-1:  The user’s password MUST never be exposed to compromise.
REQ-2: User session logs stored for usability and other research MUST be anonymous.


**4.2 Admin Panel**

View user information
View
Admin can see the profile of user. Admin can only view the fine imposed on user or check the list of the book issued against a user ID
Input-output
•	Input: Enter user’s ID
•	Output: Admin will be able to see the book occupied by the user or the amount of fine imposed on the user.
REQ-3: Personal data of users MUST always be shielded from admin.

**4.3 Sending Reminder**

Notification 
System can send a notification to users before their return date of the book and make them alert.
Input-output
•	Input: Send notification to user
•	Output: User will be notified.
REQ-4: A seat MUST be allowed from the hall by the user.

**4.4 Control User Payment and Bill Clearance**

Bill Clearance
Admin can manage the user's payment history and can also sent a bill clearance to the user's profile.  
Input-output
•	Input: Clearance will be sent to user’s account.
•	Output: User will be able to see if the bill is cleared or any due needs to pay.
REQ-5: User’s payment MUST be controlled by the admin.

**4.5 User Panel**

Registration
Create account
This allows the user to create new account and get registered into the system.
Input-output
•	Input: User will have to register/sign up.
•	Output: Confirmation of registration status and ID and password will be generated and mailed to the user.
•	Processing: All details will be checked and if any error is found then an error message is displayed else ID and password will be generated.
REQ-6: System MUST instantly deliver user ID and password.

**5. Other Nonfunctional Requirements **
**5.1 Performance Requirements** 

•	The system shall allow the users to access the library services 24 hours a day and seven days a week. 
•	In case of system failure, the problem should be resolved in less than 2 hours except for some exceptional cases.
•	The system shall respond to the user request in not less than two seconds from the time of the request submittal. The system shall be allowed to take more time when doing large processing jobs. 
•	Responses to view information shall take no longer than 5 seconds to appear on the screen.
•	It is expected that the database would perform functionally all the requirements that are specified by the university.
•	The system should accurately provide real-time information taking into consideration various concurrency issues. The system shall provide 100% access reliability.

**5.2 Safety Requirements**
•	The database may get crashed at any certain time due to a virus or operating system failure. Therefore, database backup is required
•	Both data and the software should be backed up periodically

**5.3 Security Requirements **
•	The developed database shall be secured enough
•	Unauthorized information modification or destruction shall be avoided
•	The non-repudiation and information authenticity shall be ensured
•	 The information shall be available to access and use all the time and with reliable access. Certainly, it must be true for those who have the right to access

**5.4 Software Quality Attributes** 
•	The Quality of the database shall be maintained in such a way so that it can be very user-friendly to all the users of the database
•	The system will be robust
•	If the connection between the user and the system gets broken prior to the request being confirmed or canceled the system shall enable the user to recover the complete request


**5.5 Business Rules **
Some general rules:
•	Student must be applied for the primary application for the seat of the BUP hall.
•	If a student is selected for the seat, then he has to maintain the next admission form.
•	Students of the hall have to follow some rules and systems which will be in the website.
•	If any student wants to leave seat of the hall, he has to follow the cancel admission rules.
6. Other Requirements 
Database Access
This system needs the access to the database to function properly.

Usability Requirements
Primarily the system shall allow the users to access the system from any mobile or web browser. The system might also be accessed from the phone using an android application. The system shall use an android application as an interface. Since all users are familiar with the general usage of the mobile app, no special training shall be required. The system shall be user-friendly which will make the system easy.









**Appendix A: Glossary **
Definitions, Acronyms and Abbreviations
The following are the list of definitions, acronyms and abbreviations used in this document and project:
•	User: Hall members of BUP hall assigned with id
•	Client: intended users for the software
•	SQL: Structured Query Language; used to retrieve information from a database
•	Laravel: is a PHP web application framework with expressive, elegant syntax
•	Interface: used to communicate across different mediums
•	IEEE: Institute of Electrical and Electronics Engineers
•	SRS: Software Requirement Specification
•	BUP: Bangladesh University of Professionals
