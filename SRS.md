# Software Requirements Specification for a patient information system for mental health care
**Prepared by**<br>

FAHMIDA ISLAM IREEN - 18511006 <br>
MAISHA TABASSUM - 18511016<br>
MD. APPEL MAHMUD PRANTO - 18511019<br>
MD. MUMIN UL BARI - 18511023<br>
MD. SAJJAD HOSSAIN SAWRAN - 18511026<br>
NAFIZ AL ASAD - 18511036<br>

**Bangladesh University of Professionals**<br>
**Software Testing and Maintenance (ICE4205)**<br>

# Chapter 1

## Introduction
A Patient Information System to support mental health care is a system for collecting, processing, analyzing, disseminating, and using information about a mental health service and the mental health needs of the population it serves. Most mental health patients do not require dedicated hospital treatment but need to attend specialist clinics regularly where they can meet a doctor who has detailed knowledge of their problems. The Patient Information System to support mental health care aims to improve the effectiveness and efficiency of the mental health service and ensure more equitable delivery by enabling managers and service providers to make more informed decisions for improving the quality of care. In short, an MHIS is a system for action, it exists not simply for the purpose of gathering data, but also for enabling decision-making in all aspects of the mental health system.

## 1.1 Purpose:
The main goal of the Patient Information System for Mental Health Care is-
* To provide management information that allows health service managers to assess performance against local and government targets
* To provide medical staff with timely information to facilitate the treatment of patients.
* Develop policies and comprehensive strategies for improving the mental health of populations.
* Use existing resources to achieve the greatest possible benefits
* Provide effective services to people in need
* Assist the people with mental disorders in all aspects of community life, thus improving their overall quality of life.
There are some international apps that can help with patient information like “appointment: Patient Health Records & Appointments (1)”.
## 1.2 Document Conventions
1. ER: Entity Relationship
2. This document will use the IEEE format. For clarity, acronyms and technical jargon, deemed
uncommon by the author, will be annotated and included in the glossary. The format for headings is as followed: Major headings are unbold 11pt font and concurrent headings in bold 11pt font. Sections are in the format of x, when x and y are real, positive integers.
## 1.3 Intended audience and reading suggestions
This document is intended for individuals directly involved in the development. This includes software developers, project consultants, and team managers and the end-users of this application who wish to read about what this project can do. The system should be of interest to:
* Health planners
* Government departments at federal, state/regional and local levels
* mental health professionals
* groups representing people with mental disorders
* representatives or associations of families and carers of people with mental disorders
* nongovernmental organizations (NGOs) involved or interested in the provision of mental health services
This document need not be read sequentially; users are encouraged to jump to any section they find relevant. Project testers can use this document as a base for their testing strategy as some bugs are easier to find using a requirements document. This way testing becomes more methodically organized.
## 1.4 Scope
A patient information system for mental health care is a medical information system that maintains information about patients suffering from mental health problems and the treatments that they have received. The nature of mental health problems is such that patients are often disorganized so may miss appointments, deliberately or accidentally lose prescriptions and medication, forget instructions, and make unreasonable demands on the medical staff. They may drop in on clinics unexpectedly. Sometimes it is quite hard to collect, analyze and use the information for the proper treatment. So, my objective is to solve these problems with help of technology in this sector.
In this software, Information should be collected from a variety of different mental health services. Information systems are also a tool to assist service providers with recording and monitoring the needs of individual service users; a means of reporting the interventions that are used will be provided and can be linked to the ongoing improvement of service quality. Also, effective monitoring of the clinical interventions that are used can be enabled.
## 1.5 Contact information/SRS team members
* Md. Appel Mahmud Pranto <br>
E-mail: amhpranto@gmail.com
* Nafiz Al Asad <br>
E-mail: nafizalasad007@gmail.com
* Fahmida Islam Ireen <br>
E-mail: fahmidaireen02@gmail.com
* Mumin Ul Bari <br>
E-mail: mumin4352@gmail.com
* Maisha Tabassum <br>
E-mail: maishatab16@gmail.com
* Md. Sazzad Hossain Sawran <br>
E-mail: sazzadsaranbup@gmail.com
## ## 1.6 Reference
[1] https://play.google.com/store/apps/details?id=com.mls.mlspatient

# Chapter 2

## Overall Description
##2.1 Product Perspective
This project focuses on storing medical information that maintains information about patients suffering from mental health problems and the treatments that they have received. By using this system a mental health specialist can attend to a patient easily by knowing what the patient is suffering from as well as what medication he is on.
The main purpose of this system is to normalize the accessibility of the patient information to the doctors and all others dealing with the patient, in order to ensure his/her fast, efficient and effective treatment as well as ensuring the security of the information.
* The system supports data summaries so that doctors who have not previously met a patient can quickly learn about the key problems and treatments that have been prescribed.
* To access patient information easily.
* To Secure doctor-patient confidentiality by ensuring the security of the information.
* To provide accurate information if a mental health specialist needs to attend to a new patient.
* Stores patient’s previous health record as well as their family background (whether the problem is genetical)
* To provide clinical safety and cost containment.
## 2.2 Product Functions
➢ Registration: <br>
At first, a new patient must be registered in order to store his/her information.<br>
➢ Login:<br>
An already registered patient can OR any doctor/staff related to the treatment of the patient can log in to access the information.<br>
➢ Verification:<br>
Contacts numbers and all other information will be verified by the admin. Then who registered can log in with their mobile number and password.<br>
➢ Search:<br>
Any verified person can search any patient information. By using patient’s name OR mobile number as keywords.<br>
➢ Edit:<br>
All the users will get the option to edit their profiles. For: if there is a change in patient’s
Medications or any change in treatment can be edited on the system.<br>
➢ Delete:<br>
The users will get the option to delete their profile if the patient is cured or transferred to another mental health care centre.<br>
## 2.3 User Environment
| Particulars | Client System | Server System |
| --------------- | --------------- | --------------- |
| Operating System | Windows10/Linux 18.0.4 | Linux |
| Processor | Processor | Intel Core i5(7th Gen),3.8GHz |
| Hard Disk | 40GB | 100GB |
| RAM | 2GB | 512GB |
## 2.4 Design/implementation constraints
There are lots of limitations to this software. These are given below: <br>
➢ Difficult to securing doctor-patient confidentiality.<br>
➢Difficult to maintain the information stored in the system up to date.<br>
➢Difficult to prevent any mix up in a patient’s information.<br>
➢Difficult to verify the information on the system is true or not.<br>
# Chapter 3

## External Interface Requirements
## 3.1 User Interface
The user interface should be designed in a user-friendly manner and easily interact with the different functions without any problem. The user follows that event when he/she try to interact with software :
1.	Starting page provide two-button first one is the login button and the second one is the registration button.
2.	A new user needs to register so the registration page asking some information about using some are required (*) and some are not.
A new user needs to fill up that information: <br>
* Name * <br>
* Age * <br>
* Gender * <br>
* Blood Group <br>
* Phone Number * <br> 
* E-mail address
* The mental problem he/she faced * <br>
* Password * <br>
3.	After sign up server sends the new user a verification code in their phone number to check the authentication of the user
4.	The old user interacts with the login page he/she enter the phone number and the password.
5.	Every time when the user enters his/her profile he/she received a verification code for authentication purposes.
6.	After login user only can edit or update his/her own information
7.	Administrator login section an admin can search any user information by his/her name or phone number.  Admin can delete and edit the patient information if need. 

## 3.2 Hardware Interface
To interact with software users need a hardware interface. Various hardware components are combined to create an interface for this interaction. The Hardware Components are :
1.	OS: Windows XP,7,8,10
2.	Monitor 
3.	Hard Disk: 70 GB
4.	RAM: 1GB
5.	Keyboard: Standard QWERTY Keyboard
6.	Mouse: Standard Two buttons Mouse

## 3.3 Software Interface
Software requirements for the end-user are below : 
1.	Language Support: Java language
2.	Back End support: SQL Server

## 3.4 Communication Protocols and Interface 
Communication interfaces and protocols complete this requirement and successfully run the software.
1.	Interface: Windows operating system  or Linux System
2.	Protocols: It’s a web-based software application so for the security of user data and secure browsing use HTTPS protocol. Use SSL for encrypted data transmission.

# Chapter 4
## System Features
## 4.1 Patient Management
### 4.1.1 Description
Keeping records of all the patients is an important feature. Because when a patient arrives, the system must know about his/her previous mental health issue, treatments they were going through so that the system does not make any mistake while searching and providing service to the patient. All patients have to be registered. It will be easy to provide medical treatment to registered mental patients. When a patient will come for treatment, the authority of mental health care will search the history of that patient in their database and then they will provide medical treatment to that patient according to his/her previous treatment history. Authority could keep a separate account for every mental patient and data of every mental patient will be stored in their database. The system keeps track of all this information of a patient in the centralized database. This database can be maintained and managed by the admin. So, the system is designed in such a way that it will ensure time-consuming treatment and validation and security for both the donor and patient.
### 4.1.2 Action/Result
This feature adds authentication to the system. By keeping all the records of the patients, the admin can search every patient’s history easily and as their previous records will also be recorded, it will reduce time to provide treatment to patients. Also, patients will feel safe as they can have all the knowledge about their treatment history.
### 4.1.3 Functional Requirements
• Registration: Here every patient will register themselves by giving their name, blood group, contact number, age, gender, address, history of previous treatment. 
• Login: After registration to enter this system all the users will have to log in with the proper username and password. 
• Search: Here patient can check their previous mental treatment according to a doctor who gave them treatment. 
• Help: Patient will get help option to get any kind of help from admin. 
• Report: Patient will get report option to report any kind of problem or anything they want to report
## 4.2 Doctor Management
### 4.2.1 Description
Mental Health Care Patient Management System is an information system that is intended for use in clinics. The Authority of clinics needs to store information about their doctors. Keeping records of all the doctors is another important feature. Every doctor is not available at any time. So, Clinics need to record their available time for giving treatment to patients. In this section, Clinics will provide a separate account to every doctor and all information of doctors will be stored in their database. Admin can go throw all doctors accounts. Every doctor personal account will be linked with their patient account as a doctor can monitor his/her patient condition easily.
### 4.2.2 Action/Result
This feature adds authentication to the system. When the patient will come to the clinic, the admin can easily provide a doctor to the patient. A doctor can always monitor his/her patient easily throw this section and this is a very impactful section.
### 4.2.3 Functional Requirements
* Registration: Here every doctor will register themselves by giving their name, blood group, contact number, age, gender, address, specific expertise region.
* Login: After registration to enter this system all the users will have to log in with the proper username and password. 
* Search: Here doctors can check their patient’s profiles and can monitor patients.
* Help: Doctor will get help option to get any kind of help from admin. 
* Report: Doctor can easily make reports for patients.
## 4.3 Stuff Management
### 4.3.1 Description
The system keeps a database of the staff working in the Clinic. The database stores the necessary information such as name, id, work sector, salary, attendance, working period etc. The staff are a very important part of any organization. To maintain the administration and security, it is necessary to collect and update the staff database.
### 4.3.2 Action/Result
The admin can easily find out which staff is working in which sector and it is very useful to assign tasks for the staff. Also, the staff can acknowledge their duties and work accordingly.
## 4.3.3 Functional Requirements
• Search: The admin will get a search option where he can search for a particular sector and find out which staff was handling that sector. 
• Task Assignment: The admin can assign tasks to the staff. 
• Help: User will get help option to get any kind of help from the staff.
## Bill Management
### 4.4.1 Description
This feature will be managed by the Clinic authority. A  receptionist of the clinic will do this task. He/She will make the bill paper for the patient. This bill history will be stored in the database of the clinic according to the patient. The patient will get a copy of the bill in his/her respective account. For digital money transfer, the admin of the system will add a special feature to transfer money without cash. 
### 4.4.2 Action/Result
This feature is very important for both the clinic side and the patient side. For this feature, the clinic can browse the previous bill history of the patient and the patient could also see his/her previous bill history in the respective clinic.
### 4.4.3 Functional Requirements
Search: The admin will get a search option where he can search any patients bill history.
Help: User will get help option to get any kind of help related to the bill from admin.
## Other Nonfunctional Requirements
## 5.1 Performance Requirements
* Response Time: The system shall give responses in 1 second after checking the patient's information.
* Capacity: The System must support 1000 people at a time.
* User-interface: The user-interface screen shall respond within 5 seconds.
Conformity: The systems must conform to the Microsoft Accessibility
## 5.2 Safety Requirements
Humans are error-prone, but the negative effects of common errors should be limited. E.g., users should realize that a given command will delete data, and be asked to confirm their intent or have the option to undo it.
## 5.3 Security Requirements
* Patient Identification: The system requires the patient to identify himself /herself using PHN
* Login ID: Any user who uses the system shall have a Login ID and Password.
* Modification: Any modification (insert, delete, update) for the Database shall be synchronized and only by the administrator in the ward.
* Front Desk staff Rights: Front Desk staff shall be able to view all information in HPIMS, add new patients to HPIMS but shall not be able to modify any information in it.
* Administrators Rights: Administrators shall be able to view and modify all information in HPIMS.
## 5.4 Software Quality Attributes
There are some software quality attributes:
* Robustness: Good quality of the framework produces robust, it's necessary for maintaining patient satisfaction. Bug-free software which contains all necessary requirements for customer satisfaction.
* Reliability:  How general the form generation language is Simplicity vs. functionality of the form language= Speeds up from development but does not limit functional. Patients information should be reserved and cant leak outside. The doctor should be reliable so that patient can trust him/her and share his/her problems fearlessly.
* Availability: The system shall be available all the time. If a patient needs an emergency situation then the doctor needs to be available.
* Reusability: Is part of the code going to be used elsewhere= produces simple and independent code modules that can be reused. Any kind of book for improving mental health should be preserved for reuse.
* Maintainability: Back-Up The system shall provide the capability to back up the Data Errors . The system shall keep a log of all the errors. All data of patients should be backed up.
## 6.	Other Requirements
* Accuracy: System’s capability in a real-world environment should be in a higher rank.
* Security: Security should be maintained tightly

# Appendix A
## Glossary
**SRS:** A software requirements specification (SRS) is a document that describes the software system that will be produced. The software requirements specification puts out functional and non-functional requirements, as well as a set of use cases that explain how the software should interact with the user for a flawless interaction.