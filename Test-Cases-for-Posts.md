**TEST CASE ID:** 1

**Title:** A Registered User Posts a 'My Initial post! yay!' to a Topic.

**Related Requirements:** 2.2

**Preconditions:**System is up and running. User is logged in.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds the input area on the topic page.||||||
|2) User enters text and click 'post'.|'My Initial post! yay!' |||||
|3) User clicks 'post'.||The post is added to the current topic and shown in the topic page.||||

**TEST CASE ID:** 2

**Title:** A Registered User posts a Tweet to a Topic.

**Related Requirements:** 2.2

**Precondition 1:** System is up and running. The tweet that will be posted exists.   
**Precondition 2:** User is logged in, and her account is linked with her Twitter.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks to 'Link' on the topic page."||A text area pops up.||
|2) User types the link of the tweet to the area.|link: https://twitter.com/business/status/725055152114245632|||||
|3) User clicks post.||The tweet is posted to the related topic and shown in the topic page as a post.||||


**TEST CASE ID:** 3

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

**TEST CASE ID:** 4

**Title:** User Grades a Post Affirmatively.

**Related Requirements:** 2.9

**Precondition 1:**System is up and running. The post 'I love McDonalds' exists.
**Precondition 2:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds Accuracy on the current page, under the 'I love Mcdonalds' post.||||||
|2) User clicks 'up' button.|'up' grade|Green arrow is appeared under the post.|||

**TEST CASE ID:** 5

**Title:** User Undoes the 'up' Grade on a Post.

**Related Requirements:** 2.9

**Precondition 1:** System is up and running. The post 'OMG' exists.   
**Precondition 2:** The post was grades affirmatively from the user.
**Precondition 3:** User logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds Accuracy on the current page under the post 'OMG'.||||||
|2) User clicks 'up' button.|'up' grade|The grade is removed from the post, green arrow under the post turns grey.|||

**TEST CASE ID:** 6

**Title:** User Adds an 'angry' reaction to a post.

**Related Requirements:** 2.10

**Precondition 1:** System is up and running. The post 'RTE is my love' exists.
**Precondition 2:** The user is logged in.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds 'Reactions' under the post 'RTE is my love'.||||||
|2) User clicks 'angry' reaction button.|'angry' reaction face|The angry face is added under post and the count of the angry reaction that is shown on the post is incremented.||||

**TEST CASE ID:** 7

**Title:** User Undoes an 'angry' Reaction in a post.

**Related Requirements:** 2.10

**Precondition 1:** System is up and running. The post 'artık ödev yapmak istemiyorum' exists.   
**Precondition 1:** The 'angry' emotion was added by the user.   
**Precondition 1:** User logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds 'Reactions'under the post.||||||
|2) User clicks 'angry' reaction button.|'angry' reaction face|The angry face is removed from the post and the count of the angry reaction that is shown on the post is decremented||||

**TEST CASE ID:** 8

**Title:** A Registered User Deletes his/her post.

**Related Requirements:** 2.15

**Precondition 1:** System is up and running. The post 'What a nice day!'exists.
**Precondition 2:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered user finds the post in the related topic page 'today' or the her own user profile page by clicking profile button.||||||
|2) Registered user clicks 'more' under the post 'What a nice day!'.|more option|Options of the post are listed.||||
|3) Registered user chooses 'delete' from the option list.|delete action|The post is removed from the related topic page and the user profile page.||||

**TEST CASE ID:** 9

**Title:** A Registered User Reports an Entry

**Related Requirements:** 2.19

**Precondition 1:** System is up and running. The post 'fu nigga i hate you!'exists.
**Precondition 2:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks 'report' under the post 'fu nigga i hate you!'||A pop-up window appears with the list of options: Inappropriate content, Spam, Strong Language, Racism||||
|2)User clicks Racism.||'This post is reported, thank you.' text appears.||||
