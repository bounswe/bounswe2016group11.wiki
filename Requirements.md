##1.     Introduction  
 
###1.1 Purpose

The purpose of this document is to present a detailed description of the Collaborative Concept Mapping and Discovery System. It will explain the purpose and features of the system, the interfaces of the system, what it shall do, the constraints under which it should operate and how the system shall react to external stimuli. This document is intended for both the stakeholders and the developers of the system.
 
###1.2 Scope

This project involves building a crowdsourcing application to create a collaborative filtering of information and views that are shared by the crowds. The project aims to collect information subjects related to each other from users around the world. The users shall be able to introduce a topic (for discussion), indicate relationships between separate topics, and provide comments, questions, and resources. Users shall be creating a network of discussions made up of comments, questions, tweets, news, blogs etc; these interactions shall be buttressed by additional functionalities such as grading, reactions, and location information.

###1.3 Product Overview 

####1.3.1 Product Perspective

The primary mission of the Collaborative Concept Mapping and Discovery project is to provide collection of information about inter-related subjects across users from around the world and supporting an interface that provides visualization of these subjects. In addition to a web client, the application shall have a mobile client. An API shall be developed in order to allow interface with the server. 

####1.3.2 Product Functions

The users of the system shall be capable of seeing concepts as a graph where a central node is placed so as to represent a primary concept that may be a trending concept or a concept which the user has intendedly searched for and each other node of the graph represents related concepts to the primary concept. A user of this system shall be capable of having a profile, introducing new concepts, relating an existing concept to another one, grading posts and other users, tagging a post. The system shall be capable of doing semantic search to access topics or posts, and a recommendation system shall be in place to attract users to topics that they possibly would be interested in. 
         
####1.3.3 User characteristics

Collaborative Concept Mapping and Discovery system shall be able available to any user who is interested using the system. So the user profile shall include a variety of profiles ranging from everyday users who would just be interested in browsing the system for content that they might be interested or to catch up with a news development, to professionals with highly specific interest into area-related discussions.

###1.4 Definitions 

 * System: The software project that is being developed
 * User:  People who participate in the system who can contribute to the discussion in a variety of ways such as by introducing topics, posting to topics, making comments, tagging, grading posts etc. The users shall need to be registered to use the system.
 * Topic: The main concept under which the content on the system shall be organized. Topics are user-typed strings that work as the title to an ongoing discussion/conversation (which consist of "posts", see below).
 * Post: Specific contributions of content to a topic enclosed into a block, containing the user's details and the date and time it was submitted.
 * Relationship: Links built among two or more concepts by the users.
 * Tag: Strings of limited length that are used for marking topics or posts.
 * Administrator: People who oversee the system.
 * Grading: Positive or negative feedback about a post, provided by other users.
 * Profile: A structure in the system where each user can share her/his personal information and any content they contributed to the system.
 * Comment: opinions of users about a topic


############ÖZGÜR ---- SEARCH

***

**1.** The content of the web site(which consists of topics, comments, users, tags, concepts) shall be search-1. able by the users.

**1.1** In the search result, topics will listed via semantic search using tags and topic names.

**1.2** Search preferences shall be customizable(Time of creation, popularity, location etc.).

**1.2.1** Users shall be able to search posts by location.

**1.2.1.1** Resolution of the location shall be changeable to city, district, country, continent.

**1.2.1.2** Auto-completed location names shall be available.

**1.2.1.3** Users shall be able to see top X popular topics in the searched location.

**1.3** Multiple search preferences at a time shall be available to the user.

**1.4** Searching in a post shall be available, instead of searching all the content of the web  site.

**2.** The users shall be able to search the registered users to see their profile and contributions to the site.

**2.1** Registered users shall be able to hide themselves from being resulted at the search page.

**2.2** Non-English character sets shall be available for the user search.


***

#########ÖZGÜR --- SEARCH ----END