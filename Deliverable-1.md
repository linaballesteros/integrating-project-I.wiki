# Deliverable 1: Project definition and Software Requirements Specification
## Content

* [1. Introduction](#1-introduction)
* [1.1 Purpose](#11-purpose)
* [1.2 Scope](#12-scope)
* [1.3 Product Overview](#13-product-overview)
  * [1.3.1 Product Perspective](#131-product-perspective)
  * [1.3.2 Product Functions](#132-product-functions)
  * [1.3.3 User Characteristics](#133-user-characteristics)
* [1.4 Definitions](#14-definitions)
* [2. References](#2-references)
* [3. Specific Requirements](#3-specific-requirements)
  * [3.1 External Interfaces](#31-external-interfaces)
  * [3.2 Functions](#32-functions)
  * [3.3 Usability Requirements](#33-usability-requirements)
  * [3.4 Performance Requirements](#34-performance-requirements)
  * [3.5 Logical Database Requirements](#35-logical-database-requirements)
  * [3.6 Design Constraints](#36-design-constraints)
* [4. Video](#4-video)
* [5. Project Management](#5-project-management)


----------------------

# 1. Introduction

## 1.1. Purpose
The purpose of the software to be specified is to create a comprehensive and efficient lost and found objects management system for EAFIT University. The software is being developed to address the significant issue of lost and found items on the university campus. Its primary objective is to provide a user-friendly platform where students, faculty, staff, and visitors can claim found items facilitating the timely and successful reunification of lost possessions with their rightful owners. The software aims to streamline the process of reporting and managing lost and found items, reduce the stress and inconvenience caused by lost belongings, and promote a culture of responsibility and care within the university community. Additionally, the software seeks to leverage data analytics to gain insights into lost and found patterns, optimize resource allocation, and continuously improve the platform's effectiveness and user experience.
## 1.2. Scope

The product to be produced is a Lost and Found Objects System for EAFIT University called SeekU. The Lost and Found Objects Management System will consist of two main components:
 
* **Lost Objects Posting System:** This component will be used by the university's security department to post information about lost items. The security department will enter detailed descriptions of the lost objects, including item type, color, unique identifiers (if available), date and location of loss, and relevant contact information. The system will enable efficient data entry, organization, and retrieval of lost item records.
 
* **Lost Item Claim System:** will be designed to enable users (students, faculty, staff, and visitors) to initiate claim requests if they believe a published object matches their lost item.
 
Users who find objects matching the published lost items can use the system to submit claim requests. They will provide details about the found item, including a description, date and the location of loss, and any relevant identifying features, taking into account that this information is expected to be provided through a form with security questions that the user must complete.

The Lost Item Claim System will facilitate communication between the claimant and the university's security department, streamlining the process of verifying the claim request and coordinating the retrieval of the claimed item.

Upon receiving a claim request, the security department will carefully examine the provided information and cross-check it with the details of the corresponding lost item posting. If the information aligns, the security department will proceed with the necessary steps to reunite the lost item with its rightful owner. For this, the user must go to the lost and found site and show their claim request to continue with the process.

In cases where multiple claim requests are received for a single published lost item, the Lost Item Claim System will prioritize the earliest submission while ensuring thorough verification before confirming ownership.
Additionally, the system will provide updates to claimants on the progress of their claim requests.

Benefits: The Found Objects Reporting System will significantly improve the lost item retrieval process by facilitating swift and organized claim requests. It will foster a sense of trust and accountability within the university community, encouraging users to actively participate in reuniting lost belongings with their owners. Additionally, the system's transparency and efficiency will reduce the workload on the security department, allowing them to allocate resources more effectively. Complementing the above, it will provide greater comfort to the user by being able to search for lost objects from their mobile device without having to go to the physical site, wasting time and energy while the security department finds the record of their item.

Objectives and Goals: The primary objective of the Found Objects Reporting System is to enhance the lost and found service at Universidad EAFIT by presenting an appealing proposal that combines technology and innovation to improve the existing lost and found system managed by the university's security department.

The project goals are:
* Present a useful and viable product that will be preserved over time
* Contribute to the digitization of university processes and systems
* Improve the efficiency and accuracy of the verification process for claim requests.
* Transform communication between claimants and the security department to facilitate seamless coordination.
* Provide a quality service made by students and for students 

## 1.3 Product Overview
### 1.3.1. Product Perspective
_**a) System Interfaces:**_

The Lost and Found Objects Management System will be connected to the management data of the EAFIT University campus (blocks, common areas, schedules, etc.). This includes integration with user authentication and authorization modules, allowing only authorized users (students, faculty, staff, security personnel) to access and interact with the lost and found platform. In other instances, the system will also be connected to a database interface, which will store the information of the users, lost objects, claim requests, among others.

_**b) User Interfaces:**_

The system will offer user-friendly web interfaces accessible via standard web browsers. Users will interact with intuitive forms to report lost items, initiate claim requests for found items, and view the status of their interactions, history of claimed objects, claim complaints and statistical reports, as well as account authentication, provision of personal data, filling in forms and security validation interfaces. The user interface will prioritize simplicity, efficient data entry, and clear communication of process steps.
 
_**c) Hardware Interfaces:**_

The Lost and Found Objects Management System will run on standard hardware infrastructure, including web servers and database servers. The system will be designed to ensure efficient utilization of hardware resources, minimizing latency and ensuring responsive user interactions. No hardware interfaces external to the pc will be used.
 
_**d) Software Interfaces:**_

The System will work with software interfaces such as Firebase, a database that offers different Google services and tools such as Analytics to obtain a unified view of user behavior in the application and website, in addition to generating statistical reports (taking note that you must work with data analysis for the project). For the backend part, since the project is web, Django will be used, which will allow us to host the server with Python, manage the logic of the program, interact with the database and process requests. In this same sense, HTML, CSS and JavaScript will be used in the frontend part (customer view) structuring the web content, design, visual elements and navigation. It will also follow some of the standard web protocols (HTTP/HTTPS) for communication between the user's device and the system's servers.
 
_**e) Communications Interfaces:**_

The Lost and Found Objects Management System will communicate over standard internet protocols, featuring a responsive design, ensuring that user interfaces are optimized for various screen sizes and devices. Whether accessed from a desktop computer, laptop, tablet, or smartphone, the system's interfaces will adapt seamlessly to provide an optimal user experience. The system will also support email notifications, sending updates to users about their lost item reports, claim requests, and interactions with the security department using APIs and frameworks that allow communication with the user and the administrator.
 
_**f) Memory:**_

The system's memory requirements will depend on factors such as the number of concurrent users, the size of the database, and the complexity of data handling. Adequate memory allocation will be ensured for efficient data processing, caching, and user interactions.

_**g) Operations:**_

The Lost and Found Objects Management System will prioritize efficient and optimal user interfaces within its functionalities. The security department will have administrative access to manage lost data and verify claim requests. Regular maintenance operations, including database backups and software updates, will be done to enhance the overall user experience. Design principles will be employed to ensure that users can easily accomplish their tasks with clarity and efficiency.

_**h) Site Adaptation Requirements:**_

The Lost and Found Objects Management System will be designed to adapt seamlessly to the university's lost and found collection system. It will be compatible with various devices and screen sizes, ensuring a consistent user experience across desktops, laptops, tablets, and smartphones. The system's interfaces will support localization to accommodate multiple languages as needed.

### 1.3.2. Product Functions

**System Capabilities:**

The Lost and Found Objects Management System encompasses a range of major system capabilities that address the needs of both users and the university's security department. These functions are designed to streamline the process of reporting lost items, initiating claim requests, and facilitating efficient communication between users and the security department. The system's functions are subject to certain conditions and constraints that ensure optimal performance and adherence to privacy and security standards.
 
**1. Lost Item Reporting:** The security department can submit detailed reports about items they have lost, providing limited information of the item. The system enables users to quickly and accurately document lost items to initiate the recovery process.
 
**2. Claim Request Initiation:** For items that could match to owner’s lost items, users can initiate claim requests through the system. They provide details about the found item, which are then verified by the security department to facilitate the successful return of lost belongings. These details will be handled through security questions that the user must answer in order to claim their object.

**3. Security Department Interaction:** The security department has administrative access to manage lost data, verify claim requests, and coordinate the reunification of lost items with their owners. The system's interface empowers security personnel to efficiently process claims and communicate with users.

**4. History of Retrieved Items:** Users have the ability to view a history of items that have been successfully retrieved through the system. This feature allows users to track the outcomes of their reported lost items and gain insights into the system's effectiveness.

**5. Claim Complaints:** In cases where users believe that their claimed item has been wrongly assigned to someone else, they can initiate claim complaints. This functionality prompts the security department to review the situation and make necessary adjustments to ensure accurate reunification.

**4. Real-time Updates:** Through the use of web sockets and notifications, users receive real-time updates on the status of their lost item reports and claim requests. This ensures timely communication and transparency throughout the process.

**6. Statistical reports:** This tool empowers security personnel to generate comprehensive statistical reports, offering valuable insights into lost items across campus:

- _Lost Item Hotspots:_ Statistical reports highlight specific locations on campus where users most frequently report lost items. This data aids in allocating resources and organizing awareness campaigns in high-traffic areas.

- _Item Category Trends:_ The system generates reports on the types of items commonly reported as lost. This information allows the security department to focus awareness efforts on frequently lost categories.

- _Awareness Campaigns:_ Administrators can leverage statistical insights to create targeted awareness campaigns, educating the university community about the importance of responsible item handling and reporting.

**7. User Authentication and Login:** Users can securely create accounts and log in to the system. User authentication ensures that only authorized individuals can access the system's functionalities. This feature safeguards user data and interactions.
 
**Conditions and Constraints:**
 
**1. Privacy Protection:** User privacy is paramount. The system enforces strict data protection measures, allowing access to sensitive information only to authorized individuals. User information is handled in accordance with relevant privacy regulations.
 
**2. Data Accuracy:** The system relies on accurate data entry by both users reporting lost items and the security department posting lost data. Ensuring data accuracy is crucial for successful reunification of lost items.

**3. Resource Availability:** System performance depends on the availability of resources, including server capacity and network connectivity, as well as availability of the security department. Adequate resources are allocated to maintain efficient operations.

**4. Security Measures:** The system employs security protocols to prevent unauthorized access, data breaches, and fraudulent claims. Multi-factor authentication and encryption are used to safeguard user data.

**5. Scalability:** The system is designed to scale according to usage demands. As the number of users and data entries increases, the system maintains responsiveness and reliability.

**6. Browser Compatibility:** User interfaces are designed to be compatible with modern web browsers across various devices and screen sizes. Compatibility testing ensures consistent user experiences.

### 1.3.3 User Characteristics

**1.	Basic Reading Skills:** users need to know how to read because this will allow them to understand questions and instructions presented in the platform.

**2.	Multi-Choice question proficiency:** All the users need to have some experience fulfilling this type of form to upload and claim objects.

**3.	Color recognition:** users need to be able to accurately recognize colors, some conditions like color blindness could affect the interpretation of the information.

**4.	Map-Reading Skills:** users need to know how to interpret maps, in this case, EAFIT map to approach our automated statistical report, both cases, users and the security department of EAFIT.

**5.	Affiliation with EAFIT University:** users need to be EAFIT user with a valid email for accessing the platform.

**6.	Languages:** users must understand either Spanish or English because the platform is available in these both languages.

**7.	Basic Numeracy Skills:** security workers should have basic numeracy skills, including an understanding of number comparisons, data analysis diagrams, and percentages. This will allow them to understand the statistical report and improve the security in some parts of the campus.

### 1.3.4 Limitations

**1.** The platform must apply data protection and privacy regulations to ensure the safeness of user information.

**2.** The software must be optimized for both high-end and low-end computers and devices, using efficient programming practices and a non-SQL database. Database searches should be implemented using a database query language to ensure speediness.

**3.** The software should handle parallel operations, allowing several users to search for objects at the same time, also accommodating searches while security workers upload new objects.

**4.** The platform must record and store information about the person who claimed an object. This data will be used to locate people in case of a claim complaint.

**5.** Users should have the ability to change their passwords on the platform to provide control over their accounts.

**6.** The software should incorporate standard signal handshake protocols, such as XON-XOFF and ACK-NACK, to ensure reliable and error-free communication between different system components.

**7.** The platform should implement access controls to ensure that objects are not exposed to the general public. Only the objects related to a user's search and correctly answered claim requests should be visible to them.

## 1.4 Definitions
**1. Admin:** the developers of the platform and security supervisor.

**2. Statistical Report:** It is the data analysis report we will provide to the security department to know the places where people lose most objects.

**3. Claim complaint:** when a person realizes his/her object has been claimed for another person they can send a claim complaint to verify the real owner of the object.

**4. Security user:** the security users are the security guards that upload the lost object information.

**5. History:** a database where we can see the claimed objects and the person who claimed them, just the person who is verified as the owner of the object, and admins can see it.

**6. User:** a person who accesses to platform for asking for, searching for, and claiming their objects.

**7. Object:** things that are taken to the Objetos Perdidos department. Between the attributes, we can find a form (description). It is made to verify the owner of the object.

**8. Lost and Found Objects (System):** The web page we are developing.

**9. Claim Request:** When a person is verified as the owner of an object. He/ She can send a claim request to recover the object.
## 2. References
![image](https://github.com/linaballesteros/integrating-project-I/assets/140930095/1a8d3bb3-c9a8-4bcd-9197-b95216f07f1e)
![image](https://github.com/linaballesteros/integrating-project-I/assets/140930095/7cf62bff-18ed-4b87-b2b0-f74a945aaa9b)

- Time wasting: when a person goes to lost objects has to search for between all the lost objects in the room selected to store the objects. That is a waste of time because they are betting the object was taken to the Lost and Found office.	
- Lack of security: when a person claims an object can give false information, for instance, their ID, and easily steal the object. 
- Lack of decreasing: the people do not know what objects are most likely to lose in some part, if they know what objects are more likely to be lost they can avoid losing them before getting to the place.
-------------------
# 3. Specific Requirements
## 3.1 External Interfaces

### 3.1.1 User Interfaces:
- [EI01] The system shall show the forms of claim requests towards front-end development allowing user use the platform similarly to Google forms (2022 format).
- [EI02] When the system is showing the information, it shall show it using complete rows because that will let people verify the complete information about the object.
- [EI03] When an user wants to search for an object, the web-page should show the searching bar on the top of the screen because Google Chrome and Safari Desktop, because the most used browsers approach this system (until 2023), then people will be more used to this habit than for others positions of the searching bar. 

### 3.1.2 Database:
- [EI04] The system shall store the information of the users and objects information (stored and claimed) into a database using Firebase.
### 3.1.3 E-mail verification:
- [EI05] After the registration of a user, the system should send an email verification to avoid people external to EAFIT looking for object to steal them.
### 3.1.4 Object uploading system:
- [EI06] When a security worker wants to register a new object in the platform, the system shall show the forms questions to the security worker towards the selected phone to create content in the platform to keep control of the information in the platform. 

## 3.2 Functions
| Code     | Requirement                                                                                                                                                                                                                                                                                               |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [RF01]   | If a logged EAFIT member wants to know if a lost object is in the platform, then the system shall provide the member with the ability to search objects using a searching bar.                                                                                                                                                            |
| [RF02]   | After a logged EAFIT member found the object, the system should provide the member with the ability to fill out a form with stored questions from the database about the object.                                                                                                                                        |
| [RF03]   | When any logged EAFIT user taps the option “statistical report” on the main menu, the system should provide the user with the ability to know which are the most lost objects on campus, specifying certain places or blocks on campus using a map of EAFIT.                                                             |
| [RF04]   | When entering the web application for the first time and tapping the option “sign up”, the system should provide the EAFIT member with the ability to create an account by filling out char-fields with labels: e-mail, password, and cell phone number.                                                              |
| [RF05]   | After the EAFIT member fulfilled the sign-up form, the system shall verify the given e-mail given by the EAFIT member ends with “@eafit.edu.co”.                                                                                                                                                                   |
| [RF06]   | After verifying the email, the system should send an email to the given email with a link to verify the email is real.                                                                                                                                                                                           |
| [RF07]   | If the EAFIT member clicks on the given verification link then, the system shall store the user in the database.                                                                                                                                                                                                 |
| [RF08]   | When a security worker is logged, the system shall provide the security worker with the ability to upload an object to the web by creating a claim request form about basic data of the object using stored templates.                                                                                               |
| [RF09]   | When an EAFIT member taps “log in” on the default page, the system should provide the member with the ability to fill out his email and password to access his account.                                                                                                                                                 |
| [RF10]   | After the user fulfilled the log-in form questions, the system shall look for the given data in the database (object user) and let the user enter the web page if the data is found. Otherwise, the system should provide a message error to the user telling him he is not registered in the platform.                                          |
| [RF11]   | If a logged EAFIT member selects “notify me” when searched for a lost and non-found object, then the system should send an email to the member telling the object was found in the moment the object is uploaded.                                                                                                 |
| [RF12]   | If any logged EAFIT user taps the option “feed” in the main menu, then the system could provide the user with the ability to see a history of returned objects and the information of the person who claimed it in the web at real time.                                                                              |
| [RF13]   | If any logged EAFIT user taps the option language on settings, then the system could provide the user with the ability to change the language between Spanish-English on the web.                                                                                                                                    |
| [RF14]   | If an EAFIT member is logged, then the system could provide the user with the ability to organize and classify lost items efficiently on the web for more than one type of object using tags and a category system.                                                                                                |
| [RF15]   | The system could assign rewards or incentives to the user account of the person that returned the lost object to the security worker for encouraging returning lost items.                                                                                                                                                  |
| [RF16]   | If an object has been on the system for more than two weeks and the owner has not reclaimed it yet, then the system could remove the object from the database and alert the security department to document it elsewhere, like in a spreadsheet.                                                                     |
| [RF17]   | If an EAFIT member looks for more than 20 objects with incorrectly filled out claim requests in less than a week, then the system should mark the member as suspicious.                                                                                                                                              |
| [RF18]   | If an EAFIT member is marked as suspicious, then the system should alert the security department telling the email of the member, the number of objects, and the period of time the member has been searching for the objects.                                                                                      |
| [RF19]   | If a logged EAFIT user enters settings, then the system should provide the user with the ability to switch the theme of the web app between dark and light.                                                                                                                                                     |
| [RF20]   | The system should notify the vigilancia EAFIT notification center with the users that have submitted the claim request for the same object.                                                                                                                                                                       |
| [RF21]   | If a logged security worker taps “notification center”, then the system should provide the security worker with the ability to see messages about extraordinary events (suspicious behavior and many people claimed the same object).                                                                         |
| [RF22]   | When an EAFIT member sends a claim request correctly, the system shall give the id of the object to the member for claiming the object at Lost and Found office.                                                                                                                                                 |


## 3.3 Usability Requirements

| Code | Requirement | Definition |
| ------------ | ------------ | ------------ |
| [UR001]      | Effectiveness Requirement   | If a user wants to search for a lost object, the system shall ensure that a minimum of 85% of users can successfully complete the search and retrieve relevant details about the object within three minutes of initiating the search. |
| [UR002]   | Efficiency Requirement    | The system should provide users with an intuitive interface for applying and adjusting filters to refine their search for lost objects. Users should be able to modify filter settings and reapply them without requiring more than four interactions (clicks or taps) on average.    |
| [UR003]    |  Satisfaction Requirement  |  User satisfaction surveys should consistently yield a score of at least 4.0 out of 5 in terms of ease of use, clarity of provided information, and overall satisfaction with the experience of searching for and retrieving lost objects.  |
| [UR004] |  Contextual Adaptability Requirement   |  The system should ensure optimal readability and usability across various screen sizes and resolutions, both on desktop and mobile devices, to accommodate different usage contexts.|
| [UR005] |  Error Handling and Recovery Requirement  | The system shall provide clear and informative error messages whenever a user enters invalid search criteria or experiences connectivity issues. These error messages should guide users on how to correct the issue and continue using the system seamlessly. | 
| [UR006]   | Response Time Requirement  |  The system shall respond to 90% of search queries and user actions, such as applying filters or viewing object details, within 2 seconds of user interaction to ensure a prompt and responsive user experience.  |
|  [UR007]     |   Navigation and Orientation Requirement   |  The system shall offer a consistent and intuitive navigation structure that allows users to easily navigate back to previous screens or steps within the application. |


### 3.4 Performance Requirements

| Code | Requirement | Definition                                                                                                                                                                     |
| --------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [RP001]   | Simultaneous User Support Requirement     | The software system must be capable of supporting a minimum of 50 simultaneous users accessing the lost and found platform at any given time. This ensures that multiple users can interact with the system without experiencing significant delays. |
| [RP002]   | Data Handling Requirement                | The software system should efficiently manage and handle lost object information, including item descriptions, images, and associated details. The system must be able to store and retrieve a minimum of 500 distinct lost object records without a noticeable decrease in response time. |
| [RP003]   | Transaction Processing Requirement       | The system must handle a minimum of 30 search queries, lost object claims, and updates per minute during regular usage periods. This ensures that users can perform their desired actions without encountering excessive delays. |
| [RP004]   | Peak User Load Requirement               | The system should be designed to accommodate peak usage scenarios, such as the start and end of academic terms or events. It must handle a 30% increase in simultaneous users compared to typical usage patterns. |
| [RP005]   | Data Synchronization Requirement         | When a lost object's status or availability changes in real time, the system must synchronize this information across all user interfaces and devices within 10 seconds. This ensures that users receive accurate and up-to-date information. |


### 3.5 Logical Database Requirements
_**a) Types of Information Used by Various Functions:**_

* Lost Object Information: The database must store details such as object name, description, category, image, location where found, and date/time of submission. This information is used by users to search for lost objects.
* User Information: The database must store user profiles, including names, contact information, and login credentials. This information is used for user authentication and to associate lost object claims with users.
* Claim History: The database must record the history of claims made by users for specific lost objects, including timestamps and user identifiers. This information allows for transparency and accountability in the claims process.
* Administrator Information: The database should store administrator profiles, including login credentials and authorization levels. This information is used to manage and oversee the lost and found system.
* Object Categories: The database should include predefined categories for lost objects, allowing users to easily categorize and search for items.

_**b) Frequency of Use:**_

* Lost Object Information → Accessed frequently when users search for and claim lost objects.
* User Information → Accessed during user login and when associating claims with users.
* Claim History → Accessed when reviewing the history of claims for specific objects.
* Administrator Information → Accessed during administrator login and for managing the system.
* Object Categories → Accessed when users categorize lost objects during submission.

_**c) Accessing Capabilities:**_

* Lost Object Information → Users can view details and claim objects; administrators can manage and update object statuses.
* User Information → Users can access their profiles; administrators can manage user accounts.
* Claim History → Users can view claim history for objects they've claimed; administrators can monitor claim activities.
* Administrator Information → Administrators can access and manage their profiles.
* Object Categories → Users can select categories when submitting lost objects.

_**d) Data Entities and Their Relationships:**_

* User and Lost Object → Users claim lost objects; one-to-many relationship.
* Administrator and Lost Object → Administrators manage lost objects; one-to-many relationship.
* Lost Object and Category → Lost objects are categorized; many-to-one relationship.
* User and Claim History → Users have claim history; one-to-many relationship.

_**e) Integrity Constraints:**_

* User Email → Must have a valid domain format.
* Object Price → Must be a non-negative value.
* Object Quantity → Must be a non-negative value.
* Category → Must be selected from predefined options.
* User Password → Must be a unique combination of letters and numbers.

_**f) Data Retention Requirements:**_

* Objects with Offensive Claims → Offensive claims will be removed.
* Inactive Users → User accounts inactive for over a year will be deleted.
* Discontinued Objects → Data of discontinued objects will be removed.

### 3.6 Design constraints

| Code      | Constraint                               | Definition                                                                                                                                                                     |
| --------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [DC001]   | Technology Stack Constraint              | The system must be developed using the technology stack of Python, Django, and Firebase, as specified. No other programming languages or frameworks are permitted for the core development of the application. |
| [DC002]   | Integration with Legacy Systems          | The system shall incorporate an existing user authentication system used by the university, ensuring seamless integration and a unified login experience for users. The design must accommodate this legacy authentication process. |
| [DC003]   | Data Security and Privacy Compliance     | The system design must adhere to data security and privacy regulations, such as GDPR or any local data protection laws, to ensure the protection of user information and data. |
| [DC004]   | Web Accessibility Standards             | The system's design and user interface must adhere to Web Content Accessibility Guidelines (WCAG) 2.0 AA or higher to ensure accessibility for users with disabilities. |
| [DC005]   | User Experience Consistency             | The system's design must maintain a consistent visual and navigational experience across different sections of the application, ensuring a coherent and user-friendly interface. |
| [DC006]   | Cloud Hosting Constraint                | The system must be hosted on Firebase hosting, leveraging its infrastructure for scalability and reliability. Alternative hosting platforms are not permissible. |
| [DC007]   | Mobile Responsiveness                   | The system's design must be responsive, adapting seamlessly to different screen sizes and orientations, including mobile devices, tablets, and desktops. |
| [DC008]   | User Interface Customization            | The system design must allow users to customize the appearance of the user interface, including theme colors and font sizes, to enhance user comfort and preference. |
| [DC009]   | External API Integration                | The system must integrate with the university's existing notification system API for sending alerts and notifications to users about found objects, claims, and system updates. |
| [DC010]   | Database Structure Constraint          | The system design must follow the structure and schema guidelines provided by Firebase, ensuring efficient data storage and retrieval. |

# 4. Video
- Video Link: https://youtu.be/A4l1q70F9aE
# 5. Project Management
- See [Backlog](https://github.com/users/linaballesteros/projects/1)
- See [Weeklys](https://github.com/linaballesteros/integrating-project-I/wiki/Weeklys)
## Retrospective 

_*What should we continue to do (best practices)?*_

* Regular Communication: We should continue our practice of having regular communication through weekly meetings. Sharing updates, progress, and challenges helps us stay aligned and informed about each other's contributions.

* Documentation: Our commitment to documenting our project requirements, code, and decisions has been beneficial. This practice should be continued to ensure clarity and knowledge transfer within the team.

* Version Control: Our use of GitHub for version control has been effective. We should continue to rigorously track changes and use branches to manage development tasks.

* Collaborative Problem-Solving: The way we collaborate to overcome challenges and bottlenecks has been productive. This collaborative problem-solving approach should be maintained to leverage our collective skills.

* User-Centered Design: Our focus on user experience and design consistency has been valuable. We should continue to prioritize creating an intuitive and visually appealing interface for our users.

_*What should we start doing (process improvements)?*_

* Code Reviews: We should start implementing regular code reviews within the team. This will help ensure code quality, identify potential issues early, and share knowledge among team members.

* Automated Testing: Introducing automated testing into our workflow will enhance code reliability and reduce the risk of introducing bugs during development.

* Task Tracking: We should start using a project management tool to track tasks, assign responsibilities, and monitor progress. This will provide a clearer overview of our project's status.

* Early Integration: We should begin integrating our individual components early in the development process to identify integration issues sooner and facilitate smoother collaboration.

* External Dependencies Management: We should establish a process for managing external dependencies, including regular updates and handling any issues that may arise from these dependencies.

_*What should we stop doing (process problems and bottlenecks)?*_

* Overlooking Database Performance: We need to stop overlooking potential performance issues in our database queries. We should proactively optimize queries to ensure efficient data retrieval and processing.

* Inadequate Task Breakdown: We should stop inadequately breaking down tasks, which has led to confusion and inefficiencies. We need to improve task granularity for better task distribution and tracking.

* Assuming Knowledge: We should stop assuming that everyone is familiar with certain concepts or technologies. Instead, we should openly discuss and share knowledge to ensure a shared understanding.

* Delayed Issue Resolution: We should stop allowing issues or obstacles to persist without timely resolution. Promptly addressing challenges will help us maintain a smooth development process.

* Inconsistent Code Styling: We need to stop inconsistencies in code styling and adhere to a unified coding standard. Consistent code styling improves code readability and maintainability.