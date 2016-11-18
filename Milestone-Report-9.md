###Milestone Report  9: 
Deployment of the Web Site to Remote Server and Implementation of Topic, Post, Relationship Functionalities 

###Due Date:
17.11.2016

###Present Members of The Milestone:###

 * Büşra Öziş
 * Mehmet Özdemir
 * Mustafa Doğukan Ocak
 * Mustafa Erdoğan
 * Özgür Akyazı
 * Sinan Harputluoğlu
 * Emrah Küçük
 * Kaan Bulut Tekelioğlu

###Objectives of this milestone:###

 * To revise the project plan to be more instructive and illuminating for a better improvement.
 * To provide UI and database connection for functionalities such as topic adding, post adding, topic viewing, global page.
 * To implement Login/SignUp functionalities.
 * To implement Create Topic and Topic view page UIs for Android.
 * To implement Search Results page.
 * To decide on the appropriate remote server for the web site to be deployed.
 * To deploy the current web site to a remote server.
 * To present the customers what has been achieved so far.


###Major Work###

 * Front-end and Back-end integration was majorly provided for topic adding, post adding, global page data rendering, topic view page data rendering.
 * A discussion had been made for choosing appropriate remote server for project deployment. Heroku platform was thought first but because its automatic handling mechanism made it difficult to be controllable, we moved to the second option: Amazon server.
 * Login/SignUp pages were implemented. Login validation was provided. 
 * Graphical representation of topics in the global page was implemented using a special visualization JavaScript library.
 * Android UX implementation has started.
 * Deployment to the Amazon server was achieved.
 

###Description of Deliverables###

 * [Deployed Cocomap Web Site](http://ec2-54-186-167-76.us-west-2.compute.amazonaws.com:8000/cocomapapp/) : The improvements that are described in the Major Work section above can be seen here.
   * [Create Topic](http://ec2-54-186-167-76.us-west-2.compute.amazonaws.com:8000/cocomapapp/topics/add)
   * [Login-SignUp](http://ec2-54-186-167-76.us-west-2.compute.amazonaws.com:8000/cocomapapp/login) : Please click on Login icon in the navigation bar.
 * [Project Plan]()
   * [Page 1](https://github.com/bounswe/bounswe2016group11/blob/master/from352/gantt/1.png)
   * [Page 2](https://github.com/bounswe/bounswe2016group11/blob/master/from352/gantt/2.png)
   * [Page 3](https://github.com/bounswe/bounswe2016group11/blob/master/from352/gantt/3.png)
   * [Page 4](https://github.com/bounswe/bounswe2016group11/blob/master/from352/gantt/4.png)
 * Milestone Presentation: Current improvements were described to customers in November 17, 2016.

###Assessment###

**How well the objectives were met**

Objectives were met in a substantial amount. Major works mostly covered the objectives. Some minor issues were not covered, though. For example, login-signup pages are not integrated although login can be validated. Adding tags to posts are not provided yet, either. And also, according to our plan, we were supposed to provide some search results but that is not achieved yet.

**Tools and Technologies**

We used an Amazon server to deploy our project. We first thought of using Heroku for this purpose but due to a problem in static files and not being manageable manually, we preferred to switch our choice to Amazon which is more controllable. And also, a JavaScript visualization library "vis.js" was used fro the graphical representation of topics in the global page. For tag recommendation, a JavaScript library "bootstrap-tagsinput.js" was used also.
 
###Execution of plan###

Our improvements were made according to plan. We mostly covered the processes that our plan suggested. According to our plan, we were supposed to implement Search results page, but this could not be finished.


###Alignments with customer###

We feel that customers are satisfied with our improvement in a general way. During presentation, they gave us some feedbacks according to our plan progress column. And also, we had some feedbacks regarding to our presentation. We sholud not provide non-functional details in an eye-catching way. This could distract the audience. We should show the audience what to pay attention. Our customers showed a reaction to our global page before and after login. We will take it into account.

###Actions planned based on assessment###

We will take the reactions of our customers into consideration and continue to follow up our project plan for further improvement.

###Next Milestone###

Our next milestone is by the 13th of December,2016. It will be for reviewing the implementation made until that date. Hopefully the functionalities such as semantic tagging, searching, recommendation and relationship viewing will be covered by that time.