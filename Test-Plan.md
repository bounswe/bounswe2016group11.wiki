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


[Test Cases for Posts](https://github.com/bounswe/bounswe2016group11/wiki/Test-Cases-for-Posts)

[Test Cases for User Profiles](https://github.com/bounswe/bounswe2016group11/wiki/Test-Cases-for-User-Profiles)

