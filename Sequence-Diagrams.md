### Search Sequence Diagram 

**Actor:**  Guest or Registered User

**Goal:**  Searching for keywords and Getting the related results

**Preconditions:** 
* User enters at least one keyword

**Steps**
* User opens the GUI of the application.
* User enters a keyword to the search bar.
* System searches the keyword in posts, titles, or users.
* System returns the result to the user and shows the result.


<img src="https://github.com/bounswe/bounswe2016group11/blob/master/from352/photos/Search%20Diagram%20-%20New%20Page.png" height=250 />

### Tagging Sequence Diagram 

**Actor:**  Registered User

**Goal:**  Adding a tag to a post or a topic

**Preconditions:** 
* User is creating a post or a topic
* User has entered at least one tag

**Steps**
* User opens the GUI of the application.
* User creates a topic or a post.
* User enters related tag or tags to the content.
* User shares the post or topic.


<img src="https://github.com/bounswe/bounswe2016group11/blob/master/from352/photos/tagging%20sequence%20diagram.jpeg" height=250 />
### Recommendation Sequence Diagram 

**Actor:**  Registered User

**Goal:**  Getting recommendations from the system when writing a tag to a topic or a post.

**Preconditions:** 
* User is creating a post or a topic
* Registered user enters a tag to the topic.
* If it is a post, the tag is not obligatory because it is related to a topic so the post inherits the tags of its superiors.

**Steps**
* User opens the GUI of the application.
* User creates a topic or a post.
* If it is a topic, user enters a tag .
* System pops up recommended tags for the post or the topic.


<img src="https://github.com/bounswe/bounswe2016group11/blob/master/from352/photos/Recommendation%20Diagram%20-%20New%20Page.png" height=250 />