## Frontend features

The GatorExchange Frontend provides the following features to the users:
* View list of all questions asked 
* Ask/Post a question to the GatorExchange community 
* View a particular question from list page
* Application Topbar
* Navigate between questions, home and other pages using the sidebar

## Feature Description

### Questions List
The main page of the GatorExchange application is the `questions list view` page which has all the questions listed as a card. Each `question card` will show the title of the question, a glimpse of the question description, the number of answers available for the question, number of views, upvote and downvote count. The questions list view page also has a button in the right top corner for users to post/ask their question to the GatorExchange community. 

 - **Sprint1**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint1/all-questions.gif)

 - **Sprint2 (Integrated with backend GET API)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint2/view-questions.gif)

### Ask a question
Once a user clicks on the ask question button in the list view page of the application, the user will be navigated to the add question page. In the ask question page, users will be provided with the option to `post questions` in the format of question title, question body/description and associated tags.

 - **Sprint1**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint1/ask-question.gif)

 - **Sprint2 (Integrated with backend POST API)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint2/ask-question.gif)

### View question 
In order to view a particular question and its associated answers, users have to click on the desired question card in the list view page. This will navigate the user to the `question answer` page which will have the question title, entire question description, answers from other users along with the upvote and downvote for each answer, comments along with the option to add a comment.

 - **Sprint1**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint1/question-answer.gif)

 - **Sprint2 (Integrated with backend GET API and enabled option to add comments and answers to the question using POST API)**

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/frontend/sprint2/add-answer-comment.gif)

### Header section
The header section consists of a topbar with the `GatorExchange logo` which allows navigation to home page. The topbar also provides an option to search questions and answers through a `search bar`.

### Sidebar
The application facilitates `easy navigation` for users, between different modules like home page, question list view page and tags view page(will be developed in later sprints) and the users page(will be developed in later sprints) using a navigation bar on the left side.
