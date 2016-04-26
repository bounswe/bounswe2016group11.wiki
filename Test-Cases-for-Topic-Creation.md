**TEST CASE ID:** 1

**Title:** A Registered User Creates A New, Previously Non-existent Topic without Introducing a Relationship and without Adding a Post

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
|6) The user leaves the parts "Add Relationships" and "Add Post" empty and clicks "OK" to finalize topic creation ||The user is directed to the global view with the topic Hillary Clinton in focus (that is the user shall see a circle with the name Hillary Clinton written inside, and tags //2016 Elections and //Democracy presented, and with No. of posts: 0, and No. of posters: 0.||||

**TEST CASE ID:** 2

**Title:** A Registered User Creates A New, Previously Non-existent Topic by Introducing a Relationship and with Adding a Post

**Related Requirements:** 2.1, 2.2, 2.3, 2.4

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
|6) The user leaves the parts "Add Relationships" and "Add Post" empty and clicks "OK" to finalize topic creation ||The user is directed to the global view with the topic Hillary Clinton in focus (that is the user shall see a circle with the name Hillary Clinton written inside, and tags //2016 Elections and //Democracy presented, and with No. of posts: 0, and No. of posters: 0.||||