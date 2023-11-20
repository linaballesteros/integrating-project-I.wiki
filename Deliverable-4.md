# Deliverable 4
## Content

* [1. Project Requirements](#1-Project-Requirements)
* [2. Poster](#2-Poster)
* [3. System Design](#3-System-Design) 
  * [3.1 Data Model](#31-Data-Model)
  * [3.2 Implementation View](#32-Implementation-View)
  * [3.3 Deployment View](#33-Deployment-View)
* [4. Usability Analysis](#4-Usability-Analysis)
* [5. Repository](#5-Repository)
* [6. Video](#5-Video)
* [7. Project Management](#6-Project-Management)
 * [7.1 Backlog](#61-Backlog)
 * [7.2 Weekly Meetings](#62-Weekly-Meetings)
 * [7.3 Retrospective](#63-Retrospective)
* [8. Sprint Review](#7-Sprint-Review)

----------------------------------
# 1. Project Requirements

| Requirement Identifier | Requirement                                                                                                                                                                           | Developed (Yes / No) |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------- |
| RF01                    | If a logged user wants to check if a lost object is in the web-app, then the system shall provide the user with the ability to search objects using a searching bar.                        | YES                 |
| RF02                    | After a logged user found the object, the system should provide the user with the ability to fill out a form with stored questions from the database about the object.                 | YES                 |
| RF03                    | When a logged user or a logged security worker taps the option “statistical report” on the main menu, the system should provide the user with the ability to know which are the most lost objects on campus, placing them in specific places or blocks of the campus using a map of EAFIT. | YES                 |
| RF04                    | When entering the web application for the first time and tapping the option “sign up”, the system should provide the user with the ability to create an account by filling out char-fields with labels: e-mail, password, and cell phone number. | YES                 |
| RF05                    | After the user fulfilled the sign-up form, the system shall verify the given e-mail given by the user ends with “@eafit.edu.co”.                                                     | YES                 |
| RF06                    | After verified the email, the system should send an email to the given e-mail with a link to verify the e-mail is real.                                                              | NO                  |
| RF07                    | If the user clicks in the given verification link then, the system shall store the user in the database.                                                                            | YES                 |
| RF08                    | When a security user is logged, the system shall provide the security user with the ability to upload an object to the web by creating a claim request form about basic data of the object using stored templates. | YES                 |
| RF09                    | When an user taps “log in” in the default page, the system should provide the member with the ability to fill out his e-mail and password to access into his account.                   | YES                 |
| RF10                    | After the user fulfilled log in form questions, the system shall look for the given data in the database (object user) and let the user enter to the web page if the data is found. Otherwise, the system should provide a message error to the user telling him is not registered in the platform and have to create an account. | YES                 |
| RF11                    | If a logged user selects “notify me” when searched for a lost and non-found object, then the system should send an e-mail to the user telling “the object your searched for (with these characteristics) was found” in the moment the object is uploaded. | YES                 |
| RF12                    | If a logged user or a logged security user taps the option “feed” in the main menu, then the system could provide the user with the ability to see a history of returned objects and the information of the person who claimed it in the web at real time. | YES                 |
| RF13                    | If a logged user or a logged security user taps the option language on settings, then the system could provide the user with the ability to change the language between Spanish-English on the web. | YES                 |
| RF14                    | If a user is logged in, then the system could provide the user with the ability to organize and classify lost items efficiently on the web for more than one type of object using tags and a category system. | YES                 |
| RF15                    | The system could assign rewards or incentives to the user account of the person that returned the lost object to the security worker to encourage returning lost items. | NO                  |
| RF16                    | If an object has been on the system for more than two weeks and the owner has not reclaimed it yet, then the system should remove the object from the database and alert the security department to document it elsewhere, like in a spreadsheet. | YES                 |
| RF17                    | If a logged user looks for more than 20 objects with incorrectly filled out claim request in less than a week, then the system should mark the user as suspicious. | YES                 |
| RF18                    | If a user is marked as suspicious, then the system should alert the security department telling the e-mail of the user, the amount of objects and the period of time the member has been searching for the objects | NO                  |
| RF19                    | If a logged user enters to settings, then the system should provide the user with the ability to switch the theme of the web app between dark and light. | NO                  |
| RF20                    | The system should notify the Vigilancia EAFIT notification center of the users that have submitted the claim request for the same object. | YES                 |
| RF21                    | If a logged security user taps “notification center”, then the system should provide the security user with the ability to see messages about extraordinary events (suspicious behavior and many people claiming the same object). | YES                 |
| RF22                    | When a logged user sends a claim request correctly, the system shall give the ID of the object to the user for claiming the object at the Lost and Found office. | YES                 |


-----------------------
# 2. Poster
![image](https://github.com/linaballesteros/integrating-project-I/assets/140737132/439016c4-5205-4eca-b43a-585dbe6b3757)
- Link: https://www.canva.com/design/DAFyvtno7Xc/jK03P42AwyNroC4Qo2O_ew/edit?utm_content=DAFyvtno7Xc&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

------------------
# 3. System Design

-----------------------
## 3.1 Data Model

![image](https://github.com/linaballesteros/integrating-project-I/assets/140737132/85800eda-b691-4125-bab9-7d461ee4e3bb)


----------------------
## 3.2 Implementation View
![image](https://github.com/linaballesteros/integrating-project-I/assets/140737132/75f8c120-a4b7-488f-8356-9fae6a41e8b4)


-------------------
## 3.3 Deployment View

![image](https://github.com/linaballesteros/integrating-project-I/assets/140737132/898173c4-48d2-4b13-b05b-befd99645d06)

-------------------------

# 4. Usability Analysis

| Comment / Observation                                   | Possible Improvement Action    | Improvement Implementation (Yes / No) |
|---------------------------------------------------------|--------------------------------|----------------------------------------|
| Ask for much information                                  | Add a second date at claim complaint  | Yes                                    |
| Ask for enough information                               | Make "notify me" message bigger       | Yes                                    |
| It is very confusing                                       | Do not allow future dates             | Yes                                    |
| All the information is not shown in the same language   | Fix nonfunctional buttons             | Yes                                    |
| All the information needed is there                     | ----------------------                 | Yes                                    |

--------------

# 5. Repository

[README.md](https://github.com/linaballesteros/integrating-project-I#readme)

-------------------------
# 6. Video
https://youtu.be/WHgB2SAYEPg
------------------------
# 7. Project Management

------------------------
## 7.1 Backlog
- See [Backlog](https://github.com/users/linaballesteros/projects/1)
-----------------
## 7.2 Weekly Meetings
- See [Weeklys](https://github.com/linaballesteros/integrating-project-I/wiki/Weeklys)
------------------------
## 7.3 Retrospective

### What should we continue doing (best practices)?

1. **Regular planning and review meetings:**
   - Continue holding planning meetings before each sprint to clearly define goals and tasks.
   - Post-sprint review meetings are essential to assess progress and receive feedback.

2. **Effective communication:**
   - Keep using efficient communication channels, such as instant messaging and collaborative tools.
   - Foster open and transparent communication among team members.

3. **Testing and code review:**
   - Continue the practice of conducting unit tests and code reviews to ensure software quality.
   - Share knowledge and best practices during code reviews.

### What should we start doing (process improvements)?

1. **Detailed documentation:**
   - Begin maintaining more detailed documentation on code, architecture, and processes, facilitating collaboration and understanding of the system.

2. **User satisfaction surveys:**
   - Start collecting user opinions through surveys to better understand their needs and expectations.

### What should we stop doing (process problems and bottlenecks)?

1. **Procrastination in problem resolution:**
   - Stop postponing the resolution of problems identified during the sprint. Address them immediately to avoid workload accumulation.

2. **Lack of constructive feedback:**
   - Stop avoiding constructive criticism. Foster an environment where team members feel comfortable giving and receiving feedback to improve continuously.
--------------------------
# 8. Sprint Review

---------------------
