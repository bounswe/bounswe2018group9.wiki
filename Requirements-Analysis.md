# **Introduction**

### Definition of a Requirement
A software requirement is a capability needed by the user to solve a problem or to achieve an objective. In other words, requirement is a software capability that must be met or possessed by a system or system component to satisfy a contract, standard, specification, or other formally imposed documentation.  source : https://www.visual-paradigm.com/guide/requirements-gathering/requirement-analysis-techniques/, accessed at: 18.05.2018 05:54

### Maintenance of Requirements
Checkout [Requirements Analysis Grooming](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Analysis-Grooming) page to add and track missing requirements, needed adjustments and possible suggestions.

# **Glossary**

## Definitions

* **Account**: A set of application related information individually for each person.

* **Admin**: A person who is responsible for the management and sustainability of the system.

* **Admin panel**: The interface admin uses to interact with the system. 

* **Annotation**: Explanatory content attached to an item.

* **Attendee**: Number of users that have marked the event as "will attend".

* **Attendence information**: Information of a user about attendence to an event. It can be "will attend", "may attend", "won't attend", "attended" or "didn't attend".

* **Application**: The whole project as seen by guests,  members and users.

* **Comment**: A body of text, image or links shared in response to a post by a user.

* **Database**: An organized collection of data.

* **Event**: An organization that has a certain place, attendance information and a specific time.

* **Guest**: A person who is not signed in to the system.

* **Interface**: The visual part of the system.

* **Localization**: Multilingual Support of the Platform

* **Location**: Place that an event will be organized or a place around the user.

* **Member**: A person who is signed up to the system.

* **Mobile application**: Part of the application running on mobile phones, tablets etc. 

* **Page**: A screen view of the application which is exposed to the users or guests.

* **Password**: A secret sequence of characters used by users to prove their right to enter the system.

* **Post**: A body of text, image, event or links shared by a user.

* **Preferences**: The choices a user made about which kind of events he/she might be interested in.

* **Profile**: A number of specific information about the user including all the posts shared by that user.

* **Recommendation**: Suggesting to a user some events to participate or users to follow.

* **Semantic search**: Search algorithm which finds similar users and events based on the context information provided in the tags.

* **Sign in**: Member's process of entering the application.

* **Sign up**: Creating an account to be a member of the application.

* **System**: The whole project, including design and functionalities.

* **Tag**: A keyword that categorizes an event.

* **User**: A person who is signed in to the system.

* **Username**: A unique sequence of characters used to identify a user.

* **Vote**: Users' rating on events, other users or other users' comments. Rating means number of followers for users, number of likes for events and comments. Comments and events can also be disliked.

## Technical Terms

* [Android](https://www.android.com)

* [Google Maps API](https://developers.google.com/maps/)

* [JSON-LD](https://json-ld.org/)

* [reCaptcha](https://www.google.com/recaptcha/intro/android.html)

* [SQL](https://docs.microsoft.com/en-us/sql/odbc/reference/structured-query-language-sql)

* [SQL Injection](https://docs.microsoft.com/en-us/sql/relational-databases/security/sql-injection)

* [SSL Certificate](https://www.globalsign.com/en/ssl-information-center/what-is-an-ssl-certificate/)

* [Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/)

* [XSS](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS))

# **Project Requirements**

## 1. Functional(there can be few nonfunctional too) Requirements

There are users an admins in the system. Here is the users and admins will be introduced later in below:

### 1.1 User Types:
* 1.1.1 A guest user shall be able to sign up to be a signed user.
### 1.2 Sign Up and sign in:  
* 1.2.1 The users shall be able to sign up by providing an appropriate password, an e-mail address and a unique username to the system.
* 1.2.2 Users shall be able to sign up via their Facebook accounts.
* 1.2.3 Signed users shall be able to sign in via their Facebook accounts when they sign up via their Facebook account.
* 1.2.4 Signed users shall be able to enter their username and password to login to the system.
* 1.2.5 System shall provide remember me option for username and password when logging in.
### 1.3 Resetting password:
* 1.3.1 When a signed user forgets his or her password he or she should be able to reset his or her password. 
* 1.3.2 An email shall be sent to the signed user's email in the system containing a link with a key. When the link is clicked there shall be a page to reset the signed user's password.
* 1.3.3 After resetting the password the system should redirect to login page.   
### 1.4 Signed user profile and settings:
* 1.4.1 Signed users shall have a profile page which includes their information
* 1.4.2 Profile page shall be able to accessed by any users and according to the privacy option of the signed user.
Information included in profile page: 
* Name
* Surname
* Date of birth
* Nationality
* Interests (or activity preferences)
  * Signed users shall be able edit their activity preferences.
  * Users shall be able to hide their information.
* Event history
* Descriptive message of the user that he or she writes and introduces him or her.
### 1.5 Options of privacy:
* Public
* Only followers
* Hide
* 1.5.1 A signed user shall be able to select public option to show profile information to any users.
* 1.5.2 A signed user shall be able select only followers option to show his or her profile information only to his or her followers.
* 1.5.3 A signed user shall be able to select hide option to make all information in his or her profile page to be private.
### 1.6 Notification:
* 1.6.1 Signed users should be able to select whether they want to take notification or not.
* 1.6.2 Signed users shall be able to their notifications in the home page.
* 1.6.3 A Notifications shall be sent on notification triggers.
Notification triggers:
* Upcoming event information of the events which a signed user has indicated that he or she will attend.".. event is on ... day, don't forget to attend!"
* Comment on a comment: ".. answered you"
* Followed by a signed user: ".. followed you"
* Message from a signed user: "You have a message from .."
* When an event marked as will attend by a signed user is over: "Hope you enjoy the event! Do you want to vote on the event?"
### 1.7 Recommendation:
* 1.7.1 Signed users shall be able to choose to get event recommendations based on their information on the system. 
* 1.7.2 Whenever a recommendation trigger occurs, signed user shall be able to see the recommendation that corresponds to the trigger.
Information used for Recommendations:
* Events attended
* Signed users followed
* Interests
* Votes on events
Recommendation Triggers:
* A very popular upcoming event that the signed user interested in: "Popular interested event .."
* When a signed user hasn't attended any event for two weeks: "We missed you, these events you may prefer: ..."
### 1.8 Search:
* 1.8.1 Users shall be able to search other signed users.
* 1.8.2 Users shall be able search events content based on search type
Search types:
* Content based search
* Semantic based search
* Location based search
* Top search
* 1.8.3 If content search is selected, the system shall be able to bring exact matches in usernames or event names/content. 
* 1.8.4 If semantic search is selected, the system shall be able to bring related events depending on tags of events.
* 1.8.5 If location search is selected, the system shall be able to bring events which are near to a location.
* 1.8.6 If top search is selected, System will search information that are mixture of the other three options based on their popularity.
* 1.8.7 Users shall be able to see search results in sorted order based on popularity.
### 1.9 Feed:
* 1.9.1 Signed users shall be able to see their feed pages.
* 1.9.2 Signed users shall be able to see recent posted related(they are interested in) events in the feed section.
* 1.9.3 Signed users shall be able to reload feed page, and see recently added events at the top
### 1.10 Social Activity
* 1.10.1 Signed users shall be able to follow a signed user.
* 1.10.2 Signed users shall be able to send a personal message to a signed user.
* 1.10.3 Signed users shall be able to block a signed user. 
Blocked signed user by a signed user:
* 1.10.4 Blocked signed users shall not be able to send message to the signed user who blocks.
### 1.11 Event Creation:
* 1.11.1 Signed users shall be able to create events.
* 1.11.2 Signed users shall be able to attach a tag to the events they created.
* 1.11.3 The tags as a suggestion provided by the system are art, technology, culture, music, sport, travel and conference.
* 1.11.4 Signed users shall be able to create their own tag if they prefer.
Location and Time: 
* 1.11.5 Location supported by the Google Maps API shall be included in every event.
* 1.11.6 A signed user shall specify time of the event very strict and definite in terms of date, hour and minutes.
* 1.11.7 Signed users can set duration of the event when creating the event.
### 1.12 Annotation:
* 1.12.1 Signed users shall be able to annotate the event information and multimedia that may have been added to an event page.
* 1.12.2 Signed users shall be able to annotate with explanation in text.
* 1.12.3 Signed users shall be able to annotate with question in text.
* 1.12.4 Signed users shall be able to annotate with answer to a question in text.
* 1.12.5 Signed users shall be able to annotate links.
* 1.12.6 Signed users shall be able to annotate geographical references.
### 1.13 Events Attendance:
* 1.13.1 Users shall be able to mark upcoming events as will attend, may attend or won't attend.
* 1.13.2 Users shall be able to select attending with more than one person.
* 1.13.3 Users shall be able to see the price of the event.
* 1.13.4 Users shall be able to use credit card for payment.
### 1.14 Voting:
* 1.14.1 Users shall be able to vote the events with 5 star rating system.
* 1.14.2 Signed users shall be able to vote other signed users.
* 1.14.3 Signed users shall be able to vote comments.
* 1.14.4 System should hide comments which are disliked by more than 10 users.
### 1.15 Verification:
* 1.15.1 Famous people, groups or cooperation should be able to verify their accounts.
* 1.15.2 Verified signed users shall have an indicator in their profile page.
### 1.16 Guest Users:
* 1.16.1 Guest users' capabilities in the system:
* 1.16.2 Guests shall be able to see events created by the members.
* 1.16.3 Guests shall not be able to post any comments.
* 1.16.4 Guests shall not be able to create events.
* 1.16.5 Guests shall be able to search. 
* 1.16.6 Guests shall be able to vote events only.
* 1.16.7 Guests shall see the trending page instead of the feed when they open the system.
* 1.16.8 Guests shall be able to mark attendance information about events.
* 1.16.9 Guests shall be able to sign up. 
* 1.16.10 Guests shall be able to send message to event owners only.

### 1.17 Trending page for guest users:
* 1.17.1 Only guest users shall be able to see trending page, signed users see feed instead.(The difference is, interests shall not be applicable in the trending event page.)
* 1.17.2 A trending event's order in the page shall be determined based on trending event number of the event.
Trending event number criteria:
* Number of attendees
* Votes of the event 
* Number of views of the event
* Remaining time to the event

### 1.18 Admin panel and admins:
* 1.18.1 The system shall provide an admin panel for admins.
* 1.18.2 An admin should be able to delete or edit events.
* 1.18.3 An admin shall be able to edit an event when only editing is sufficient to remove bad content.
* 1.18.4 An event shall be deleted when it contains illegal contents.
* 1.18.5 An event shall be deleted when it is not an actual event but used for another purpose like advertisement.
* 1.18.6 An admin shall be able to block a signed user from logging in a specific amount time.
* 1.18.7 An admin shall be able to warn a user by sending a message when they use bad language for the first or second time.
* 1.18.8 An admin should block signed users when they continue using bad language.
* 1.18.9 An admin should be able to view emails came from users sent via support page. 
* 1.18.10 An admin should be able to respond the emails. The admin shall respond in 2 days.
* 1.18.11 Admins should be able to verify celebrities and well known users.

### 1.19 Support Page:
* 1.19.1 The system shall have a support page containing contact information.
* 1.19.2 Communication information shall include email and a phone number.
* 1.19.3 There shall be a FAQ(frequently asked questions) section in the support page.
 
## 2. Nonfunctional(there can be few functional too) Requirements
### 2.1 Accessibility
* 2.1.1 The system shall be accessible on Android and web platforms.
* 2.1.2 The system shall be compatible with popular Android devices and web browsers.
* 2.1.3 The web platform shall be responsive to screen sizes with various sizes.
* 2.1.4 The system's default theme shall be modifiable to night, day and color-blindness themes.

### 2.2 Availability
* 2.2.1 The system will be available to users for 24 hours every day.(Except during maintenance or unexpected errors.)
* 2.2.2 The system should have a mean time to failure of at least 1 year.
* 2.2.3 The system shall achieve 99.5% uptime.
* 2.2.4 Starting of the maintenance hours, the system shall notify present users about the expected termination time of maintenance.
* 2.2.5 The system should be available to existing Facebook users.
### 2.3 Reliability
* 2.3.1 An update process of an item shall start all related updates again if any update fails to commit.
* 2.3.2 The system storage shall be checked regularly and should be increased whenever necessary in order for the system to continue storing new data without losing any of the old.
* 2.3.3 The system shall take regular backups of its database every two weeks.
* 2.3.4 The system shall produce a proper log file in any occurrence of an unexpected error for fixing and recovering purposes.
* 2.3.5 After each unexpected error, the system should be able to return back at least the latest database backup time.
* 2.3.6 The system shall produce an occasional log file, once the 70% memory capacity threshold is exceeded.
### 2.4 Performance/Efficiency
* 2.4.1 The system shall respond to requests in 1 second.
* 2.4.2 The system should support up to 200 requests per second.
* 2.4.3 System restart cycle shouldn't exceed 5 minutes.
* 2.4.4 Any interaction between user and interface will be last at most 3 seconds.
* 2.4.5 At least, %20 of the system's processing capacity will be available during peak load hours.
* 2.4.6 The Android client should be loaded and ready to use in at most 5 seconds.
* 2.4.7 The system should be able to serve up to 1000 concurrent users.
### 2.5 Integrity
* 2.5.1 All numeric amounts shall be accurate to two decimal points.
* 2.5.2 Consistency between latest back-up and system will be checked once in a week.
* 2.5.3 In case of any inconsistency between incoming requests and database, the operation related to the request should be terminated.
* 2.5.4 After the termination of a request, state of the database should be restored in case of changes in databases.
* 2.5.5 An occasional log file should be generated once any inconsistency occurs.
* 2.5.6 All log files' syntax should be consistent with each other. Thereby not allowing any confusion.
### 2.6 Security
* 2.6.1 Users shall be forced to change their password each year after signing up or latest password change.
* 2.6.2 After 5 unsuccessful login attempts, another try should be possible after 10 minutes has passed.
* 2.6.3 The user will be notified via an e-mail about exceedence of 5 unsuccessful login attempts.
* 2.6.4 User shall be notified about changes of a profile, personal information and password via an e-mail.
* 2.6.5 The application is web-based, therefore it should have SSL certificate.
* 2.6.6 The system should deny the requests if the request limit is breached.
* 2.6.7 The system shall escape any user-supplied input to prevent SQL Injection Attacks and XSS attacks.
* 2.6.8 Users shall be prevented to construct his/her password with well-known public pieces of information such as his name, birthday.
* 2.6.9 The system shall throw an inactivity timeout if no action is taken by the user for a specific time.
* 2.6.10 Passwords shall not be shorter than 8 characters and include both non-numeric characters and numbers.
* 2.6.11 The password of a user shall not be visible at any point in time. In case of password loss, the user shall be provided a link which enables construct him/her to a new password.
* 2.6.12 Against web bots, the system should have reCaptcha human verification tools.
* 2.6.13 In login page of the web and Android application, the password shall not be visible unless the user chooses otherwise.
### 2.7 Database
* 2.7.1 Any password of personal information about a user shall be encrypted before being put in the database.
* 2.7.2 Database architecture should allow fast operations to reduce latency.
* 2.7.3 Periodic backups shall be taken to ensure data is safe and sound.
### 2.8 Annotations
* 2.8.1 The W3C Web Annotation Protocol shall be used to store annotations.
* 2.8.2 The annotations should be stored and retrieved in accordance with the protocol
* 2.8.3 Annotations shall be stored and retrieved with an API that is compliant with the standard
* 2.8.4 The annotations should be tested to assure validity. 
* 2.8.5 JSON-LD should be used for annotation representation as described in the W3C documentation.
### 2.9 Robustness
* 2.9.1 In case of failure, the system should have a recovery time of at most 30 minutes.
* 2.9.2 Any errors and exceptions encountered will be handled if possible. Proper error message shall be produced for each occurrence of such events.
### 2.10 Version
* 2.10.1 The application should be support XX or higher android version.
* 2.10.2 The application should be launched XX or higher android version.
### 2.11 Localization
* 2.11.1 The system will be accessible by native Turkish, English and French users.
### 2.12 Location
* 2.12.1 Android application of the system shall provide compatibility with Google Maps application.
* 2.12.2 Web client of the system shall embed a Map in its body.