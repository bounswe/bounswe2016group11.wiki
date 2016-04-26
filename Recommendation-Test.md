**TEST CASE ID:** 1

**Title:** Home Screen Recommended Topics

**Related Requirements:** 2.12

**Preconditions:** A registered user has opened the homepage, system is up and running.

The system has generated 5 user-related topics according the logs of the user, the visiting frequency of the users that the registered user is following. Names of the topics are "How to clean the world?", "How to start change?", "The beginning of the world" and, "Common Anxiety?"		
		
				

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered User opens the home screen||The recommended topics at the homepage are "How to clean the world?", "How to start change?", "The beginning of the world" and, "Common Anxiety?".||||

**TEST CASE ID:** 2

**Title:** Home Screen Popular Topics

**Related Requirements:** 2.12

**Preconditions:** A registered user has opened the homepage, system is up and running.  			
In that moment the most popular topics in database are "Child Protection" and "Insecure Life".


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered User opens the home screen||The popular topics written in the home page are "Child Protection" and "Insecure Life"||||


**TEST CASE ID:** 3

**Title:** Home Screen Recommended Posts

**Related Requirements:** 2.12

**Preconditions:** A registered user has opened the homepage, system is up and running.  			

The users who are followed by this case's registered user has written some posts under topics named ""What to do after meditation"", ""The most activist hacker groups"" and ""Russia's Ukraine Plan"" where they are ordered in date and the last written one is ""What to do after meditation?""		
			

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Registered User opens the home screen||The recommended posts are in the main page and the topics are written in order, named  "What to do after meditation", "The most activist hacker groups" and "Russia's Ukraine Plan".||||


**TEST CASE ID:** 4

**Title:** Home Screen Non-registered Popular Topics

**Related Requirements:** 2.12

**Preconditions:** A non-registered user has opened the homepage, system is up and running.  			
In that moment the most popular topics are "Child Protection" and "Insecure Life".			


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User opens the home screen||The popular topics written in the home page are "Child Protection" and "Insecure Life". Also there is no recommended topics and posts to the non registered user.||||


**TEST CASE ID:** 5

**Title:** Recommended Topics when log in

**Related Requirements:** 2.13

**Preconditions:** User opens the homepage, system is up and running.	

There are recommended topics for the user whose names are ""How long should I sleep?"" and ""The Evolution"" , and, the recommended users to follow are ""atillat"" and, ""stephenhawkng"".		


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Users logs in|User Credentials|The user redirected to homepage||||
|2) The homescreen pop up||A list of recommendations pops in the screen and the topic recommendations are "How long should I sleep?" and "The Evolution". Also the list continues by the list of users to follow whose names are "atillat" and "stephenhawking". At the right side of the users, there will be a button to follow the corresponding user. Additionally, the names of the users and topics are links to the corresponding pages.||||


**TEST CASE ID:** 6

**Title:** Recommended Topics when log in changes Time resolution

**Related Requirements:** 2.13

**Preconditions:** User opens the homepage, system is up and running.
There are recommended topics for the user whose names are ""Found Happiness?"" and ""Batman Dark Knight Rises"" , and, the recommended users to follow are ""kamuran"" and, ""korolasica"". The topics ""Batman Dark Knight Rises"" is opened in 2012. 

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) Users logs in|User Credentials|The user redirected to homepage||||
|2) The homescreen pop up||A list of recommendations pops in the screen and the topic recommendations are "Found Happiness?" and "Batman Dark Knight Rises". Also the list continues by the list of users to follow whose names are "kammuran" and "korolasica". At the right side of the users, there will be a button to follow the corresponding user. Additionally, the names of the users and topics are links to the corresponding pages. ||||
|3)User clicks to "kammuran".||The user profile "kammuran" is shown.