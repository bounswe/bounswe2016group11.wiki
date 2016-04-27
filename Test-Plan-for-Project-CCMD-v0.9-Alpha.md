### Introduction
The test documentation below represents the template for user tests from users on the alpha pre-release version (v0.9) of the system for Project Collaborative Concept Mapping and Discovery (Project CCMD). The list of functionalities that are to be tested can be found further on in this document, presented as cases, ranging from Case 1 to 34. The implementation of the project CCMD v0.9 will have been complete by the time of the testing.

These tests will be conducted between December 8th and December 15th, 2016 with the contribution of 12 users including university students. Half of testers will be conducting the tests for test cases 1 through 17, with the rest conducting the tests for the cases 18 through 35. The testers will be recruited by the project team and will be social contacts of the project group. The recruitment period will be between December 1st and December 7th, 2016. The testers will have at most minimal familiarity with the project, so that the functionalities tested can be tested from the perspective of a casual user. The test results will be analyzed and reported by a 4-member team formed from the group members. The analysis team will be conducting the analyses between December 15th and 22nd, 2016. After the analysis is completed, the project team will convene at least once between December 23rd and 30th, 2016, to discuss the potential actions necessitated by the test results.

The reader of this document is invited to Project CCMD's GitHub account to observe and track the development of various aspects of Project CCMD, including the documentation and the issue system for release version 0.9: https://github.com/bounswe/bounswe2016group11.

### Test Cases

**TEST CASE ID:** 1

**Title:** A Registered User Creates A New Topic

**Related Requirements:** 2.1, 2.2

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** No topics and no relationships currently exist in the system.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks the related link to create a new topic.||Registered user is presented with the topic creation screen.||||
|2) Registered user enters the topic name. | "Hillary Clinton" |||||||
|3) Registered user clicks on tags segment to provide tags for the topic.||Three semantically related tags are suggested, depending on the situation of the remote database at the moment //DonaldTrump //BernieSanders //2016Elections ||||
|4) Registered user clicks on the tag 2016Elections to add the tag.| "2016Elections" |The tag is added.||||
|5) The user adds one more tag by typing. | Enters "//Democracy". |The tag //Democracy is added.||||
|6) The user leaves the check box for "Add Post" empty and clicks "OK" to finalize topic creation ||The user is directed to the global view with the topic Hillary Clinton in focus (to see what "in focus" means, see the 1.4 Dictionary in the [Software Requirements Specification Document](https://github.com/bounswe/bounswe2016group11/wiki/Software-Requirements-Specification-Document))||||

**TEST CASE ID:** 2

**Title:** A Registered User Creates A New Topic, Meanwhile Introducing a Relationship

**Related Requirements:** 2.1, 2.2, 2.3, 2.4

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** A topic (Hillary Clinton) exists in the system with no posts, and two tags which are //Primaries and //Wifey.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks the related link to create a new topic.||Registered user is presented with the topic creation screen.||||
|2) Registered user enters the topic name. | Topic name is "Donald Trump" |||||||
|3) Registered user clicks on tags segment to provide tags for the topic.||Three semantically related tags are suggested, depending on the situation of the remote database at the moment, which are//2016Elections //RepublicanParty //Primaries ||||
|4) Registered user clicks on the tag //2016Elections to add the tag.|2016Elections|The tag is added.||||
|5) The user clicks on the relevant part to add a relationship ||A mini pop up screen for adding relationship is opened, where the participant is asked for the type, direction, and the second referent of this relationship. Hillary Clinton is suggested as a potential second referent||||
|6) The user accepts the Hillary Clinton suggestion and enters a relationship, and closes the add relationship window affirmatively | The relationship entered is \<Donald Trump\> \<may compete with\> \<Hillary Clinton\> | The user is directed back to the topic creation screen. The newly added relationship is visible on the screen under the part of relationships.||||
|7) The user leaves the check box for "Add Post" empty and clicks "OK" to finalize topic creation. ||The user is directed to the global view with the topic Donald Trump in focus. Close by, the topic Hillary Clinton is seen, with an arrow extending from Donald Trump to Hillary Clinton, on which it writes "may compete with".||||

**TEST CASE ID:** 3

**Title:** A Registered User Attempts to Recreate an Already Existing Topic

**Related Requirements:** 2.1

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** Two topics (Hillary Clinton, Donald Trump) exist in the system with no posts.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks the related link to create a new topic.||Registered user is presented with the topic creation screen.||||
|2) Registered user enters the topic name. | Topic name is "Hillary Clinton" |||||||
|3) The user leaves the check box for "Add Post" empty and clicks "OK" to finalize topic creation ||The user is warned that this topic already exists, and is directed to the discussion page for Hillary Clinton (which is currently empty).||||

**TEST CASE ID:** 4

**Title:** A Registered User Creates A New Topic with a Post Under It, Meanwhile Introducing a Relationship

**Related Requirements:** 2.1, 2.2

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** Two topics (Hillary Clinton, Donald Trump) exist in the system.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks the related link to create a new topic.||Registered user is presented with the topic creation screen.||||
|2) Registered user enters the topic name. | Topic name is "Barack Obama" |||||||
|3) Registered user clicks on tags segment to provide tags for the topic.||Three semantically related tags are suggested, depending on the situation of the remote database at the moment, which are //Retirement //USA //Elections2016 ||||
|4) The user ignores the suggestions and adds one tag by typing. | Enters "//ExPresidents". |The tag //ExPresidents is added.||||
|5) The user clicks on the relevant part to add a relationship ||A mini pop up screen for adding relationship is opened, where the participant is asked for the type, direction, and the second referent of this relationship. Donald Trump and Hillary Clinton is suggested as potential second referents||||
|6) The user leaves the check box for "Add Post" empty and clicks "OK" to finalize topic creation ||The user is directed to the global view with the topic Hillary Clinton in focus (to see what "in focus" means, see the 1.4 Dictionary in the [Software Requirements Specification Document](https://github.com/bounswe/bounswe2016group11/wiki/Software-Requirements-Specification-Document)||||
|7) The user accepts the Donald Trump suggestion and enters a relationship, and closes the add relationship window affirmatively.| The relationship entered is \<Donald Trump\> \<does not like\> \<Barack Obama\> | The user is directed back to the topic creation screen. The newly added relationship is visible on the screen.||||
|8) The user fills in the check box for "Add Post" and clicks "OK" to finalize topic creation ||The user is directed to the discussion page of the newly created topic Barack Obama, with new post creation dialog box open.||||
|9) The user fills in the post with text.| The text entered is: "I think Barack Obama is having great fun watching the 2016 election process!".|The user sees her post on top of the discussion page under the topic Barack Obama.||||



**TEST CASE ID:** 5

**Title:** A Registered User Introduces a Relationship Between Two Existing Topics

**Related Requirements:** 2.4, 2.5

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** Three topics (Hillary Clinton, Donald Trump,Barack Obama) exist in the system.  
**3)** Two relationships \<Donald Trump\> \<does not like\> \<Barack Obama\>, \<Donald Trump\> \<may compete with\> \<Hillary Clinton\> exist in the system.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks to a topic in "global page".|Hillary Clinton|The user is directed to the topic Hillary Clinton in focus.||||
|2) The user clicks on the relevant part to add a relationship. ||A mini pop up screen for adding relationship is opened, where the participant is asked for the type, direction, and the second referent of this relationship. Donald Trump and Barack Obama are suggested as a potential second referent.||||||
|3)The user accepts the Barack Obama suggestion and enters a relationship, and closes the add relationship window affirmatively.|The relationship entered is \<Hillary Clinton\> \<competed before\> \<Barack Obama\>|The user is directed back to the topic Hillary Clinton in focus. The newly added relationship is visible on the screen.||||

**TEST CASE ID:** 6

**Title:** A Registered User Strengthen a Relationship Between Two Topics

**Related Requirements:** 2.4, 2.5

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** Three topics (Hillary Clinton, Donald Trump,Barack Obama) exist in the system.  
**3)** Three relationships \<Donald Trump\> \<does not like\> \<Barack Obama\>, \<Donald Trump\> \<may compete with\> \<Hillary Clinton\> and \<Hillary Clinton\> \<competed before\> \<Barack Obama\> exist in the system.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks to a topic in "global page".|Hillary Clinton|The user is directed to the topic Hillary Clinton in focus.||||
|2) The user clicks on the relevant part to add a relationship. ||A mini pop up screen for adding relationship is opened, where the participant is asked for the type, direction, and the second referent of this relationship. Donald Trump and Barack Obama are suggested as a potential second referent.||||||
|3)The user accepts the Barack Obama suggestion and enters a relationship, and closes the add relationship window affirmatively.|The relationship entered is \<Hillary Clinton\> \<competed before\> \<Barack Obama\>|The user is directed back to the topic Hillary Clinton in focus. The added relationship is visible on the screen by thicker arrow.||||


**TEST CASE ID:** 7

**Title:** A Registered User Introduces a reverse Relationship Between Two Existing Topics that Have Relation Before

**Related Requirements:** 2.4, 2.5

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** Three topics (Hillary Clinton, Donald Trump,Barack Obama) exist in the system.  
**3)** Three relationships \<Donald Trump\> \<does not like\> \<Barack Obama\>, \<Donald Trump\> \<may compete with\> \<Hillary Clinton\> and \<Hillary Clinton\> \<competed before\> \<Barack Obama\> exist in the system.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks to a topic in "global page".|Barack Obama|The user is directed to the topic Barack Obama in focus.||||
|2) The user clicks on the relevant part to add a relationship. ||A mini pop up screen for adding relationship is opened, where the participant is asked for the type, direction, and the second referent of this relationship. Donald Trump and Hillary Clinton are suggested as a potential second referent.||||||
|3)The user accepts the Donald Trump suggestion and enters a relationship, and closes the add relationship window affirmatively.|The relationship entered is \<Barack Obama\> \<was the man of\> \<Donald Trump\>|The user is directed back to the topic Barack Obama in focus. The newly added relationship is visible on the screen.||||


**TEST CASE ID:** 8

**Title:** A Guest User Searches for a Topic and Finds it.

**Related Requirements:** 2.7

**Preconditions:** System is up and running. Topic with name "Jennifer Lopez" which has been searched 10 times before by any user, topic with name "Jennifer Lawrence" searched 15 times before by any user, topic with name "Jennifer Aniston" searched 14 times before by any user exist in topic database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Guest user finds Search Bar on the current page.||||||
|2) Guest user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Lawrence". Below the Search Bar, a search results screen pops up. "Jennifer Lawrence", "Jennifer Aniston" and "Jennifer Lopez are listed respectively on search results screen."||||
|3) Guest user chooses "Jennifer Lopez" from the search results screen.||In the search bar, "Jennifer Lopez" appears.||||
|4) Guest user clicks Search button.||A topic page associated with "Jennifer Lopez" will be loaded.||||


**TEST CASE ID:** 9

**Title:** A Guest User Searches for a Topic and Fails to Find it.

**Related Requirements:** 2.7

**Preconditions:** System is up and running. Topic with name "Jennifer Lopez" which has been searched 10 times before by any user, topic with name "Jennifer Lawrence" searched 15 times before by any user, topic with name "Jennifer Aniston" searched 14 times before by any user exist in topic database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Guest user finds Search Bar on the current page.||||||
|2) Guest user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Lawrence". Below the Search Bar, a search results screen pops up. "Jennifer Lawrence", "Jennifer Aniston" and "Jennifer Lopez are listed respectively on search results screen."||||
|3) Guest user goes on typing keyword.|keyword "Jennifer Lee"|Autocomplete does not offer anything. Search results screen is empty. In the search bar, "Jennifer Lee" appears.||||
|4) Guest user clicks Search button.||A page that contains a text "no such a result" will be loaded. This page will contain a HomePage button.||||


**TEST CASE ID:** 10

**Title:** A Registered User Sets Her/His Search Preferences 

**Related Requirements:** 2.7

**Precondition 1:** System is up and running. Time of creation, latest posted, highest rated and location exist as preferences.

**Precondition 2:** User is logged in the system.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find navigation bar on the current page.||||||
|2) Find Search Preferences Button and click it.||Search Preferences Page will be loaded. Time of creation, latest posted, highest rated and location options will be displayed with check boxes.||||
|3) Check "latest posted"||||||
|4) Click Save Button.||Home Page will be loaded.||||

**TEST CASE ID:** 11

**Title:** A Registered User Searches for a Topic and Finds it.

**Related Requirements:** 2.7

**Precondition 1:** System is up and running. Topic with name "Jennifer Lopez" latest posted in 02/03/2016, topic with name "Jennifer Lawrence" latest posted in 15/04/2016, topic with name "Jennifer Aniston" latest posted in 23/04/2016 exist in topic database.

**Precondition 2:** User is logged in.

**Precondition 3:** Search Preference of user is "latest posted".


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered user finds Search Bar on the current page.||||||
|2) Registered user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Aniston". Below the Search Bar, a search results screen pops up. "Jennifer Aniston", "Jennifer Lawrence" and "Jennifer Lopez" are listed respectively on search results screen."||||
|3) Registered user chooses "Jennifer Lopez" from the search results screen.||In the search bar, "Jennifer Lopez" appears.||||
|4) Registered user clicks Search button.||A topic page associated with "Jennifer Lopez" will be loaded.||||

**TEST CASE ID:** 12

**Title:** A Registered User Searches for a Topic and Fails to Find it.

**Related Requirements:** 2.7

**Precondition 1:**System is up and running. Topic with name "Jennifer Lopez" latest posted in 02/03/2016, topic with name "Jennifer Lawrence" latest posted in 15/04/2016, topic with name "Jennifer Aniston" latest posted in 23/04/2016 exist in topic database.

**Precondition 2:** User is logged in.

**Precondition 3:** Search Preference of user is "latest posted".


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered user finds Search Bar on the current page.||||||
|2) Registered user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Aniston". Below the Search Bar, a search results screen pops up. "Jennifer Aniston", "Jennifer Lawrence" and "Jennifer Lopez" are listed respectively on search results screen."||||
|3) Registered user goes on typing keyword.|keyword "Jennifer Lee"|Autocomplete does not offer anything. Search results screen is empty. In the search bar, "Jennifer Lee" appears.||||
|4) Registered user clicks Search button.||A page that contains a text "no such a result" will be loaded. This page will contain a HomePage button.||||

**TEST CASE ID:** 13

**Title:** A Registered User Searches for a Topic with a Search History.

**Related Requirements:** 2.7

**Precondition 1:**System is up and running. Topic with name "Jennifer Lopez" latest posted in 02/03/2016, topic with name "Jennifer Lawrence" latest posted in 15/04/2016, topic with name "Jennifer Aniston" latest posted in 23/04/2016 exist in topic database.

**Precondition 2:** User is logged in.

**Precondition 3:** Search Preference of user is "latest posted".

**Precondition 4:** "Jennifer Lopez" was searched before by this user.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered user finds Search Bar on the current page.||||||
|2) Registered user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Lopez". Below the Search Bar, a search results screen pops up. "Jennifer Lopez" in bold characters, "Jennifer Aniston" and "Jennifer Lawrence" in normal characters are listed respectively on search results screen."||||
|3) Registered user chooses "Jennifer Aniston" from the search results screen.||In the search bar, "Jennifer Aniston" appears.||||
|4) Registered user clicks Search button.||A topic page associated with "Jennifer Aniston" will be loaded.||||

**TEST CASE ID:** 14

**Title:** Any User Searches for a Registered User.

**Related Requirements:** 2.8

**Preconditions:** Mary Smith and Mary Anthony(with preference not to be resulted) exist in User database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find Search bar on the current page.||||||
|2) Type user name|user name "Mary"|A search result screen will pop up under Search bar and Mary Smith will be displayed.||||
|3) Go on typing user name|user name "Mary Anthony"|No names will be visible on search results screen.||||
|4) Click Search button.||A User Page associated with user "Mary Anthony" will be loaded.||||

**TEST CASE ID:** 15

**Title:** Searching posts in a topic by location.

**Related Requirements:** 2.7

**Preconditions:**System is up and running. Topic "Eurovision Song Contest" in the topic database, post1 with location "Sweden", post2 with location "Europe", post3 with location "Ericsson Globe,Stockholm" under "Eurovision Song Contest"


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find Search Bar in the topic page.||||||
|2) Type location|location "Europe"|||||
|3) Click Search Button.||||||
|4) View results.||A page which displays a list of posts will be displayed. Post2 will be at the top. Post1 and Post3 will follow it respectively.||||
|5) Return to topic page.||||||
|6) Find Search Bar in the topic page.||||||
|7) Type location|location "Sweden"||||
|8) Click Search button.||||||
|9) View results.||A page which displays a list of posts will be loaded. Post1 will be at the top. Post3 will follow it.||||

**TEST CASE ID:** 16

**Title:** Searching posts in a topic by user.

**Related Requirements:** 2.7

**Preconditions:**System is up and running. Topic "Jennifer Aniston" in the topic database, post1 created by user "Mary Anthony", post2 created by user "Joshua Bowie", post3 created by user "Amy London" under "Jennifer Aniston"


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find Search Bar in the topic page.||||||
|2) Type username|username "Joshua"|A search result screen will pop up under Search bar and post2 with user Joshua Bowie will be displayed.||||
|3) Click Search Button.||||||
|4) View results.||A page which displays a list of posts will be displayed. Post2 will be at the top.||||


**TEST CASE ID:** 17

**Title:** Searching posts in a topic by tag.

**Related Requirements:** 2.7

**Preconditions:** Topic "Jennifer Aniston" in the topic database, post1 tagged "//friends, //rachelgreene", post2 tagged "//bruce//almighty, //friends", post3 tagged "//beauty,//bradpitt" under "Jennifer Aniston"


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find Search Bar in the topic page.||||||
|2) Type tag|tag "//friends"|A search result screen will pop up under Search bar and post1 and post2 will be displayed.||||
|3) Click Search Button.||||||
|4) View results.||A page which displays a list of posts will be displayed. Post1 and post2 will be in the list.||||

**TEST CASE ID:** 18

**Title:** Home Screen Recommended Topics

**Related Requirements:** 2.12

**Preconditions:** A registered user has opened the homepage, system is up and running.

The system has generated 5 user-related topics according the logs of the user, the visiting frequency of the users that the registered user is following. Names of the topics are "How to clean the world?", "How to start change?", "The beginning of the world" and, "Common Anxiety?"		
		
				

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered User opens the home screen||The recommended topics at the homepage are "How to clean the world?", "How to start change?", "The beginning of the world" and, "Common Anxiety?".||||

**TEST CASE ID:** 19

**Title:** Home Screen Popular Topics

**Related Requirements:** 2.12

**Preconditions:** A registered user has opened the homepage, system is up and running.  			
In that moment the most popular topics in database are "Child Protection" and "Insecure Life".


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered User opens the home screen||The popular topics written in the home page are "Child Protection" and "Insecure Life"||||


**TEST CASE ID:** 20

**Title:** Home Screen Recommended Posts

**Related Requirements:** 2.12

**Preconditions:** A registered user has opened the homepage, system is up and running.  			

The users who are followed by this case's registered user has written some posts under topics named ""What to do after meditation"", ""The most activist hacker groups"" and ""Russia's Ukraine Plan"" where they are ordered in date and the last written one is ""What to do after meditation?""		
			

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered User opens the home screen||The recommended posts are in the main page and the topics are written in order, named  "What to do after meditation", "The most activist hacker groups" and "Russia's Ukraine Plan".||||


**TEST CASE ID:** 21

**Title:** Home Screen Non-registered Popular Topics

**Related Requirements:** 2.12

**Preconditions:** A non-registered user has opened the homepage, system is up and running.  			
In that moment the most popular topics are "Child Protection" and "Insecure Life".			


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User opens the home screen||The popular topics written in the home page are "Child Protection" and "Insecure Life". Also there is no recommended topics and posts to the non registered user.||||


**TEST CASE ID:** 22

**Title:** Recommended Topics when log in

**Related Requirements:** 2.13

**Preconditions:** User opens the homepage, system is up and running.	

There are recommended topics for the user whose names are ""How long should I sleep?"" and ""The Evolution"" , and, the recommended users to follow are ""atillat"" and, ""stephenhawkng"".		


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Users logs in|User Credentials|The user redirected to homepage||||
|2) The homescreen pop up||A list of recommendations pops in the screen and the topic recommendations are "How long should I sleep?" and "The Evolution". Also the list continues by the list of users to follow whose names are "atillat" and "stephenhawking". At the right side of the users, there will be a button to follow the corresponding user. Additionally, the names of the users and topics are links to the corresponding pages.||||


**TEST CASE ID:** 23

**Title:** Recommended Topics when log in changes Time resolution

**Related Requirements:** 2.13

**Preconditions:** User opens the homepage, system is up and running.
There are recommended topics for the user whose names are ""Found Happiness?"" and ""Batman Dark Knight Rises"" , and, the recommended users to follow are ""kamuran"" and, ""korolasica"". The topics ""Batman Dark Knight Rises"" is opened in 2012. 

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Users logs in|User Credentials|The user redirected to homepage||||
|2) The homescreen pop up||A list of recommendations pops in the screen and the topic recommendations are "Found Happiness?" and "Batman Dark Knight Rises". Also the list continues by the list of users to follow whose names are "kammuran" and "korolasica". At the right side of the users, there will be a button to follow the corresponding user. Additionally, the names of the users and topics are links to the corresponding pages. ||||
|3)User clicks to "kammuran".||The user profile "kammuran" is shown.

**TEST CASE ID:** 24

**Title:** A Registered User Posts a 'My Initial post! yay!' to a Topic.

**Related Requirements:** 2.2

**Preconditions:**System is up and running. User is logged in.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds the input area on the topic page.||||||
|2) User enters text and click 'post'.|'My Initial post! yay!' |||||
|3) User clicks 'post'.||The post is added to the current topic and shown in the topic page.||||

**TEST CASE ID:** 25

**Title:** A Registered User posts a Tweet to a Topic.

**Related Requirements:** 2.2

**Precondition 1:** System is up and running. The tweet that will be posted exists.   
**Precondition 2:** User is logged in, and her account is linked with her Twitter.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks to 'Link' on the topic page."||A text area pops up.||
|2) User types the link of the tweet to the area.|link: https://twitter.com/business/status/725055152114245632|||||
|3) User clicks post.||The tweet is posted to the related topic and shown in the topic page as a post.||||


**TEST CASE ID:** 26

**Title:** A Registered User Adds a Tag to a Post 

**Related Requirements:** 2.3

**Precondition 1:** System is up and running. The post 'Idk why I chose this area' exists.   
**Precondition 2:** The post does not have the tag that will be added.   
**Precondition 3:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds the 'Enter Tags' input area.||||||
|2) User types the tag to that area.|keyword: //bloodyengineering|||||
|3) User clicks 'add tag'||The post is associated with the given tag name and shown under the post.||||

**TEST CASE ID:** 27

**Title:** User Grades a Post Affirmatively.

**Related Requirements:** 2.9

**Precondition 1:**System is up and running. The post 'I love McDonalds' exists.
**Precondition 2:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds Accuracy on the current page, under the 'I love Mcdonalds' post.||||||
|2) User clicks 'up' button.|'up' grade|Green arrow is appeared under the post.|||

**TEST CASE ID:** 28

**Title:** User Undoes the 'up' Grade on a Post.

**Related Requirements:** 2.9

**Precondition 1:** System is up and running. The post 'OMG' exists.   
**Precondition 2:** The post was grades affirmatively from the user.
**Precondition 3:** User logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds Accuracy on the current page under the post 'OMG'.||||||
|2) User clicks 'up' button.|'up' grade|The grade is removed from the post, green arrow under the post turns grey.|||

**TEST CASE ID:** 29

**Title:** User Adds an 'angry' reaction to a post.

**Related Requirements:** 2.10

**Precondition 1:** System is up and running. The post 'RTE is my love' exists.
**Precondition 2:** The user is logged in.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds 'Reactions' under the post 'RTE is my love'.||||||
|2) User clicks 'angry' reaction button.|'angry' reaction face|The angry face is added under post and the count of the angry reaction that is shown on the post is incremented.||||

**TEST CASE ID:** 30

**Title:** User Undoes an 'angry' Reaction in a post.

**Related Requirements:** 2.10

**Precondition 1:** System is up and running. The post 'artık ödev yapmak istemiyorum' exists.   
**Precondition 1:** The 'angry' emotion was added by the user.   
**Precondition 1:** User logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds 'Reactions'under the post.||||||
|2) User clicks 'angry' reaction button.|'angry' reaction face|The angry face is removed from the post and the count of the angry reaction that is shown on the post is decremented||||

**TEST CASE ID:** 31

**Title:** A Registered User Deletes his/her post.

**Related Requirements:** 2.15

**Precondition 1:** System is up and running. The post 'What a nice day!'exists.
**Precondition 2:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered user finds the post in the related topic page 'today' or the her own user profile page by clicking profile button.||||||
|2) Registered user clicks 'more' under the post 'What a nice day!'.|more option|Options of the post are listed.||||
|3) Registered user chooses 'delete' from the option list.|delete action|The post is removed from the related topic page and the user profile page.||||

**TEST CASE ID:** 32

**Title:** A Registered User Reports an Entry

**Related Requirements:** 2.19

**Precondition 1:** System is up and running. The post 'fu nigga i hate you!'exists.
**Precondition 2:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks 'report' under the post 'fu nigga i hate you!'||A pop-up window appears with the list of options: Inappropriate content, Spam, Strong Language, Racism||||
|2)User clicks Racism.||'This post is reported, thank you.' text appears.||||

**TEST CASE ID:** 33

**Title:** Creation of Profile

**Related Requirements:** 2.14

**Preconditions:** System is up and running. A user registers with the name Tester and logs in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks to 'Profile' at the bottom left of the homepage.||A profile template is open with username:Tester||||
|2) User clicks to profil picture area.||A list is appeared with the options 1-See 2-Change||||
|3) User clicks to Change.||A window pops up with the upload button.||||
|4) User enters the link.|link: https://www.google.com.tr/isch&imgil=MRkhaaXe7sJabM%253A%|A cat picture is appeared as profile picture.||
|5) User clicks to 'Info' under the profile picture and writes, and clicks 'OK.'|'Animals and kids<3, I love pink.'|Under the profile picture, the area 'Info' is appeared with the given data 'Animals and kids<3,I love pink'.||   


**TEST CASE ID:** 34

**Title:** Deleting the account

**Related Requirements:** 2.18

**Preconditions:** System is up and running. The user is registered and logged in. 


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks to 'Settings' at the bottom left of the homepage.||Settings list is appeared with the options: Delete my account, Change the language||||
|2) User chooses Delete my account||A pop-up window appears with the text "Do you approve permanently deleting your account?" and the options Yes and No||||
|3) User clicks to Yes||User is redirected the guest user homepage, Sign up and Log in buttons can be seen at the top right.||||
|4) User clicks Log in|user credentials|A pop-up window appears with the text "Error, please sign up first."||||

**TEST CASE ID:** 35

**Title:** Canceling the action related to deleting the account

**Related Requirements:** 2.18

**Preconditions:** System is up and running. The user is registered and logged in. 


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks to 'Settings' at the bottom left of the homepage.||Settings list is appeared with the options: Delete my account, Change the language||||
|2) User chooses Delete my account||A pop-up window appears with the text "Do you approve permanently deleting your account?" and the options Yes and No||||
|3) User clicks to No.||User is redirected to her profile.||||



