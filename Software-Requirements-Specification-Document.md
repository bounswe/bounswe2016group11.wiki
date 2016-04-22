##Software Requirements Specification Document
###1.     Introduction   
**1.1 Purpose**

The purpose of this document is to present a detailed description of the Collaborative Concept Mapping and Discovery System. It will explain the purpose and features of the system, the interfaces of the system, what it shall do, the constraints under which it should operate and how the system shall react to external stimuli. This document is intended for both the stakeholders and the developers of the system.
 
**1.2 Scope**

This project involves building a crowdsourcing application to create a collaborative filtering of information and views that are shared by the crowds. The project aims to collect information subjects related to each other from users around the world. The users shall be able to introduce a topic (for discussion), indicate relationships between separate topics, and provide comments, questions, and resources. Users shall be creating a network of discussions made up of comments, questions, tweets, news, blogs etc; these interactions shall be buttressed by additional functionalities such as grading, reactions, and location information.

**1.3 Product Overview** 

> **1.3.1 Product Perspective**

The primary mission of the Collaborative Concept Mapping and Discovery project is to provide collection of information about inter-related subjects across users from around the world and supporting an interface that provides visualization of these subjects. In addition to a web client, the application shall have a mobile client. An API shall be developed in order to allow interface with the server. 

> **1.3.2 Product Functions**

The users of the system shall be capable of seeing concepts as a graph where a central node is placed so as to represent a primary concept that may be a trending concept or a concept which the user has intendedly searched for and each other node of the graph represents related concepts to the primary concept. A user of this system shall be capable of having a profile, introducing new concepts, relating an existing concept to another one, grading posts and other users, tagging a post. The system shall be capable of doing semantic search to access topics or posts, and a recommendation system shall be in place to attract users to topics that they possibly would be interested in. 
         
> **1.3.3 User characteristics**

Collaborative Concept Mapping and Discovery system shall be able available to any user who is interested using the system. So the user profile shall include a variety of profiles ranging from everyday users who would just be interested in browsing the system for content that they might be interested or to catch up with a news development, to professionals with highly specific interest into area-related discussions.

**1.4 Definitions** 

 **System:** The software project that is being developed

 **User:**  People who participate in the system who can contribute to the discussion in a variety of ways such as by introducing topics, posting to topics, making comments, tagging, grading posts etc. The users shall need to be registered to use the system.

 **Topic:** The main concept under which the content on the system shall be organized. Topics are user-typed strings that work as the title to an ongoing discussion/conversation (which consist of "posts", see below).

 **Post:** Specific contributions of content to a topic enclosed into a block, containing the user's details and the date and time it was submitted.

 **Relationship:** Links built among two or more concepts by the users.

 **Tag:** Strings of limited length that are used for marking topics or posts.

 **Administrator:** People who oversee the system.

 **Grading:** Positive or negative feedback about a post, provided by other users.

 **Profile:** A structure in the system where each user can share her/his personal information and any content they contributed to the system.

###2. Requirements

####Funtional Requirements

* **2.1.	Any registered user shall be able to introduce topics** (topics are the main structures under which the content on the system is organized - see 1.4 Definitions).

    * 2.1.1.	 While introducing a topic, the user shall be allowed to contribute a content to start the discussion (to see what a “content” may consist of, See Requirement 2.2).

    * 2.1.2.	If the user tries to introduce a topic that already exists, the user shall be notified and prevented from creating the duplicate topic, and shall be directed to the said topic page.

* **2.2.	Any registered user shall be able to contribute content to a topic. Specific contributions of content to a topic shall be named “posts” and may take the shape of "comments" or "outside content".**

    * 2.2.1.	Comments shall be input consisting of a string.

       * 2.2.1.1.	The users shall be able to mark their comments as “questions”.

       * 2.2.1.2.	The users shall be able to search for questions within a topic (for other functionalities regarding 
searching, see Requirements 2.9 and 2.10).

    * 2.2.2.	 Outside content shall be input that are introduced from other web sites

       * 2.2.2.1.	Outside content may take the form of tweets, videos, pictures news stories, blog posts.
       * 2.2.2.2.	Any registered user shall be able to introduce outside content with just entering the link to a dedicated interface (to the tweet, video, etc.)

       * 2.2.2.3.	Registered users shall be able to see the contents of the link in the post without the need of traveling to the source site, within the length constraints set by the web site administration.

       * 2.2.2.4.	Registered users shall be able to find information within the web page as to content from which media/web sites are supported.

    * 2.2.3.	Each posts shall pertain to a topic.
        
       * 2.2.3.1. Additionally, user shall be able to indicate that the post pertains to other additional topics without changing the original topic that the post belongs to.

    * 2.2.4.	Any registered user shall be able to contribute a summary of a post if they find it too lengthy and worthy of summarization.

        * 2.2.4.1.	The summary for a post shall be accessible through a link placed on the post.

* **2.3.	Registered users shall be able to mark topics and posts with strings of limited length called “tags”.**

    * 2.3.1.	Any registered user shall be able to add tags to a topic or post without additional navigation.

    * 2.3.2.	Any registered user shall be able to see tags that a topic or post received without additional navigation.

    * 2.3.3.	Registered users shall be able to search for topics and posts using tags.

    * 2.3.4.	Registered users shall be able tag users to a topic. 

        * 2.3.4.1	Registered users shall be able to change their notification settings.

        * 2.3.4.2.	Registered users shall be able to prevent themselves from being tagged.

        * 2.3.4.3.	Registered users shall be able to tag multiple people to ask for their contribution.

    * 2.3.5.	Registered users shall be able to tag posts to link concepts, topics, people and locations

        * 2.3.5.1.	The system shall be able to automatically find relationships.

        * 2.3.5.2.	The system shall be able to show relationships as indicated in 2.5.2

* **2.4.	Any registered user shall be able to indicate that a “relationship” exists between two or more topics.**

    * 2.4.1.	Registered users shall be able to specify the relationship between a current topic and others without additional navigation.

    * 2.4.2.	When examining a topic, registered users shall be able to see the topics that are related to this topic, with the strength of the relationship (i.e. how much other people were likely to indicate this relationship) shall be visible (See requirements regarding visualization and interface, Requirements 2.5).

    * 2.4.3.	Registered users shall be able to see the past relationships they specified from their user page (See requirements regarding user functionality, Requirement 2.10 through 2.16)

    * 2.4.4.    When a registered user is attempting to define a relationship, the user shall be asked to provide the direction and the type of the relationship as in \<Topic A\> is \<related to\> \<Topic B\>, where Topic A and Topic B are any two topics, relation is of a user-defined type, and with it being possible to reverse the relationship by exchanging the positions of Topic A and Topic B.

* **2.5.	The relations between any two topics shall be indicated with one or more arrows that connects the two topics, with arrows carrying visible tags that denote the type of the relationship.**

    * 2.5.1.      The topic names shall be represented inside circles.

    * 2.5.2.      The width of the arrows shall indicate the relationship strength between the two topics, with thicker arrows indicating stronger relationships.

    * 2.5.3.      Registered users shall be able to navigate to a different topic / discussion by clicking on to another topic that is connected to the current topic with one or more arrows.

    * 2.5.4.      The direction of the arrow shall mimic that of a sentence, that is, when a user indicates a relationship in the form of \<Topic A\> is \<related to\> \<Topic B\>, the direction of the arrow shall be from Topic A to Topic B, and vice versa (also see Requirement 2.4.4).

* **2.6.	Any registered user shall be able to suggest that a post needs editing for grammar, content, and clarity.**

    * 2.6.1.	Registered users shall be able to highlight and comment sections that need editing using a dedicated interface, which shall be forwarded to the poster.

    * 2.6.2.	The owner of the post shall be able to accept or reject the changes suggested by other users.

    * 2.6.3.	The owner of the post shall be able to see the name/reputation of the person suggesting edits. (See requirements regarding user functionality, Requirement 2.10 through 2.16)

* **2.7.	Any administrator shall be able to merge two or more topics that they find those to be too close to each other content wise.**

    * 2.7.1.	The topic that now hosts the topics that were merged shall contain a warning notifying the registered users of the merging.

    * 2.7.2.	If a merging happens, the posts from all merged topics shall be pooled and chronologically organized.

* **2.8.	Any registered user shall be able to see a topic's original poster and top contributors on the page of pertaining to the topic.**

* **2.9.	The content of the web site (which consists of topics, comments, users, tags, concepts) shall be searchable by the users.**

    * 2.9.1.	In the search result, topics shall be listed via semantic search using tags and topic names.

    * 2.9.2.	Search preferences shall be customizable(Time of creation, popularity, location etc.).

        * 2.9.2.1.	Users shall be able to search posts by location.

            * 2.9.2.1.1.	Resolution of the location shall be changeable to city, district, country, continent.

            * 2.9.2.1.2.	Auto-completed location names shall be available.

            * 2.9.2.1.3.	Users shall be able to see top X popular topics in the searched location.

   * 2.9.3.	Multiple search preferences at a time shall be available to the user.

   * 2.9.4.	Searching in a post shall be available, instead of searching all the content of the web  site.

* **2.10.	The users shall be able to search the registered users to see their profile and contributions to the site.**

   * 2.10.1.	Registered users shall be able to hide themselves from being resulted at the search page.

   * 2.10.2.	Non-english character sets shall be available for the user search.


* **2.11.	Users shall be able to grade the accuracy of a post.**

    * 2.11.1.	 Record of accuracy shall have a weighted impact on how influential the grade is.

    * 2.11.2.	 Grading shall be easily accessible from the original post.

    * 2.11.3. 	Users shall be able to see the grade that a certain post has received in order to decide whether or not to trust the contributions.

        * 2.11.3.1.	User grades shall be visible at the top of the user page.

        * 2.11.3.2.	Users cannot hide their grades.

    * 2.11.4.	The users shall be able to undo their grading to a post.

    * 2.11.5.	Registered users shall be able to see their highest graded posts on their profile page so that the other users can see their top-rated contributions.

        * 2.11.5.1.	Users shall be able to curate the shown posts.

        * 2.11.5.2.	Users can turn this feature on or off.

        * 2.11.5.3.	Interested users can click the posts to link to the actual discussion page.

* **2.12.	Registered users shall be able to react to posts with a list of emotions (which are Happy, Sad, Excited, Angry, Anxious).**

    * 2.12.1.	The reaction buttons shall be close to the original post.

    * 2.12.2.	 Users shall be able to see how others reacted to the same post.

    * 2.12.3.	Registered users shall be able to undo their reaction to a post.


* **2.13.	While navigating the application, the users shall be able to see topics as written inside circles, and circles connected to each other with arrows as described in Requirements 2.5.1 through 2.5.4.**

    * 2.13.1.   When a user clicks on any of the topics, this topic shall become "in focus", that is, the circle encompassing the topic shall navigate to the center of the screen, and more information regarding the topic (i.e. number of posts, number of posters, popular tags) shall be shown.

         * 2.13.1.1. In this case, other topics that are related most closely to the current topic shall be presented around this topic, with arrows showing the most popular relationships among these topics.

    * 2.13.2.   When a topic is "in focus", if the user clicks on another topic on the screen, the previous topic shall no longer be "in focus", with the newly clicked topic now being "in focus".

    * 2.13.3.   When a topic is "in focus", if the user clicks once more onto the topic, the views of the circles shall disappear, and the user shall be directed to the discussion page under the topic, where the user shall be able to see posts pertaining to the topic.

        * 2.13.3.1. When viewing a discussion under a topic, if a user clicks the "zoom out" button, the user shall again be directed to the view with the current topic being "in focus", as described in Requirement 2.13.1.

* **2.14.	Registered users shall be able to see related topics and posts in a suggested area of the home page.**

    * 2.14.1. 	Registered users shall be able to modify the criteria for relevancy

    * 2.14.2.	Registered users shall be able to turn this feature on or off

* **2.15.	Users shall be able to see trending topics**

    * 2.15.1.	Users shall be able to see trending topics  and posts according to their popularity

    * 2.15.2.	Users shall be able to see trending topics on their homepage or on a separate section called trending topics.

    * 2.15.3.	Users shall be able to see trending topics based on location.

* **2.16.	Registered users shall be able to create a profile so that people can learn about the user and their contributions.**

    * 2.16.1. 	User profiles shall have room to include their contact information.

    * 2.16.2. 	User profiles shall have an area to write a small summary of themselves.

    * 2.16.3. 	User profiles shall have an area with a selection of the highest rated posts.

    * 2.16.4.	 User profiles shall contain an optional profile picture.

    * 2.16.5.	 Users shall have a unique username.

* **2.17.	Registered users shall be able to delete all or some of their previous contributions.**

    * 2.17.1.	Registered users shall be able to select individual posts to delete.

    * 2.17.2.	Users cannot recover any post that has been deleted.

* **2.18.	Registered users shall be able to see the identity of their current site administrator and their contact info.**

    * 2.18.1.	The current site administrator’s email and username shall be provided.

    * 2.18.2.	The current site administrator shall respond to questions and concerns within 24 hours of reception.

* **2.19.	Administrators shall be able to access to insider information**

    * 2.19.1.	Administrators shall be able to access to popular topics

    * 2.19.2.	Administrators shall be able to access to the total number of users

    * 2.19.3.	Administrators shall be able to access to the top searches

* **2.20.	Registered users shall be able to deactivate their account.**

    * 2.20.1.	Registered users shall be able to delete their account

* **2.21.	System administrators shall be able to ban users who contribute meaningless content to topics or spam topics.**

    * 2.21.1	Registered users shall be able to report entries that have inappropriate content.

    * 2.21.2.	System administrators shall receive notifications when a post or user gets highly negative ratings.

    * 2.21.3.	System administrators shall be able to appoint other administrators with varying privileges.

    * 2.21.4.	System administrators shall be able to ban users via IP or username

    * 2.21.5.	System administrators shall be able to permanently ban or suspend users.

* **2.22.	Users shall be able to recommend some topics, tweets or entries.**

    * 2.22.1.	Recommendations shall be made to specific people or be broadcast from the user page.

    * 2.22.2.	Users shall be able to share/recommend content via other media such as email or social networks.

    * 2.22.3.	Users shall be able to see the number of times a post is recommended.

* **2.23.	Users shall be able to receive recommendations about other topics and users.**

    * 2.23.1.	Users shall be able to see recommendations spontaneously after each login.

    * 2.23.2.	Users shall be able to ask for more recommendations at any time.

* **2.24.	Users shall be able to change the time resolution of the recommended content.**


####Non-functional Requirements

* **2.25. Accessibility** 

    * 2.25.1. The system should be implemented as both Android application and web application.
    * 2.25.2. The web application shall be supported by Google Chrome,Mozilla Firefox,Safari and Internet Explorer.
    * 2.25.3. The system shall work 7 days 24 hours except the maintenance periods.

* **2.26. Security**
    * 2.26.1. The system shall assure the safety of the credentials of the users by using a hashing algorithm.
    * 2.26.2. The system shall encrypt user passwords.
    * 2.26.3. The system shall block any possible malicious access.
    * 2.26.4. The system shall recover itself in any case of crash.

* **2.27. Efficiency**
    * 2.27.1. Minimum average response time of system and application shall be at most 2.5 seconds.

* **2.28. Design & Usability**
    * 2.28.1. The graphical user interface of the system shall be compatible with 2560x1600 ,1920x1200, 1680x1050,1024x768 800x600 and RGB screens.
    * 2.28.2. The graphical user interface of the system shall have dynamic page layout.
    * 2.28.3. The system shall have 100 help windows.
    * 2.28.3. The system shall be available for programmable function keys.
    * 2.28.4. The content of any text in the system shall not exceed 10000 characters.

* **2.29. Scalability**
    * 2.29.1. The system shall be able to accommodate 250000 users at a time.
    * 2.29.2. The system shall make an average of 3 mio transactions per minute.

  