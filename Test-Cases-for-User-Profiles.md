**TEST CASE ID:** 1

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


**TEST CASE ID:** 2

**Title:** Deleting the account

**Related Requirements:** 2.18

**Preconditions:** System is up and running. The user is registered and logged in. 


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks to 'Settings' at the bottom left of the homepage.||Settings list is appeared with the options: Delete my account, Change the language||||
|2) User chooses Delete my account||A pop-up window appears with the text "Do you approve permanently deleting your account?" and the options Yes and No||||
|3) User clicks to Yes||User is redirected the guest user homepage, Sign up and Log in buttons can be seen at the top right.||||
|4) User clicks Log in|user credentials|A pop-up window appears with the text "Error, please sign up first."||||

**TEST CASE ID:** 3

**Title:** Canceling the action related to deleting the account

**Related Requirements:** 2.18

**Preconditions:** System is up and running. The user is registered and logged in. 


| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) User clicks to 'Settings' at the bottom left of the homepage.||Settings list is appeared with the options: Delete my account, Change the language||||
|2) User chooses Delete my account||A pop-up window appears with the text "Do you approve permanently deleting your account?" and the options Yes and No||||
|3) User clicks to No.||User is redirected to her profile.||||


