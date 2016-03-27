### Sequence Diagram 1

**Actor:**  Guest or Registered User

**Goal:**  Searching for keywords and Getting the related results

**Preconditions:** 
* User enters at least one keyword

**Steps**
* User opens the GUI of the application.
* User enters a keyword to the search bar.
* System searches the keyword in posts, titles, or users.
* System returns the result to the user and shows the result.
 
### Sequence Diagram 2

**Actor:**  Registered User

**Goal:**  Getting recommendations from the system when writing a tag to a topic or a post.

**Preconditions:** 
* User is creating a post or a topic
* Registered user enters a tag to the topic.
* If it is a tag the tag is not obligatory, because it is related to a topic, which has tags, already.

**Steps**
* User opens the GUI of the application.
* User creates a topic or a post.
* If it is a topic, user enters a tag .
* System pops up recommended tags for the post or the topic.

### Sequence Diagram 3

**Actor:**  Registered User

**Goal:**  Adding a tag to a post or a topic

**Preconditions:** 
* User is creating a post or a topic
* Registered user enters a tag to the topic.
* If it is a tag the tag is not obligatory, because it is related to a topic, which has tags, already.

**Steps**
* User opens the GUI of the application.
* User creates a topic or a post.
* If it is a topic, user enters a tag .
* System pops up recommended tags for the post or the topic.