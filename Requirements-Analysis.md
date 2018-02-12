**Community**: A number of people who share some goals, yet they have individual interests, talents, characteristics.

**System**: The whole of web and android platform on which the community interacts.

**Guest**: A person who is not a member of the community but a visitor.

**User**: A person who has an account on the community.

**Admin**: A person who is responsible for the sustainability of the system.

**Moderator**: A person who is responsible for the moderation of a group.

**Group**: A number of people who shares the same interest.

**Group member**: A person who is a member of a group.

**Template**: Group specific post structure that enables specifying certain properties of an interest item.

**Event**: A template that has a certain place and a specific time interval fields.

**Username**: A unique sequence of characters used to identify a user and allow access to the system.

**Password**: A secret sequence of characters used by users to prove their right to enter the system.

**Database**: An organized collection of data.

**Interface**: The visual part of the system.

**Profile**: A number of specific information about a user.

**Tag**: A descriptive word or phrase applied to an item.

**Item**: An article, an image or basically anything a user shares on the platform.

**Annotation**: Explanatory content attached to an item.

**Creator**: A person who creates an item or a group.

# Requirements
## 1. Functional Requirements
### 1.1 User Requirements
#### 1.1.1 Member Users
* 1.1.1.1 Sign Up
    * The users are expected to sign up via providing their necessary information
(i.e., name, surname, e-mail address) or their Facebook accounts.
* 1.1.1.2 Communication
    * Users should be able to follow and send personal message to each
other.
* 1.1.1.3 Profile
    * 1.1.1.3.1 The users will be able to select the cultural activities they are interested.
In this way, they will only be aware of the activities they are interested in
and not spammed by other activities.
* 1.1.1.4 Contribution
    * 1.1.1.4.1 The users are expected to create pages for both upcoming and already
passed events that include the information on the performing artist(s), the
venue (location), the date, and the price of the event.
    * 1.1.1.4.2 The location of an event should be provided
by Google Maps API.
* 1.1.1.5 Tagging
    * 1.1.1.5.1 Additional information may also be provided (i.e., rock music, musical theater) via semantic tags
that may include genre, artists country of origin and any other piece of
information related to the event.
* 1.1.1.6 Searching 
* 1.1.2.6.1 Guest users should also be able to search for other users and events.
    * 1.1.2.6.1.1 Searching process should consider all the information available in the personal
profiles and the event pages.
    * 1.1.2.6.1.2 The application should also allow semantic search, which will try to find semantically similar users and events based on the context information provided in the semantic tags.
    * 1.1.2.6.1.3 User should be able to filter the events in a city or district.
* 1.1.1.7 Attendance
    * 1.1.1.7.1 If the event is already passed, then the users should be able mark it as attended.
    * 1.1.1.7.2 If not, they should be able to mark it as will attend, may attend, or won't attend.
* 1.1.1.8 Voting
    * 1.1.1.8.1 Both the users and the events should be able to be voted and commented on by the users.
    * 1.1.1.8.2 Comments should also be votable by the users.
* 1.1.1.9 Recommendation 
    * 1.1.1.9.1 It should recommend events to the users, based on their event histories, the users they follow and their interests (e.g., hiking, cycling, music) that is selected after first sign in and can be updated on the personal profile pages.
* 1.1.1.10 Annotation
    * 1.1.1.10.1 Users will be able to annotate the event information and multimedia that may have been added to an event page with explanations, questions, answers, geographical references, and links. 
#### 1.1.2 Guest Users
* 1.1.2.1 Guests users can only see the actions that are done by the members
and cannot take any action.
* 1.1.2.2 Guest users should also be able to search for public content, meaning, other users and events in the same way as member users can do.
## 2. Non-Functional Requirements
### 2.1 Availability
* 2.1.1 The application is expected to have a web and mobile (Android) client.
* 2.1.2 The system language should be English.
### 2.2 Annotations
* 2.2.1 The W3C Web Annotation Data Model shall be used to annotate items.


  
