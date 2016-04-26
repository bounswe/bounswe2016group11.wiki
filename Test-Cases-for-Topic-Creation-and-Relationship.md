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
