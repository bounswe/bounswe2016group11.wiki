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

**Title:** A Registered User Adds 'bloody engineering' Tag to a Post 

**Related Requirements:** 2.3

**Precondition 1:** The post exists.   
**Precondition 2:** The post does not have the tag that will be added.   
**Precondition 3:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds the 'Enter Tags' input area.||||||
|2) User types ''bloody engineering' to that area.|keyword: tag name|||||
|3) User clicks 'add tag'|tag name|The post is associated with the given tag name and shown on the post||||

**TEST CASE ID:** 4

**Title:** User Grades a Post Affirmatively.

**Related Requirements:** 2.9

**Precondition 1:** The post exists.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds Accuracy on the current page.||||||
|2) User clicks 'up' button.|'up' grade|The post will be graded affirmatively.|||

**TEST CASE ID:** 5

**Title:** User Undoes the 'up' Grade on a Post.

**Related Requirements:** 2.9

**Precondition 1:** The post exists.   
**Precondition 2:** The post was grades affirmatively from the user.
**Precondition 2:** User logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds Accuracy on the current page.||||||
|2) User clicks 'up' button.|'up' grade|The grade is removed from the post.|||

**TEST CASE ID:** 6

**Title:** User Adds an 'angry' reaction to a post.

**Related Requirements:** 2.10

**Precondition 1:** The post exists.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds 'Reactions'.||||||
|2) User clicks 'angry' reaction button.|'angry' reaction|The angry reaction is added to the post and the count of the angry reaction that is shown on the post is incremented||||

**TEST CASE ID:** 7

**Title:** User Undoes an 'angry' Reaction in a post.

**Related Requirements:** 2.10

**Precondition 1:** The post exists.   
**Precondition 1:** The 'angry' emotion was added by the user.   
**Precondition 1:** User logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User finds 'Reactions'.||||||
|2) User clicks 'angry' reaction button.|'angry' reaction|The angry reaction is removed from the post and the count of the angry reaction that is shown on the post is decremented||||

**TEST CASE ID:** 8

**Title:** A Registered User Deletes his/her "What a nice day!" post.

**Related Requirements:** 2.15

**Precondition 1:** The post exists.
**Precondition 2:** User is logged in.


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered user finds the post in the related topic page or the user profile page.||||||
|2) Registered user clicks more.|more option|Options of the post are listed.||||
|3) Registered user chooses 'delete' from the option list.|delete action|The post is removed from the related topic page and the user profile page.||||