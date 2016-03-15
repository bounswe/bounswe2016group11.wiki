##Software Requirements Specification Document
###1.     Introduction   
1.1 Purpose

The purpose of this document is to present a detailed description of the Collaborative Concept Mapping and Discovery System. It will explain the purpose and features of the system, the interfaces of the system, what it shall do, the constraints under which it should operate and how the system shall react to external stimuli. This document is intended for both the stakeholders and the developers of the system.
 
1.2 Scope

This project involves building a crowdsourcing application to create a collaborative filtering of information and views that are shared by the crowds. The project aims to collect information subjects related to each other from users around the world. The users shall be able to introduce a topic (for discussion), indicate relationships between separate topics, and provide comments, questions, and resources. Users shall be creating a network of discussions made up of comments, questions, tweets, news, blogs etc; these interactions shall be buttressed by additional functionalities such as grading, reactions, and location information.

1.3 Product Overview 

1.3.1 Product Perspective

The primary mission of the Collaborative Concept Mapping and Discovery project is to provide collection of information about inter-related subjects across users from around the world and supporting an interface that provides visualization of these subjects. In addition to a web client, the application shall have a mobile client. An API shall be developed in order to allow interface with the server. 

1.3.2 Product Functions

The users of the system shall be capable of seeing concepts as a graph where a central node is placed so as to represent a primary concept that may be a trending concept or a concept which the user has intendedly searched for and each other node of the graph represents related concepts to the primary concept. A user of this system shall be capable of having a profile, introducing new concepts, relating an existing concept to another one, grading posts and other users, tagging a post. The system shall be capable of doing semantic search to access topics or posts, and a recommendation system shall be in place to attract users to topics that they possibly would be interested in. 
         
1.3.3 User characteristics

Collaborative Concept Mapping and Discovery system shall be able available to any user who is interested using the system. So the user profile shall include a variety of profiles ranging from everyday users who would just be interested in browsing the system for content that they might be interested or to catch up with a news development, to professionals with highly specific interest into area-related discussions.

1.4 Definitions 

 * System: The software project that is being developed
 * User:  People who participate in the system who can contribute to the discussion in a variety of ways such as by introducing topics, posting to topics, making comments, tagging, grading posts etc. The users shall need to be registered to use the system.
 * Topic: The main concept under which the content on the system shall be organized. Topics are user-typed strings that work as the title to an ongoing discussion/conversation (which consist of "posts", see below).
 * Post: Specific contributions of content to a topic enclosed into a block, containing the user's details and the date and time it was submitted.
 * Relationship: Links built among two or more concepts by the users.
 * Tag: Strings of limited length that are used for marking topics or posts.
 * Administrator: People who oversee the system.
 * Grading: Positive or negative feedback about a post, provided by other users.
 * Profile: A structure in the system where each user can share her/his personal information and any content they contributed to the system.

###2. Requirements

Any registered user shall be able to introduce topics (topics are the main structures under which the content on the system is organized - see Definitions).
 While introducing a topic, the user shall be allowed to contribute a content to start the discussion (to see what a “content” may consist of, See requirement 2.2.1).
If the user tries to introduce a topic that already exists, the user shall be notified and prevented from creating the duplicate topic, and shall be directed to the said topic page.
Any registered user shall be able to contribute content to a topic. Specific contributions of content to a topic shall be named “posts” and may take the shape of "comments" or "outside content".
Comments shall be input consisting of a string.
The users shall be able to mark their comments as “questions” (see Requirement 7).
The users shall be able to search for questions within a topic (for other functionalities regarding searching, see Requirements 2.8 and 2.9)
 Outside content shall be input that are introduced from other web sites
Outside content may take the form of tweets, videos, pictures news stories, blog posts.
Any registered user shall be able to introduce outside content with just entering the link to a dedicated interface (to the tweet, video, etc.)
Registered users shall be able to see the contents of the link in the post without the need of traveling to the source site, within the length constraints set by the web site administration.
Registered users shall be able to find information within the web page as to content from which media/web sites are supported.
Posts may pertain to a topic or to another post (under a topic).
Any registered user shall be able to contribute a summary of a post, should they deem it too lengthy and worthy of summarization.
The summary for a post shall be accessible through a link placed on the post.
Registered users shall be able to mark topics and posts with strings of limited length called “tags”.
Any registered user shall be able to add tags to a topic or post without additional navigation.
Any registered user shall be able to see tags that a topic or post received without additional navigation.
Registered users shall be able to search for topics and posts using tags.
Any registered user shall be able to indicate that a “relationship” exists between two or more topics.
Registered users shall be able to specify the relationship between a current topic and others without additional navigation.
When examining a topic, registered users shall be able to see the topics that are related to this topic, with the strength of the relationship (i.e. how much other people were likely to indicate this relationship) shall be visible (See requirements regarding visualisation and interface, Requirements 2.17 through 2.19).
Registered users shall be able to see the past relationships they specified from their user page (See requirements regarding user functionality, Requirement 2.17 through 2.26)
Any registered user shall be able to suggest that a post needs editing for grammar, content, and clarity.
Registered users shall be able to highlight and comment sections that need editing using a dedicated interface, which shall be forwarded to the poster.
The owner of the post shall be able to accept or reject the changes suggested by other users.
The owner of the post shall be able to see the name/reputation of the person suggesting edits. (See requirements regarding user functionality, Requirement _____)
Any administrator shall be able to merge two or more topics that they deem too close to each other content wise.
The topic that now hosts the topics that were merged shall contain a warning notifying the registered users of the merging.
If a merging happens, the posts from all merged topics shall be pooled and chronologically organized.
Any registered user shall be able to see a topic's original poster and top contributors on the page of pertaining to the topic
