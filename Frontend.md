## Frontend features

The GatorExchange Frontend provides the following features to the users:
* User account creation - login, logout
* View list of all questions asked 
* Search from the list of questions
* Ask/Post a question to the GatorExchange community 
* View a particular question and its answers/comment from list page
* Navigate between questions, home and other pages using the sidebar and appbar
* Upvote and downvote any question(s) and any answer(s)
* Filter, sort questions and view tagged questions
* View list of tags used in questions
* Edit and delete the questions which they posted
* Edit and delete the answers which they posted
* View the user profile page

## Feature Description

### User account creation - Login/Logout
Users can create an account in the application by clicking the Log In option in the right top corner and navigating to the register page. Details like First name, Last name, user email, user password and user name will have to be given to successfully create an account in GatorExchange. Once a user has logged in, appropriate authentication headers are added in each request to the backend. 

Features exclusively for Authenticated Users:
1. Post a question to the GatorExchange platform
2. Add answers and comments to any question in the platform
3. Upvoting and downvoting questions, answers

- **Sprint3**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/user-authentication.gif)

### Questions List
The main page of the GatorExchange application is the `questions list view` page which has all the questions listed as a card. Each `question card` will show the title of the question, a glimpse of the question description, the number of answers available for the question, number of views, upvote and downvote aggregate count as well as tags of each question. On clicking any tag shown in the card, all questions with that particular tag will be listed. The questions list view page also has a button in the right top corner for users to post/ask their question to the GatorExchange community. 

 - **Sprint1**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint1/all-questions.gif)

 - **Sprint2 (Integrated with backend GET API)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint2/view-questions.gif)

 - **Sprint3 (Enabled tagged questions viewing option from question cards list)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/all-questions-tag.gif)

### Search Functionality
Any user, with or without an account in GatorExchange can use the search bar to search for questions using keywords. Once the response from the backend for the given keyword is received, the questions list is updated.  

 - **Sprint3 (Integrated search functionality with backend API)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/search.gif)

### Ask a question 
`Only for authenticated users`

Once a user clicks on the ask question button in the questions list view page of the application, the user will be navigated to the add question page. In the ask question page, users will be provided with the option to `post questions` in the format of question title, question body/description and associated tags. 

 - **Sprint1**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint1/ask-question.gif)

 - **Sprint2 (Integrated with backend POST API)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint2/ask-question.gif)

 - **Sprint3 (Added user auth functionalities using token in headers)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/ask-question.gif)


### View question 
In order to view a particular question and its associated answers/comments, users have to click on the desired question card in the questions list view page. This will navigate the user to the `question answer` page which will have the question title, entire question description, number of votes for the question, answers from other users along vote count for each answer, comments along with the option to add a comment. 

 - **Sprint1**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint1/question-answer.gif)

 - **Sprint2 (Integrated with backend GET API and enabled option to add comments and answers to the question using POST API)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint2/add-answer-comment.gif)

 - **Sprint3 (Enabled user authentication changes by including request headers for adding answers. Logged-in user check for adding answers and redirecting to login page otherwise)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/add-answer-comment-without-login.gif)

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/add-answer-comment-loggedin.gif)


### Upvote and Downvote functionalities
`Only for authenticated users`

Users that are authenticated(having an account in GatorExchange and logged-in) by the application, can upvote and downvote any question posted. These users can also upvote and downvote any answer given for a question. Voting functionalities can be done from the question detail view page. Aggregate vote count for every answer for a question will be shown.

 - **Sprint3**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/upvote-downvote-without-login.gif)

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/upvote-downvote-with-login.gif)

### Filter Questions
In the questions list page(home page), all users(both logged-in or not) can use the filter functionality to sort/filter questions as well view questions based on tags. 
Following are the filter categories: 
1. Filter based on - No Answer, Has Upvotes
2. Sort based on - Recent, views, Upvotes
3. Tags like - Java, React, Go etc.,

 - **Sprint3**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/filter.gif)

### All Tags
A list of all the tags used in all the questions posted in the platform will be listed in Tags page. Using the sidebar navigation the Tags page can be accessed. Each tag will be shown along with the number of questions in which the tag was used. Clicking on a particular tag in the tags page, will give a list of all questions with that tag. For example, clicking on the tag Go will list all questions related to Go language.

 - **Sprint3**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint3/tags-page.gif)

### Edit and delete questions functionality
This platform will allow the users to edit and delete the questions which they have posted. In order to perform these actions the user must be logged into their account. The users can only edit/delete the questions which they have posted. The edit/delete option will not be displayed in the questions which are posted by some other users. 

 - **Sprint4**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint4/edit-delete-question.gif)

### Edit and delete answers functionality
This platform will allow the users to edit and delete the answers which they have posted. In order to perform these actions the user must be logged into their account. The users can only edit/delete the answers which they have posted. The edit/delete option will not be displayed in the answers which are posted by some other users. 

 - **Sprint4**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint4/edit-delete-answer.gif)

### User Profile
The user can view their profile page by clicking the user profile picture displayed at the right end of the app bar. Once the user has logged into their account, the user profile picture icon will be displayed. Clicking on that icon will navigate the user to their profile page. The profile page will display their personal details, stats which include the number of questions they posted, the number of answers they posted and the number of tags they have used. The profile page will also display all the questions they have posted and the tags they have used, clicking on them will navigate the user to the corresponding question/ tag. 

 - **Sprint4**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint4/user-profile-page.gif)


### Header section
The header section consists of a topbar with the `GatorExchange logo` which allows navigation to home page. The topbar also provides an option to search questions using keywords through a `search bar`. This header section has the `Log In`, `Logout` options in the right corner.

### Sidebar
The application facilitates `easy navigation` for users, between different modules like home page, question list view page and tags view page(will be developed in later sprints) and the users page(will be developed in later sprints) using a navigation bar on the left side.
