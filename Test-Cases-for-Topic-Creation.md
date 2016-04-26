**TEST CASE ID:** 1

**Title:** A Registered User Creates A New, Previously Non-existent Topic

**Related Requirements:** 2.1, 2.2

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** No topics and no relationships currently exist in the system.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks the related link to create a new topic.||Registered user is presented with the topic creation screen.||||
|2) Registered user enters the topic name she desires. | Topic name is "Hillary Clinton" |||||||
|3) Registered user clicks on tags segment to provide tags for the topic.||Three semantically related tags are suggested, depending on the situation of the remote database at the moment e.g. //DonaldTrump //BernieSanders //2016Elections ||||
|4) Registered user clicks on one of the tags (e.g. //2016Elections) to add the tag.||The tag is added.||||
|5) The user adds one more tag by typing. | Enters "//Democracy". |The tag //Democracy is added.||||
|6) The user leaves the check box for "Add Post" empty and clicks "OK" to finalize topic creation ||The user is directed to the global view with the topic Hillary Clinton in focus (to see what "in focus" means, see the 1.4 Dictionary in the [Software Requirements Specification Document](https://github.com/bounswe/bounswe2016group11/wiki/Software-Requirements-Specification-Document)||||

**TEST CASE ID:** 2

**Title:** A Registered User Creates A New, Previously Non-existent Topic by introducing a relationship

**Related Requirements:** 2.1, 2.2, 2.3, 2.4

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** A topic (Hillary Clinton) exists in the system with no posts, and two tags.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks the related link to create a new topic.||Registered user is presented with the topic creation screen.||||
|2) Registered user enters the topic name she desires. | Topic name is "Donald Trump" |||||||
|3) Registered user clicks on tags segment to provide tags for the topic.||Three semantically related tags are suggested, depending on the situation of the remote database at the moment e.g. //2016Elections //RepublicanParty //Primaries ||||
|4) Registered user clicks on one of the tags (e.g. //2016Elections) to add the tag.||The tag is added.||||
|5) The user clicks on the relevant part to add a relationship ||A mini pop up screen for adding relationship is opened, where the participant is asked for the type, direction, and the second referent of this relationship. Hillary Clinton is suggested as a potential second referent||||
|6) The user accepts the Hillary Clinton suggestion and enters a relationship, and closes the add relationship window affirmatively | The relationship is <Donald Trump> <will compete with> <Hillary Clinton> | The user is directed back to the topic creation screen. The newly added relationship is visible on the screen.||||
|7) The user accepts the Hillary Clinton suggestion and enters a relationship, and closes the add relationship window affirmatively | The relationship is <Donald Trump> <will compete with> <Hillary Clinton> | The user is directed back to the topic creation screen. The newly added relationship is visible on the topic creation screen.||||
|6) The user leaves the check box for "Add Post" empty and clicks "OK" to finalize topic creation. ||The user is directed to the global view with the topic Donald Trump in focus. Close by, the topic Hillary Clinton is seen, with an arrow extending from Donald Trump to Hillary Clinton, on which it writes "will compete with".||||

**TEST CASE ID:** 3

**Title:** A Registered User Attempts to Recreate an Already Existing Topic

**Related Requirements:** 2.1, 2.2, 2.3, 2.4

**Preconditions:**  
**1)** The user is registered and logged in.  
**2)** Two topics (Hillary Clinton, Donald Trump) exists in the system with no posts, and two tags.

| Steps | Data | Expected Result | Actual Result | P/F | Comments |
| --- | --- | --- | --- | --- | --- |
|1) The user clicks the related link to create a new topic.||Registered user is presented with the topic creation screen.||||
|2) Registered user enters the topic name she desires. | Topic name is "Donald Trump" |||||||
|3) Registered user clicks on tags segment to provide tags for the topic.||Three semantically related tags are suggested, depending on the situation of the remote database at the moment e.g. //2016Elections //RepublicanParty //Primaries ||||
|4) Registered user clicks on one of the tags (e.g. //2016Elections) to add the tag.||The tag is added.||||
|5) The user clicks on the relevant part to add a relationship ||A mini pop up screen for adding relationship is opened, where the participant is asked for the type, direction, and the second referent of this relationship. Hillary Clinton is suggested as a potential second referent||||
|6) The user accepts the Hillary Clinton suggestion and enters a relationship, and closes the add relationship window affirmatively | The relationship is <Donald Trump> <will compete with> <Hillary Clinton> | The user is directed back to the topic creation screen. The newly added relationship is visible on the screen.||||
|7) The user accepts the Hillary Clinton suggestion and enters a relationship, and closes the add relationship window affirmatively | The relationship is <Donald Trump> <will compete with> <Hillary Clinton> | The user is directed back to the topic creation screen. The newly added relationship is visible on the topic creation screen.||||
|6) The user leaves the check box for "Add Post" empty and clicks "OK" to finalize topic creation. ||The user is directed to the global view with the topic Donald Trump in focus. Close by, the topic Hillary Clinton is seen, with an arrow extending from Donald Trump to Hillary Clinton, on which it writes "will compete with".||||