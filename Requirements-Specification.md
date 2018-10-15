# Index

* [Glossary](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#glossary)
  * [Definitions](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#definitions)
  * [Technical Terms](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#technical-terms)
* [Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#requirements)
  * [Functional Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#1-functional-requirements)
    * [User Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#11-user-requirements)
    * [System Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#12-system-requirements)
  * [Nonfunctional Requirements](https://github.com/bounswe/bounswe2018group9/wiki/Requirements-Specification#2-nonfunctional-requirements)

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

* **Friend**: A user that is followed by the original user.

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

# **Requirements**

## 1. Functional Requirements

### 1.1. User Requirements

<ul>
<details>
<summary> <strong>1.1.1. User Basics</strong> </summary>

* **1.1.1.1. Sign Up**
  * **1.1.1.1.1.** Users shall be able to sign up by providing an appropriate password, an e-mail address, a name and a surname.
  * **1.1.1.1.2.** Users shall be able to sign up via their Facebook account.
  * **1.1.1.1.3.** Users should be able to select a unique username on sign-in. 

* **1.1.1.2. Sign In**
  * **1.1.1.2.1.** Users shall be able to sign in by their e-mail and password combination.
  * **1.1.1.2.2.** Users shall be able to sign in via their Facebook account.
  * **1.1.1.2.3.** Users shall have an option to reset their password.

* **1.1.1.3. Profile**
  * **1.1.1.3.1.** Users shall be able to state their activity interests at any time.
  * **1.1.1.3.2.** Users should be able to state their personal information (date of birth, nationality).
  * **1.1.1.3.3.** Users should be able to select whether they will share their event history with non-friend or not.
  * **1.1.1.3.4.** Users should be able to select whether they want to take automatic recommendation or not.

</details>
<br>
<details>
<summary> <strong>1.1.2. User Interactions</strong> </summary>

* **1.1.2.1.1. Communication**
  * **1.1.2.1.1.** Users shall be able to follow each other.
  * **1.1.2.1.2.** Users shall be able to send message to each other.

* **1.1.2.1.2. Ratings**
  * **1.1.2.1.2.1.** Users shall be able to vote on each other.
  * **1.1.2.1.2.2.** Users shall be able to comment on each other.
    * **1.1.2.1.2.2.1.** Users shall be able to vote on the comments on users.

* **1.1.2.1.3. Activity**
  * **1.1.2.1.3.1.** Users and guests shall be able to see user actions. [needs specification]
  * **1.1.2.1.3.2.** Users shall be able to share events to each other. [needs check]
  * **1.1.2.1.3.3.** Users shall be able to share their experience to each other. [needs check]

* **1.1.2.1.4. Searching**
  * **1.1.2.1.4.1.** Users shall be able to search other users.
  * **1.1.2.1.4.2.** Users shall be able to search similar users by providing semantic tags to utilize semantic search.

</details>
<br>
<details>
<summary> <strong>1.1.3. Events </strong> </summary>

* **1.1.3.1. Creation**
  * **1.1.3.1.1.** Users shall be able to create/edit pages for already passed and future events by providing the performing artist(s), venue (location), date and price of the event.
  * **1.1.3.1.2.** Users shall be able to add additional information by providing semantic tags.

* **1.1.3.2. Interaction**
  * **1.1.3.2.1.** Users and guests shall be able to view any created events.
  * **1.1.3.2.2.** Users shall be able to state whether they attended to a passed event and, whether they will, they may or won't attend for a future event.

* **1.1.3.3. Ratings**
  * **1.1.3.3.1.** Users shall be able to vote on events.
  * **1.1.3.3.2.** Users shall be able to comment on events.
    * **1.1.3.3.2.1.** Users shall be able to vote on the comments on events.

* **1.1.3.4. Searching**
  * **1.1.3.4.1.** Users shall be able to search events.
  * **1.1.3.4.2.** Users shall be able to search similar events by providing semantic tags to utilize semantic search.
  * **1.1.3.4.3.** Users shall be able to search events in a specific location.

* **1.1.3.5. Recommendation**
  * **1.1.3.5.1.** Users shall be able to get recommendations based on their event history, user they follow and their activity interests.

* **1.1.3.6. Annotation**
  * **1.1.3.6.1.** Users shall be able to annotate event information with text, link or location information.
  * **1.1.3.6.2.** Users shall be able to annotate part of the event multimedia with text, link or location information.

</details>
</ul>

### 1.2. System Requirements

<ul>
<details>
<summary> <strong>1.2.1. Search</strong> </summary>
<br>

* **1.2.1.1.** System will search content based on search type
    * **1.2.1.1.1** If semantic search is selected, system will bring related events depending on tags of events.
    * **1.2.1.1.2** If content search is selected, system will bring exact matches in usernames and event names. 
    * **1.2.1.1.3** If location search is selected, system will bring events which are in the location.
    * **1.2.1.1.4** If top search is selected, System will search information that are mixture of the other three options based on their popularity.
* **1.2.1.2.** System should sort search results according to the criteria given in 1.2.3.

</details>
<br>
<details>
<summary> <strong>1.2.2. Recommendation</strong> </summary>
<br>

#### 1.2.2. Recommendation 
* **1.2.2.1.** The system shall recommend events to the users, based on the followed users, activity preferences and events attended.

</details>
<br>
<details>
<summary> <strong>1.2.3. Ranking</strong> </summary>
<br>

* **1.2.3.1.** The system shall provide a way for the user to see "Trending" events.
* **1.2.3.2.** The ranking procedure shall be calculated according to number of attendees, votes of an event, number of views of an event, and remaining time to an event.
* **1.2.3.3.** The user should be able to filter the process. That is, the user should be able to see the top events ranked according to any non-empty subset of the parameters stated in 

</details>
<br>
<details>
<summary> <strong>1.2.4. Admin Feature</strong> </summary>
<br>

* **1.2.4.1** System shall be able to handle all operations stated in 1.1.10.

</details>
<br>
<details>
<summary> <strong>1.2.5. Annotations</strong> </summary>
<br>

* **1.2.5.1** Annotations shall be retrieved by the system when a page with annotations is opened
* **1.2.5.2** Annotations shall be stored in the system
* **1.2.5.3** System shall test the annotations to assure validity.
* **1.2.5.4** System shall allow text formatted annotation.
* **1.2.5.5** System shall allow image and a description message formatted annotation.
* **1.2.5.6** System shall geographical references using Google Map API.
* **1.2.5.7** System shall  allow links to other web pages.

</details>
<br>
<details>
<summary> <strong>1.2.6. Events</strong> </summary>
<br>

* **1.2.6.1** System shall store events attendance information
* **1.2.6.2** System shall store attendance information for passed events, either attended or not.
* **1.2.6.3** System shall store attendance information for upcoming events.
    * **1.2.6.3.1** It can be "will attend".
    * **1.2.6.3.2** It can be "may attend".
    * **1.2.6.3.3** It can be "won’t attend".
* **1.2.6.4** System shall store attendance information for already passed events.
    * **1.2.6.4.1** It can be "attended".

</details>
<br>
<details>
<summary> <strong>1.2.7. Database</strong> </summary>
<br>

*  **1.2.7.1** System shall be able to store data in the database
    * **1.2.7.1.1.** System shall be able to store event tags to sort sematic search results.
    * **1.2.7.1.2** System shall be able to retrieve past event history of a user in events page.
*  **1.2.7.2** System shall be able to update data in the database
*  **1.2.7.3** System should do an integrity check once a week to prevent data loss.

</details>
<br>
<details>
<summary> <strong>1.2.8. Voting</strong> </summary>
<br>

* **1.2.8.1** System shall be able to store voting data.
* **1.2.8.2** System shall be able to retrieve voting data.
* **1.2.8.3** Followers/Follows/Blocks Information
    * **1.2.8.3.1** System shall hide user information between the users if one of them blocks the other.
    * **1.2.8.3.2** System should be able to show the number followers and the number of users followed by the user.
    * **1.2.8.3.3** System should show number of followers of a user while searching.
* **1.2.8.4** Events
    * **1.2.8.4.1** System shall sort searching results according to like numbers of the events.
* **1.2.8.5** Comments
    * **1.2.8.5.1** System should hide comments which are disliked by more than 10 users.

</details>
<br>
<details>
<summary> <strong>1.2.9. Notification</strong> </summary>
<br>

* **1.2.9.1** In home page there shall be a part for notifications.
* **1.2.9.2** Notifications is sent under these circumstances
     * **1.2.9.2.1** System should send notification including upcoming event information of the events which a user has indicated that he or she will attend.
     * **1.2.9.2.2** System should send notification to event owner if somebody comments on event page. 
     * **1.2.9.2.3** System should send notification to users if somebody comments under their comment.
     * **1.2.9.2.4** System should send notification to users if somebody follows them.
*  **1.2.9.3** Mobile version shall send notifications to users from notifications panel.

</details>
<br>
<details>
<summary> <strong>1.2.10. Account</strong> </summary>
<br>

* **1.2.10.1** A confirmation e-mail shall be send by system to complete the sign up.
* **1.2.10.2** System shall provide remember me option for username and password.
* **1.2.10.3** System hides users' information to other users if privacy activated.

</details>
<br>
<details>
<summary> <strong>1.2.11. Feed</strong> </summary>
<br>

* **1.2.11.1** The content of the feed shall depend on the owner account.
  * **1.2.11.1.1** Feed shall include the approaching events created or attended by the users followed by the owner.
  * **1.2.11.1.2** Feed should include the events that the owner might interest. (The details are under Recommendation)
  * **1.2.11.1.3** Feed should include the events that are sponsored by verified users.(Paid advertising business model)
* **1.2.11.2** Feed shall be updated  whenever a new event is ready.
* **1.2.11.3** Feed should bring new content when user presses a button in the feed page.

</details>
</ul>

## 2. Nonfunctional Requirements

<ul>
<details>
<summary> <strong>2.1. Accessibility</strong> </summary>
<br>

* **2.1.1.** The system shall be accessible on Android and web platforms.
* **2.1.2.** The system shall be compatible with popular Android devices and web browsers.
* **2.1.3.** The web platform shall be responsive to screen sizes with various sizes.
* **2.1.4.** The system's default theme shall be modifiable to night, day and color-blindness themes.

</details>
<br>
<details>
<summary> <strong>2.2. Availability</strong> </summary>
<br>

* **2.2.1.** The system will be available to users for 24 hours every day.(Except during maintenance or unexpected errors.)
* **2.2.2.** The system should have a mean time to failure of at least 1 year.
* **2.2.3.** The system shall achieve 99.5% uptime.
* **2.2.4.** Starting of the maintenance hours, the system shall notify present users about the expected termination time of maintenance.
* **2.2.5.** The system should be available to existing Facebook users.

</details>
<br>
<details>
<summary> <strong>2.3. Reliability/Survivability</strong> </summary>
<br>

* **2.3.1.** An update process of an item shall start all related updates again if any update fails to commit.
* **2.3.2.** The system storage shall be checked regularly and should be increased whenever necessary in order for the system to continue storing new data without losing any of the old.
* **2.3.3.** The system shall take regular backups of its database every two weeks.
* **2.3.4.** The system shall produce a proper log file in any occurrence of an unexpected error for fixing and recovering purposes.
* **2.3.5.** After each unexpected error, the system should be able to return back at least the latest database backup time.
* **2.3.6.** The system shall produce an occasional log file, once the 70% memory capacity threshold is exceeded.

</details>
<br>
<details>
<summary> <strong>2.4. Performance/Efficiency</strong> </summary>
<br>

* **2.4.1.** The system shall respond to requests in 1 second.
* **2.4.2.** The system should support up to 200 requests per second.
* **2.4.3.** System restart cycle shouldn't exceed 5 minutes.
* **2.4.4.** Any interaction between user and interface will be last at most 3 seconds.
* **2.4.5.** At least, %20 of the system's processing capacity will be available during peak load hours.
* **2.4.6.** The Android client should be loaded and ready to use in at most 5 seconds.
* **2.4.7.** The system should be able to serve up to 1000 concurrent users.

</details>
<br>
<details>
<summary> <strong>2.5. Integrity</strong> </summary>
<br>

* **2.5.1.** All numeric amounts shall be accurate to two decimal points.
* **2.5.2.** Consistency between latest back-up and system will be checked once in a week.
* **2.5.3.** In case of any inconsistency between incoming requests and database, the operation related to the request should be terminated.
* **2.5.4.** After the termination of a request, state of the database should be restored in case of changes in databases.
* **2.5.5.** An occasional log file should be generated once any inconsistency occurs.
* **2.5.6.** All log files' syntax should be consistent with each other. Thereby not allowing any confusion.

</details>
<br>
<details>
<summary> <strong>2.6. Security</strong> </summary>
<br>

* **2.6.1.** Users shall be forced to change their password each year after signing up or latest password change.
* **2.6.2.** After 5 unsuccessful login attempts, another try should be possible after 10 minutes has passed.
* **2.6.3.** The user will be notified via an e-mail about exceedance of 5 unsuccessful login attempts.
* **2.6.4.** User shall be notified about changes of a profile, personal information and password via an e-mail.
* **2.6.5.** The application is web-based, therefore it should have SSL certificate.
* **2.6.6.** The system should deny the requests if the request limit is breached.
* **2.6.7.** The system shall escape any user-supplied input to prevent SQL Injection Attacks and XSS attacks.
* **2.6.8.** Users shall be prevented to construct his/her password with well-known public pieces of information such as his name, birthday.
* **2.6.9.** The system shall throw an inactivity timeout if no action is taken by the user for a specific time.
* **2.6.10** Passwords shall not be shorter than 8 characters and include both non-numeric characters and numbers.
 
</details>
<br>
<details>
<summary> <strong>2.7. Privacy</strong> </summary>
<br>

* **2.7.1.** The system shall guarantee the security of user data including personal information and passwords.
    * **2.7.1.1** User privacy format can be in one of the two options.
        * **2.7.1.1.1** Profile details can be seen by everyone (public)
        * **2.7.1.1.2** Profile details can only be seen by the followers
* **2.7.2.** The password of a user shall not be visible at any point in time. In case of password loss, the user shall be provided a link which enables construct him/her to a new password.
* **2.7.3.** Against web bots, the system should have reCaptcha human verification tools.
* **2.7.4.** In login page of the web and Android application, the password shall not be visible unless the user chooses otherwise.

</details>
<br>
<details>
<summary> <strong>2.8. Database</strong> </summary>
<br>

* **2.8.1.** Any password of personal information about a user shall be encrypted before being put in the database.
* **2.8.2.** Database architecture should allow fast operations to reduce latency.
* **2.8.3.** Periodic backups shall be taken to ensure data is safe and sound.

</details>
<br>
<details>
<summary> <strong>2.9. Annotations</strong> </summary>
<br>

* **2.9.1.** The W3C Web Annotation Protocol shall be used to store annotations.
* **2.9.2.** The annotations should be stored and retrieved in accordance with the protocol
* **2.9.3.** Annotations shall be stored and retrieved with an API that is compliant with the standard
* **2.9.4.** The annotations should be tested to assure validity. 
* **2.9.5.** JSON-LD should be used for annotation representation as described in the W3C documentation.

</details>
<br>
<details>
<summary> <strong>2.10. Robustness</strong> </summary>
<br>

* **2.10.1.** In case of failure, the system should have a recovery time of at most 30 minutes.
* **2.10.2.** Any errors and exceptions encountered will be handled if possible. Proper error message shall be produced for each occurrence of such events.

</details>
<br>
<details>
<summary> <strong>2.11. Version</strong> </summary>
<br>

* **2.11.1.** The application should be support XX or higher android version.
* **2.11.2.** The application should be launched XX or higher android version.

</details>
<br>
<details>
<summary> <strong>2.12. Localization</strong> </summary>
<br>

* **2.12.1.** The system will be accessible by native Turkish, English and French users.

</details>
<br>
<details>
<summary> <strong>2.13. Voting</strong> </summary>
<br>

* **2.13.1** Number of collected votes shall define the popularity of comments.

</details>
<br>
<details>
<summary> <strong>2.14. Location</strong> </summary>
<br>

* **2.14.1** The location of an event should be provided by Google Maps API.
   * **2.14.1.1** Android application of the system shall provide compatibility with Google Maps application.
   * **2.14.1.2** Web client of the system shall embed a Map in its body.

</details>
</ul>