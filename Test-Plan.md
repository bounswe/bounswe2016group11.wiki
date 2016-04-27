**TEST CASE ID:** 1

**Title:** A Guest User Searches for a Topic and Finds it.

**Related Requirements:** 2.7

**Preconditions:** System is up and running. Topic with name "Jennifer Lopez" which has been searched 10 times before by any user, topic with name "Jennifer Lawrence" searched 15 times before by any user, topic with name "Jennifer Aniston" searched 14 times before by any user exist in topic database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Guest user finds Search Bar on the current page.||||||
|2) Guest user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Lawrence". Below the Search Bar, a search results screen pops up. "Jennifer Lawrence", "Jennifer Aniston" and "Jennifer Lopez are listed respectively on search results screen."||||
|3) Guest user chooses "Jennifer Lopez" from the search results screen.||In the search bar, "Jennifer Lopez" appears.||||
|4) Guest user clicks Search button.||A topic page associated with "Jennifer Lopez" will be loaded.||||


**TEST CASE ID:** 2

**Title:** A Guest User Searches for a Topic and Fails to Find it.

**Related Requirements:** 2.7

**Preconditions:** System is up and running. Topic with name "Jennifer Lopez" which has been searched 10 times before by any user, topic with name "Jennifer Lawrence" searched 15 times before by any user, topic with name "Jennifer Aniston" searched 14 times before by any user exist in topic database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Guest user finds Search Bar on the current page.||||||
|2) Guest user types keyword.|keyword "Jennifer"|Autocomplete offers "Jennifer Lawrence". Below the Search Bar, a search results screen pops up. "Jennifer Lawrence", "Jennifer Aniston" and "Jennifer Lopez are listed respectively on search results screen."||||
|3) Guest user goes on typing keyword.|keyword "Jennifer Lee"|Autocomplete does not offer anything. Search results screen is empty. In the search bar, "Jennifer Lee" appears.||||
|4) Guest user clicks Search button.||A page that contains a text "no such a result" will be loaded. This page will contain a HomePage button.||||


**TEST CASE ID:** 3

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

**TEST CASE ID:** 4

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

**TEST CASE ID:** 5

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

**TEST CASE ID:** 6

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

**TEST CASE ID:** 7

**Title:** Any User Searches for a Registered User.

**Related Requirements:** 2.8

**Preconditions:** Mary Smith and Mary Anthony(with preference not to be resulted) exist in User database.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find Search bar on the current page.||||||
|2) Type user name|user name "Mary"|A search result screen will pop up under Search bar and Mary Smith will be displayed.||||
|3) Go on typing user name|user name "Mary Anthony"|No names will be visible on search results screen.||||
|4) Click Search button.||A User Page associated with user "Mary Anthony" will be loaded.||||

**TEST CASE ID:** 8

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

**TEST CASE ID:** 9

**Title:** Searching posts in a topic by user.

**Related Requirements:** 2.7

**Preconditions:**System is up and running. Topic "Jennifer Aniston" in the topic database, post1 created by user "Mary Anthony", post2 created by user "Joshua Bowie", post3 created by user "Amy London" under "Jennifer Aniston"


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find Search Bar in the topic page.||||||
|2) Type username|username "Joshua"|A search result screen will pop up under Search bar and post2 with user Joshua Bowie will be displayed.||||
|3) Click Search Button.||||||
|4) View results.||A page which displays a list of posts will be displayed. Post2 will be at the top.||||


**TEST CASE ID:** 10

**Title:** Searching posts in a topic by tag.

**Related Requirements:** 2.7

**Preconditions:** Topic "Jennifer Aniston" in the topic database, post1 tagged "//friends, //rachelgreene", post2 tagged "//bruce//almighty, //friends", post3 tagged "//beauty,//bradpitt" under "Jennifer Aniston"


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Find Search Bar in the topic page.||||||
|2) Type tag|tag "//friends"|A search result screen will pop up under Search bar and post1 and post2 will be displayed.||||
|3) Click Search Button.||||||
|4) View results.||A page which displays a list of posts will be displayed. Post1 and post2 will be in the list.||||




[Test Cases for Posts](https://github.com/bounswe/bounswe2016group11/wiki/Test-Cases-for-Posts)

[Test Cases for Recommendation](https://github.com/bounswe/bounswe2016group11/wiki/Test-Cases-for-Recommendation)

[Test Cases for User Profiles](https://github.com/bounswe/bounswe2016group11/wiki/Test-Cases-for-User-Profiles)

