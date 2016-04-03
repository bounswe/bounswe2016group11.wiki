# **Use Case Diagram**

Use Case Diagram of our project is designed in a way that there are three possible actors who can perform several use cases which can be seen in detail from the diagram.

### Actors

* Registered and logged in user
* Owner of a particular post which inherits from first actor.
* Guest user

### Some Use Cases

These are some use case examples from our project. For further information and full set of use cases, please see our Use Case diagram. 

* Post New Content

_Extensions_: Upload video/image, Write a text, Tag(Relate), Delete content, Mark as question/summary/answer, Mention a user

* Share Content

_Extensions_: Share via e-mail, Share via social media

* Report Content/User

_Prerequirement(includes)_: Enter reason


**Please visit the link below to check our Use Case Diagram. Feel free to make some comments via LucidChart!**

[LucidChart - Group 11 Use Case Diagram](https://www.lucidchart.com/invitations/accept/da2049ed-475d-4349-a13e-062c57fcfc26)

**Alternatively, you can take a look at our diagram here:**

![Use Case Diagram](https://github.com/bounswe/bounswe2016group11/blob/master/photos/UseCaseDiagram.jpeg)

#**Use Case Scenarios**

For our use case scenarios, an emphasis was placed on the most crucial use cases: Recommendation, Search and Tagging of Related Topics. Before the scenarios, one may also find the corresponding Use Case Descriptions below.

###Use Case Description: Recommendation

Use Case Name: | Recommendation |
--- | --- 
Actors (Primary and Supporting) | Guest or Registered and Logged in User, Project Website and Mobile Application
Description | A logged in user may want to see similar recommended topics to the ones he has viewed and posted recently as well as currently popular topics. The information transmitted shall be a number of topics presented visually as a map in the home screen.
Data | A group of recommended topics
Stimulus | Recommendations are turned on in user settings and the user can see them in the home page.
Response | User is directed to the topic page selected from the list.
Comments | The logged in user shall have personalized recommendations, whereas a guest user shall not. A user must be able to turn this function on or off. If the user turns recommendation feature off, he/she shall be presented only with popular topics, in an unpersonalized fashion.

###Use Case Scenario: Recommendation

Use Case Name: | Recommendation|
--- | --- 
Actors (Primary and Supporting) | Guest or Registered and Logged in User, Project Website and Mobile Application
Pre-conditions | 
Normal Flow of Events | 
Extensions | 
Post-Conditions| 

###Use Case Description: Search

Use Case Name: | Search |
--- | --- 
Actors (Primary and Supporting) | Guest or Registered and Logged in User, Project Website and Mobile Application
Description | A guest user may want to search the website in order to see topics that he finds interesting. The returned information can be sorted by multiple factors, including location, accuracy and views.
Data | Topics that relate to the inputted search term(s).
Stimulus | Guest user enters the term(s) they would like to use to find topics in a search bar, along with a drop-down menu for sorting preference.
Response | User is directed to a search page containing a list of topics that were found to be relevant to the provided terms.
Comments | The drop-down menu of sorting preferences will contain user specific options(my location, my posts, etc.) for registered and logged in users but not for guest users.

###Use Case Scenario: Search

Use Case Name: | Search |
--- | --- 
Actors (Primary and Supporting) | Guest or Registered and Logged in User, Project Website and Mobile Application
Pre-conditions | 
Normal Flow of Events | 
Extensions | 
Post-Conditions| 

###Use Case Description: Tagging

Use Case Name: | Tagging |
--- | --- 
Actors (Primary and Supporting) | Guest or Registered and Logged in User, Project Website and Mobile Application
Description | A logged in user who has recently posted a topic, may want to add a tag that he has just though of to his original post. The information added my be a tag that clarifies a part of the topic or a tag that adds relates the topic to a new a subject more rich with new information.
Data | A tag determined by the poster
Stimulus | User command issued by the original poster on the original post.
Response | Confirmation that the tag has been added to the post.
Comments | Anybody can add tags to a post; in this case the focus is placed on the owner of the post rather than a user who has read the post. 

###Use Case Scenario: Tagging

Use Case Name: | Tagging |
--- | --- 
Actors (Primary and Supporting) | Guest or Registered and Logged in User, Project Website and Mobile Application
Pre-conditions | 
Normal Flow of Events | 
Extensions | 
Post-Conditions| 