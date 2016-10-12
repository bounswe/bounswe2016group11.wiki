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

 **Topic:** The main concept under which the content on the system shall be organized. Topics are user-typed strings that work as the title to an ongoing discussion (which consist of "posts", see below).

 **"Global view" of the application:** This is the main view of the application, where topics are presented inside circles, and the relations between topics are denoted with arrows.

 **In focus:** A topic that is "in focus" is a topic that is in a special situation in the global view. When a user clicks on a topic in the global view, circle of the topic is highlighted and moved to the center of the screen, more information regarding the topic is presented inside the circle (e.g. tags, number of posts and posters), and topics related to the current topic are shown around the topic with relations denoted by arrows - this is what being "in focus" is. Only one topic can be "in focus" at once.

 **Discussion page:** Discussion page is the page that belongs to a topic. Posts regarding the topic are shown in this screen - the users can post under this topic from this screen. The discussion page of a topic can be reached through a variety of ways.

 **Post:** Specific contributions of content to a topic enclosed into a block, containing the user's details and the date and time it was submitted.

 **Relationship:** Links built among two or more concepts by the users.

 **Tag:** Strings of limited length that are used for marking topics or posts.

 **Administrator:** People who oversee the system.

 **Grading:** Positive or negative feedback about a post, provided by other users.

 **Profile:** A structure in the system where each user can share her/his personal information and any content they contributed to the system.

###2. Requirements

####Functional Requirements

* **2.1.	Any registered user shall be able to introduce topics** (topics are the main structures under which the content on the system is organized - see 1.4 Definitions).

    * 2.1.1.	 While introducing a topic, the user shall be allowed to contribute a content to start the discussion (to see what a “content” may consist of, See Requirement 2.2).

    * 2.1.2.	If the user tries to introduce a topic that already exists, the user shall be notified and prevented from creating the duplicate topic, and shall be directed to the said topic page.

* **2.2.	Any registered user shall be able to contribute content to a topic. Specific contributions of content to a topic shall be named “posts” and may take the shape of "comments" or "outside content".**

    * 2.2.1.	Comments shall be input consisting of a string with maximum length of 1000.

    * 2.2.2.	 Outside content shall be links to other web sites, introduced by users.

    * 2.2.3.	Each posts shall pertain to a topic.
        
       * 2.2.3.1. Additionally, user shall be able to indicate that the post pertains to other additional topics without changing the original topic that the post belongs to.

    * 2.2.4.    Registered users shall be able to add comments under a post, but users shall not add subcomment or posts under a comment that belongs to a post.

* **2.3.	Registered users shall be able to label topics and posts with strings called “tags”.**

    * 2.3.1.	A tag shall contain at most 30 characters.

    * 2.3.1     A tag shall not contain any non-English characters.

    * 2.3.2.	Any registered user shall be able to see tags that a topic or post received without additional navigation.

    * 2.3.3.    Registered users shall be able to search for topics and posts using tags.

* **2.4.	Any registered user shall be able to indicate that a “relationship” exists between two or more topics.**

    * 2.4.1.	Registered users shall be able to specify the relationship between a current topic and others without additional navigation.

    * 2.4.2.	Registered users shall be able to see the past relationships they specified from their user page (See requirements regarding user functionality, Requirement 2.9 through 2.15)

* **2.5.	The users shall be able to see topics and their relationships in home page which is called "Global View"**

    * 2.5.3.      Registered users shall be able to navigate to a topic from the "Global View".

* **2.6.	The content of the application (which consists of topics, comments, users, tags, concepts) shall be searchable by the users.**

    * 2.6.1.	In the search result, topics shall be listed via semantic search using tags and topic names.

    * 2.6.2.    When user enters the keyword he wants to search, candidate corrections to this keyword shall be determined by automatic spelling correction.

    * 2.6.3.	Search preferences shall be customizable (time of creation, popularity, location etc.).

        * 2.6.3.1.	Users shall be able to search posts by location.

            * 2.6.3.1.1.	Resolution of the location shall be changeable to city, district, country, continent.

            * 2.6.3.1.2.	Auto-completed location names shall be available.

            * 2.6.3.1.3.	Users shall be able to see top X popular topics in the searched location.

   * 2.6.4.	Multiple search preferences at a time shall be available to the user.

   * 2.6.5.	Searching in a topic shall be available, instead of searching all the content of the application.

* **2.7.	The users shall be able to search the registered users to see their profile and contributions to the site.**

   * 2.7.1.	Non-English character sets shall be available for the user search.

   * 2.7.2.     When searching for a keyword, the user shall be provided with automatic spelling correction

* **2.8.	Users shall be able to grade the accuracy of a post.**

    * 2.8.1.	 Record of accuracy shall have a weighted impact on how influential the grade is.

    * 2.8.2.	 Grading shall be easily accessible from the original post.

    * 2.8.3. 	Users shall be able to see the grade that a certain post has received in order to decide whether or not to trust the contributions.

    * 2.8.4.	The users shall be able to undo their grading to a post.

    * 2.8.5.	Registered users shall be able to see their highest graded posts on their profile page so that the other users can see their top-rated contributions.

        * 2.8.5.1.	Users shall be able to curate the shown posts.

        * 2.8.5.2.	Interested users can click the posts to link to the actual discussion page.

* **2.9.	Registered users shall be able to react to posts with a list of emotions (which are Happy, Sad, Surprised, Angry).**

    * 2.9.2.	 Users shall be able to see how others reacted to the same post.

    * 2.9.3.	Registered users shall be able to undo their reaction to a post.

* **2.10.	While navigating the application, the users shall be able to see topics as written inside circles, and circles connected to each other with arrows as described in Requirements 2.5.1 through 2.5.4. This view is called the "global view" of the application (See 1.4 Definitions).**

    * 2.10.1.   When a user clicks on any of the topics represented by circles, this topic shall become "in focus", that is, the circle encompassing the topic shall navigate to the center of the screen and shall be highlighted (see 1.4 Definitions).

         * 2.10.1.1. When a topic is "in focus", more information regarding the topic (i.e. number of posts, number of posters, popular tags) shall be shown.

         * 2.10.1.2. When a topic is "in focus", other topics that are related most closely to the current topic shall be presented around this topic, with arrows showing the most popular relationships among these topics.

    * 2.10.3.   When a topic is "in focus", if the user clicks once more onto the topic, the views of the circles shall disappear, and the user shall be directed to the "discussion page" belonging to the topic.

        * 2.10.3.1. In the "discussion page" of a topic, the user shall be able to see posts pertaining to the topic.

        * 2.10.3.2. In the "discussion page" of a topic, the user shall be able to see posts belonging to other topics, yet indicated by the poster to be also related to the current topic, as described in Requirement 2.2.3.1.

        * 2.10.3.3. In the "discussion page" of a topic, if a user clicks the "zoom out" button, the user shall again be directed to the global view with the current topic being "in focus", as described in Requirement 2.10.1.       

* **2.11.	Registered users shall be able to see recommended and popular topics, and posts from the users they follow in the home page.**

    * 2.11.2.   Registered users shall be able to see popular topics based on location.

    * 2.11.3.	Non-registered users shall only see popular topics.

    * 2.11.5.	Registered users shall be able to ask for more recommendations at any time.

* **2.12.	Registered users shall be able to create a profile so that people can learn about the user and their contributions.**

    * 2.12.1. 	User profiles shall have room to include their contact information.

    * 2.12.2. 	User profiles shall have an area to write a small summary of themselves.

    * 2.12.3. 	User profiles shall have an area with a selection of the highest rated posts.

    * 2.12.4.	 User profiles shall contain an optional profile picture.

    * 2.12.5.	 Users shall have a unique username.

* **2.13.	Registered users shall be able to delete all or some of their previous contributions.**

    * 2.13.2.	Users cannot recover any post that has been deleted.

* **2.14.	Registered users shall be able to delete their account.**

    * 2.14.1.   When the user deletes her account, all of her posts shall be deleted from the system. 


####Non-functional Requirements

* **2.16. Accessibility** 

    * 2.16.1. The system should be implemented as both Android application and web application.
    * 2.16.2. The web application shall be supported by Google Chrome.

* **2.17. Security**
    * 2.17.1. The system shall assure the safety of the credentials of the users by using a hashing algorithm.
    * 2.17.2. The system shall encrypt user passwords.
    * 2.17.3. The system shall block any possible malicious access.

* **2.18. Efficiency**
    * 2.18.1. Minimum average response time of system and application shall be at most 5 seconds.

* **2.19. Design & Usability**
    * 2.19.1. The graphical user interface of web application shall be compatible with screens with 1080P resolution and RGB screens.
    * 2.19.3. The system shall be available for programmable function keys.
    * 2.19.4. The content of any text in the system shall not exceed 10000 characters.

  