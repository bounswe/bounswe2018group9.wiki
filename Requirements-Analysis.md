Checkout [Requirements Analysis Grooming](https://github.com/bounswe/bounswe2018group9/wiki/Requirement-Analysis-New-Grooming) page to add and track missing requirements, needed adjustments and possible suggestions.

# **Glossary**

## Definitions

* **Requirement** : 

A software requirement is a capability needed by the user to solve a problem or to achieve an objective. In other words, requirement is a software capability that must be met or possessed by a system or system component to satisfy a contract, standard, specification, or other formally imposed documentation.  source : https://www.visual-paradigm.com/guide/requirements-gathering/requirement-analysis-techniques/, accessed at: 18.05.2018 05:54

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

## 1. Functional Requirements

There are users an admins in the system. Here is the users and admins will be introduced later in below:

User Types:
* There shall be two types of users in the system, signed (or member) and not signed (or guest) users. 
Sign Up and sign in:  
*  The users shall be able to sign up by providing an appropriate password, an e-mail address and a unique username to the system.
* Users shall be able to sign up via their Facebook accounts.
* Signed users shall be able to sign in via their Facebook accounts when they sign up via their Facebook account.
* Signed users shall be able to enter their username and password to login to the system.
* System shall provide remember me option for username and password when logging in.
 Resetting password:
* When a signed user forgets his or her password he or she should be able to reset his or her password. 
* An email shall be sent to the signed user's email in the system containing a link with a key. When the link is clicked there shall be a page to reset the signed user's password.
* After resetting the password the system should redirect to login page.   
Signed user profile and settings:
* Signed users shall have a profile page which includes their information
* Profile page shall be able to accessed by any users.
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
Options of privacy:
* Public
* Only followers
* Hide
1- A signed user shall be able to select public option to show profile information to any users.
2- A signed user shall be able select only followers option to show his or her profile information only to his or her followers.
3- A signed user shall be able to select hide option to make all information in his or her profile page to be private.
Notification:
* Signed users should be able to select whether they want to take notification or not.
Notification:
* Signed users shall be able to their notifications in the home page.
* A Notifications shall be sent on notification triggers.
Notification triggers:
* Upcoming event information of the events which a signed user has indicated that he or she will attend.".. event is on ... day, don't forget to attend!"
* Comment on a comment: ".. answered you"
* Followed by a signed user: ".. followed you"
* Message from a signed user: "You have a message from .."
* When an event marked as will attend by a signed user is over: "Hope you enjoy the event! Do you want to vote on the event?"
Recommendation:
* Signed users shall be able to choose to get event recommendations based on their information on the system. 
* Whenever a recommendation trigger occurs, signed user shall be able to see the recommendation that corresponds to the trigger.
Information used for Recommendations:
Events attended
Signed users followed
Interests
Votes on events
Recommendation Triggers:
* A very popular upcoming event that the signed user interested in: "Popular interested event .."
* When a signed user hasn't attended any event for two weeks: "We missed you, these events you may prefer: ..."
Search:
* Users shall be able to search other signed users.
* Users shall be able search events content based on search type
Search types:
Content based search
Semantic based search
Location based search
Top search
*  If content search is selected, the system will bring exact matches in usernames or event names/content. 
*  If semantic search is selected, the system will bring related events depending on tags of events.
*  If location search is selected, the system will bring events which are near to a location.
*  If top search is selected, System will search information that are mixture of the other three options based on their popularity.
*  Users shall be able to see search results in sorted order based on popularity.
Feed:
* Signed users shall be able to see their feed pages.
* Signed users shall be able to see recent posted related(they are interested in) events in the feed section.
* Signed users shall be able to reload feed page, and see recently added events at the top
Social Activity
* Signed users shall be able to follow a signed user.
* Signed users shall be able to send a personal message to a signed user.
* Signed users shall be able to block a signed user. 
Blocked signed user by a signed user:
* Blocked signed users shall not be able to send message to the signed user who blocks.
Event Creation:
* Signed users shall be able to create events.
* Signed users shall be able to attach a tag to the events they created.
* The tags as a suggestion provided by the system are art, technology, culture, music, sport, travel and conference.
* Signed users shall be able to create their own tag if they prefer.
Location and Time: 
* Location supported by the Google Maps API shall be included in every event.
* Time of the event shall be very strict and definite in terms of date, hour and minutes.
* Signed users can set duration of the event when creating the event.
* Location of the event shall be provided via Google Maps API.
Annotation:
* Signed users shall be able to annotate the event information and multimedia that may have been added to an event page.
* Signed users shall be able to annotate with explanation in text.
* Signed users shall be able to annotate with question in text.
* Signed users shall be able to annotate with answer to a question in text.
* Signed users shall be able to annotate links.
* Signed users shall be able to annotate geographical references.
* Annotation based on location shall be provided using Google Maps API.
Events Attendance:
* Users shall be able to mark upcoming events as will attend, may attend or won't attend.
* Users shall be able to select attending with more than one person.
* Users shall be able to see the price of the event.
* Users shall be able to use credit card for payment.
Voting:
* Users shall be able to vote the events with 5 star rating system.
* Signed users shall be able to vote other signed users.
* Signed users shall be able to vote comments.
Verification:
* Famous people, groups or cooperation should be able to verify their accounts.
* Verified signed users shall have an indicator in their profile page.
Guest Users:
* Guest users' capabilities in the system:
* Guests shall be able to see events created by the members.
* Guests shall not be able to post any comments.
* Guests shall not be able to create events.
* Guests shall be able to search. 
* Guests shall be able to vote events only.
* Guests shall see the trending page instead of the feed when they open the system.
* Guests shall be able to mark attendance information about events.
* Guests shall be able to sign up. 
* Guests shall be able to send message to event owners only.

Trending page for guest users:
* Only guest users shall be able to see trending page, signed users see feed instead.
* The difference is, interests shall not be applicable in the trending event page.
* A trending event's order in the page shall be determined based on trending event number.
Trending event number criteria:
Number of attendees
Votes of the event 
Number of views of the event
Remaining time to the event

Admin panel and admins:
* The system shall provide an admin panel for admins.
* An admin should be able to delete or edit events.
* Ad admin shall be able to edit an event when only editing is sufficient to remove bad content.
* An event shall be deleted when it contains illegal contents.
* An event shall be deleted when it is not an actual event but used for another purpose like advertisement.
* An admin shall be able to block a signed user from logging in a specific amount time.
* An admin shall be able to warn a user by sending a message when they use bad language for the first or second time.
* An admin should block signed users when they continue using bad language.
* An admin should be able to view emails came from users sent via support page. 
* An admin should be able to respond the emails. The admin shall respond in 2 days.
* Admins should be able to verify celebrities and well known users.

Support Page:
The app shall have a support page containing contact information.
Communication information shall include email and a phone number
There shall be a FAQ(frequently asked questions) section in the support page.



 


* System should do an integrity check once a week to prevent data loss.
* System should hide comments which are disliked by more than 10 users.
* A confirmation e-mail shall be send by system to complete the sign up.



## 2. Nonfunctional Requirements
Accessibility
* The system shall be accessible on Android and web platforms.
* The system shall be compatible with popular Android devices and web browsers.
* The web platform shall be responsive to screen sizes with various sizes.
* The system's default theme shall be modifiable to night, day and color-blindness themes.

Availability
* The system will be available to users for 24 hours every day.(Except during maintenance or unexpected errors.)
* The system should have a mean time to failure of at least 1 year.
* The system shall achieve 99.5% uptime.
* Starting of the maintenance hours, the system shall notify present users about the expected termination time of maintenance.
* The system should be available to existing Facebook users.

Reliability
* An update process of an item shall start all related updates again if any update fails to commit.
* The system storage shall be checked regularly and should be increased whenever necessary in order for the system to continue storing new data without losing any of the old.
* The system shall take regular backups of its database every two weeks.
* The system shall produce a proper log file in any occurrence of an unexpected error for fixing and recovering purposes.
* After each unexpected error, the system should be able to return back at least the latest database backup time.
* The system shall produce an occasional log file, once the 70% memory capacity threshold is exceeded.
Performance/Efficiency

* The system shall respond to requests in 1 second.
* The system should support up to 200 requests per second.
* System restart cycle shouldn't exceed 5 minutes.
* Any interaction between user and interface will be last at most 3 seconds.
* At least, %20 of the system's processing capacity will be available during peak load hours.
* The Android client should be loaded and ready to use in at most 5 seconds.
* The system should be able to serve up to 1000 concurrent users.

Integrity
* All numeric amounts shall be accurate to two decimal points.
* Consistency between latest back-up and system will be checked once in a week.
* In case of any inconsistency between incoming requests and database, the operation related to the request should be terminated.
* After the termination of a request, state of the database should be restored in case of changes in databases.
* An occasional log file should be generated once any inconsistency occurs.
* All log files' syntax should be consistent with each other. Thereby not allowing any confusion.

Security
* Users shall be forced to change their password each year after signing up or latest password change.
* After 5 unsuccessful login attempts, another try should be possible after 10 minutes has passed.
* The user will be notified via an e-mail about exceedence of 5 unsuccessful login attempts.
* User shall be notified about changes of a profile, personal information and password via an e-mail.
* The application is web-based, therefore it should have SSL certificate.
* The system should deny the requests if the request limit is breached.
* The system shall escape any user-supplied input to prevent SQL Injection Attacks and XSS attacks.
* Users shall be prevented to construct his/her password with well-known public pieces of information such as his name, birthday.
* The system shall throw an inactivity timeout if no action is taken by the user for a specific time.
* Passwords shall not be shorter than 8 characters and include both non-numeric characters and numbers.
* The password of a user shall not be visible at any point in time. In case of password loss, the user shall be provided a link which enables construct him/her to a new password.
* Against web bots, the system should have reCaptcha human verification tools.
* In login page of the web and Android application, the password shall not be visible unless the user chooses otherwise.

Database
* Any password of personal information about a user shall be encrypted before being put in the database.
* Database architecture should allow fast operations to reduce latency.
* Periodic backups shall be taken to ensure data is safe and sound.

Annotations
* The W3C Web Annotation Protocol shall be used to store annotations.
* The annotations should be stored and retrieved in accordance with the protocol
* Annotations shall be stored and retrieved with an API that is compliant with the standard
* The annotations should be tested to assure validity. 
* JSON-LD should be used for annotation representation as described in the W3C documentation.

Robustness
* In case of failure, the system should have a recovery time of at most 30 minutes.
* Any errors and exceptions encountered will be handled if possible. Proper error message shall be produced for each occurrence of such events.

Version
* The application should be support XX or higher android version.
* The application should be launched XX or higher android version.

Localization

* The system will be accessible by native Turkish, English and French users.

Location
*  Android application of the system shall provide compatibility with Google Maps application.
*  Web client of the system shall embed a Map in its body.