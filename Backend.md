# Backend APIs

The GatorExchange Backend provides APIs for creating and reading questions that are posted by different users.

---

## Authentication

The APIs are categorized into APIs that require authentication and APIs that do not require authentication.

### Authenticated APIs
 - [`POST /api/v1/questions`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv1questions)
 - [`DELETE /api/v2/questions/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv2questionsid)
 - [`POST /api/v2/answers`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv2answers)
 - [`POST /api/v2/comments`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv2comments)
 - [`POST /api/v2/question/:id/vote/:vote`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-questionidvotevote)
 - [`DELETE /api/v3/questions/:id/answers/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv3questionsidanswersid)
 - [`POST /api/v3/questions/:id/update`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv3questionsidupdate)
 - [`POST /api/v3/questions/:id/answers/:id/update`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv3questionsidanswersidupdate)
 - [`DELETE /api/v4/questions/:id/comments/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv4questionsidcommentsid)
 - [`DELETE /api/v4/questions/:id/answers/:id/comments/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv4questionsidanswersidcommentsid)

For an API call to be considered authenticated, a refresh token must be added as a header in the request. The server validates the token before authenticating the request. The token can be fetched by logging in an existing user or by creating a new user.

### Signup and Login APIs

<div>
   <u><h4>POST /api/users/signup</h4></u>
   <b>Request body</b>

```json 
{
    "username": "testuser",
    "first_name": "Test",
    "last_name": "User",
    "email": "testuser@gmail.com",
    "password": ********
}
```

<b>Response body</b>

```json
{
    "InsertedID": "ObjectID"
}

```

```json
{
    "error": "Email Address exists already"
}

```

```json
{
    "error": "Username exists already"
}

```

<b>Restrictions</b>

 - Email Address and Username should be unique
 - Password must contain atleast 8 characters

</div>

<div>
   <u><h4>POST /api/users/login</h4></u>
   <b>Request body</b>

```json

{
    "email": "testuser@gmail.com",
    "password": *******
}

```

<b>Response body</b>

```json
{
    "id": "id",
    "username": "testuser",
    "email": "testuser@gmail.com",
    "token": "",
    "refresh_token": "",
    "created_time": "2022-03-29T18:34:37.494Z",
    "updated_time": "2022-03-29T18:34:37.494Z"
}
```

```json
{
    "error": "User not found"
}

```

</div>

---

## Endpoints

 - [`POST /api/v1/questions`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv1questions)
 - [`GET /api/v1/questions`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv1questions)
 - [`GET /api/v1/questions/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv1questionsid)
 - [`DELETE /api/v2/questions/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv2questionsid)
 - [`GET /api/v2/search?q=:query`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv2searchqquery)
 - [`POST /api/v2/answers`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv2answers)
 - [`POST /api/v2/comments`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv2comments)
 - [`POST /api/v2/question/:id/vote/:vote`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-questionidvotevote)
 - [`POST /api/v3/questions/:id/answers/:id/vote/:vote`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv3questionsidanswersidvotevote)
 - [`GET /api/v3/questions/tagged/:tag1%20:tag2`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv3questionstaggedtag120tag2-)
 - [`GET /api/v1/questions?filters=:param1,:param2`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-filter-questions-api-)
 - [`GET /api/v3/questions/tagged/:tag?filters=:param1,:param2`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-filter-questions-api-)
 - [`GET /api/v1/questions?sort=:param`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-sort-questions-api-)
 - [`GET /api/v2/search?q=:query&sort=:param`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-sort-questions-api-)
 - [`GET /api/v3/questions/tagged/:tag?sort=:param`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-sort-questions-api-)
 - [`DELETE /api/v3/questions/:id/answers/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv3questionsidanswersid)
 - [`POST /api/v3/questions/:id/update`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv3questionsidupdate)
 - [`POST /api/v3/questions/:id/answers/:id/update`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv3questionsidanswersidupdate)
 - [`GET /api/v3/tags`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv3tags)
 - [`DELETE /api/v4/questions/:id/comments/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv4questionsidcommentsid)
 - [`DELETE /api/v4/questions/:id/answers/:id/comments/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv4questionsidanswersidcommentsid)
 - [`GET /api/v4/users/:name`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv4usersname)

---

## Endpoint Definitions
<div>
   <u><h4>POST /api/v1/questions</h4></u>
   <b>Request body</b>

```json 
{
    "author": "Author Name",
    "author_email": "Author Email",
    "title": "Question title",
    "body": "Question body",
    "tags": ["List of tags"],
    "answers": [],
    "comments": [],
    "upvotes": 0,
    "downvotes": 0,
    "views": 0
}
```
  <b>Response body</b>

```json
{
    "_id": "Question ID"
}
```

  <b>Sample Request Body</b>

```json
{
    "author": "Brian",
    "author_email": "Brian@ff.com",
    "title": "How good is Gorilla-Mux framework for web development in Golang?",
    "body": "I have started to develop a web application with Golang. I have started off with Gorilla-Mux framework. I would like to know if it is a good framework or do you have any suggestions?",
    "tags": ["go", "web-development"],
    "answers": [],
    "comments": [],
    "upvotes": 0,
    "downvotes": 0,
    "views": 0
}
```

  <b>Sample Response Body</b>

```json
{
    "_id": "61fa02d85a82885c6ef0defa"
}
```
| Parameter | Explanation |
--- | ---
"author" | Name of the question's author
"author_email" | Email of the question's author
"title" | Title of the question
"body" | Explanation of the question
"tags" | Tags relevant to the question
"answers" | Answers provided for the question (Should be empty)
"comments" | Comments provided for the question (Should be empty)
"upvotes" | Upvotes given for the question (Should be zero)
"downvotes" | Downvotes given for the question (Should be zero)
"views" | Number of times the question was viewed (Should be zero)

  <b>API Demo</b>

Success Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/[POST]_AddQuestion.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/[POST]_AddQuestion_Error_Response.gif)

</div>

<div>
   <u><h4>GET /api/v1/questions</h4></u>
   
  <b>Response body</b>

```json
{
    "_id": "Question ID",
    "answers_count": "Number of Answers",
    "comments_count": "Number of Comments",
    "author": "Author Name",
    "body": "Question body",
    "createdtime": "Question created time",
    "downvotes": "Number of Downvotes",
    "email": "Author Email",
    "tags": ["List of tags"],
    "title": "Question title",
    "updatedtime": "Question updated time",
    "upvotes": "Number of Upvotes",
    "views": "Number of Question Views"
}
```

  <b>Sample Response Body</b>

```json
[
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "answers_count": 0,
      "comments_count": 0,
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 0,
      "views": 0
  }
  ,
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "answers_count": 0,
      "comments_count": 0,
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "createdtime": "2022-02-01T23:04:40.305-05:00",
      "downvotes": 0,
      "email": "Brian@ff.com",
      "id": "61fa02d85a82885c6ef0def9",
      "tags": ["go", "web-development"],
      "title": "How good is Gorilla-Mux framework for web development in Golang?",
      "updatedtime": "2022-02-01T23:04:40.305-05:00",
      "upvotes": 0,
      "views": 0
  }
]
```
| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"answers_count" | Number of answers present in the question
"comments_count" | Number of comments present in the question
"author" | Name of the question's author
"body" | Explanation of the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

  <b>API Demo</b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/[GET]_GetAllQuestions.gif)

</div>

<div>
   <u><h4>GET /api/v1/questions/:id</h4></u>
   
  <b>Response body</b>

```json
{
    "_id": "ID from the GET request",
    "answers": ["List of Answers"],
    "author": "Author Name",
    "body": "Question body",
    "comments": ["List of Comments"],
    "createdtime": "Question created time",
    "downvotes": "Number of Downvotes",
    "email": "Author Email",
    "tags": ["List of tags"],
    "title": "Question title",
    "updatedtime": "Question updated time",
    "upvotes": "Number of Upvotes",
    "views": "Number of Question Views"
}
```

  <b>Sample Response Body</b>

```json
{
    "_id": "61f8501e5a82885c6ef0def8",
    "answers": [],
    "author": "Owen Shah",
    "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
    "comments": [],
    "createdtime": "2022-01-31T16:09:50.915-05:00",
    "downvotes": 0,
    "email": "owen@ff.com",
    "id": "61f8501e5a82885c6ef0def7",
    "tags": ["go", "web-development"],
    "title": "How good is Gin framework for web development in Golang?",
    "updatedtime": "2022-01-31T16:09:50.915-05:00",
    "upvotes": 0,
    "views": 0
}
```
| Parameter | Explanation |
--- | ---
"_id" | ID of the question requested
"answers" | Answers provided for the question
"author" | Name of the question's author
"body" | Explanation of the question
"comments" | Comments provided for the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

  <b>API Demo</b>

Success Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/[GET]_GetQuestionById.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/[GET]_GetQuestionById_Error_Response.gif)

</div>

<div>
   <u><h4>DELETE /api/v2/questions/:id</h4></u>
   
  <b>Response Body</b>

```json
{
   "error/status": "Error/Status Message"
}
```
  <b> Sample Response Body </b>

```json 
{
    "status": "Question deleted successfully"
}
```

```json
{
    "error": "Question with the ID is not found"
}
```
   <b> API Demo </b>

Success Response
![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BDELETE%5D_DeleteQuestion_Success.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BDELETE%5D_DeleteQuestion_Failure.gif)
</div>

<div>
   <u><h4>GET /api/v2/search?q=:query</h4></u>
   
  <b>Response body</b>

```json
{
    "_id": "Question ID",
    "answers_count": "Number of Answers",
    "comments_count": "Number of Comments",
    "author": "Author Name",
    "body": "Question body",
    "createdtime": "Question created time",
    "downvotes": "Number of Downvotes",
    "email": "Author Email",
    "tags": ["List of tags"],
    "title": "Question title",
    "updatedtime": "Question updated time",
    "upvotes": "Number of Upvotes",
    "views": "Number of Question Views"
}
```

  <b>Sample Request</b>
  ```
  http://<server_url>:<server_port>/api/v2/search?q=good
  ```

  <b>Sample Response Body</b>

```json
[
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "answers_count": 0,
      "comments_count": 0,
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 0,
      "views": 0
  }
  ,
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "answers_count": 0,
      "comments_count": 0,
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "createdtime": "2022-02-01T23:04:40.305-05:00",
      "downvotes": 0,
      "email": "Brian@ff.com",
      "id": "61fa02d85a82885c6ef0def9",
      "tags": ["go", "web-development"],
      "title": "How good is Gorilla-Mux framework for web development in Golang?",
      "updatedtime": "2022-02-01T23:04:40.305-05:00",
      "upvotes": 0,
      "views": 0
  }
]
```
| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"answers_count" | Number of answers present in the question
"comments_count" | Number of comments present in the question
"author" | Name of the question's author
"body" | Explanation of the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BGET%5D_SearchQuestions.gif)

</div>

<div>
   <u><h4>POST /api/v2/answers</h4></u>
   <b>Request body</b>

```json 
{
    "question_id": "Question Id",
    "author": "Author Name",
    "body": "Answer body",
    "upvotes": 0,
    "downvotes": 0
}
```
  <b>Response body</b>

```json
{
    "InsertedID": "Answer_Id"
}
```

```json
{
   "error/status": "Error/Status Message"
}
```

  <b>Sample Request Body</b>

```json
{
    "question_id": "61fa02d85a82885c6ef0def9",
    "author": "Owen Shah",
    "body": "Gin is a web framework written in Go (Golang). It features a martini-like API with performance that is up to 40 times faster thanks to httprouter. If you need performance and good productivity, you will love Gin.",
    "upvotes": 0,
    "downvotes": 0
}
```

  <b>Sample Response Body</b>

```json
{
    "InsertedID": "62211f1a4df5650d2f7625d2"
}
```

```json
{
    "error": "Error occured while adding answer"
}
```

| Parameter | Explanation |
--- | ---
"question_id" | Id of the Question
"author" | Name of the answer's author
"body" | Answer to the question
"comments" | Comments provided for the answer (Should be empty)
"upvotes" | Upvotes given for the question (Should be zero)
"downvotes" | Downvotes given for the question (Should be zero)
"answer_Id" | Newly generated answer Id

   <b> API Demo </b>

Success Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_AddAnswer_Success_Response.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_AddAnswer_Error_Response.gif)
</div>

<div>
   <u><h4>POST /api/v2/comments</h4></u>
   <b>Request body</b>

```json 
{
    "question_id": "Question Id",
    "answer_id": "Answer Id",
    "author": "Author Name",
    "body": "Answer body"
}
```
  <b>Response body</b>

```json
{
    "InsertedID": "comment_Id"
}
```

```json
{
   "error/status": "Error/Status Message"
}
```

  <b>Sample Request Body</b>

```json
{
    "question_id": "61fa02d85a82885c6ef0def9",
    "answer_id": "62211f1a4df5650d2f7625d2",
    "author": "Brian",
    "body": "Thank You for your Feedback."
}
```

  <b>Sample Response Body</b>

```json
{
    "InsertedID": "62211f1a4df5650d2f7625d2"
}
```

```json
{
    "error": "Error occured while adding comment"
}
```

| Parameter | Explanation |
--- | ---
"question_id" | Id of the Question
"answer_id" | Id of the Answer
"author" | Name of the answer's author
"body" | Answer to the question
"comment_Id" | Newly generated comment Id

   <b> API Demo </b>

Success Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_AddComment_Success_Response.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_AddComment_Error_Response.gif)
</div>

<div>
  <u><h4>POST /api/v2/questions/:id/vote/:vote</h4></u>
   
  <b>Response Body</b>

```json
{
   "error/status": "Error/Status Message"
}
```
  <b> Sample Response Body </b>

```json 
{
    "status": "Vote updated successfully"
}
```

```json
{
    "error": "Vote update failed"
}
```

   <b> API Demo </b>

Success Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_UpdateVotes_Upvote.gif)
![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_UpdateVotes_Downvote.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_UpdateVotes_Error_Response.gif)

</div>


<div>
  <u><h4>POST /api/v3/questions/:id/answers/:id/vote/:vote</h4></u>

  <b> Sample Request </b>

  ```
  http://<server_url>:<server_port>/api/v3/questions/<question_id>/answers/<answer_id>/vote/upvote
  http://<server_url>:<server_port>/api/v3/questions/<question_id>/answers/<answer_id>/vote/downvote
  ```
   
  <b>Response Body</b>

```json
{
   "error/status": "Error/Status Message"
}
```
  <b> Sample Response Body </b>

```json 
{
    "status": "Vote updated successfully"
}
```

```json
{
    "error": "An error occurred"
}
```

   <b> API Demo </b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_UpdateAnswerVotes.gif)


</div>


<div>
  <u><h4>GET /api/v3/questions/tagged/:tag1%20:tag2... </h4></u>

  <b> Sample Request </b>

  ```
  http://<server_url>:<server_port>/api/v3/questions/tagged/web-development%20go
  ```
   
  <b>Response Body</b>

```json
[
  {
      "_id": "Question ID",
      "answers_count": "Number of Answers",
      "comments_count": "Number of Comments",
      "author": "Author Name",
      "body": "Question body",
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
]
```
  <b> Sample Response Body </b>

```json
[
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
  ,
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-02-01T23:04:40.305-05:00",
      "downvotes": 0,
      "email": "Brian@ff.com",
      "id": "61fa02d85a82885c6ef0def9",
      "tags": ["go", "web-development"],
      "title": "How good is Gorilla-Mux framework for web development in Golang?",
      "updatedtime": "2022-02-01T23:04:40.305-05:00",
      "upvotes": 3,
      "views": 10
  }
]
```

| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"author" | Name of the question's author
"body" | Explanation of the question
"answers_count" | Number of answers present in the question
"comments_count" | Number of comments present in the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

   ![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BGET%5D_GetQuestionsByTag.gif)

</div>


<div>
  <u><h4>GET Filter Questions API </h4></u>

  <b> Sample Request </b>

  ```
  http://<server_url>:<server_port>/api/v1/questions?filters=HasUpvotes,NoAnswers
  http://<server_url>:<server_port>/api/v3/questions/tagged/go?filters=HasUpvotes,NoAnswers
  ```
   
  <b>Response Body</b>

```json
[
  {
      "_id": "Question ID",
      "author": "Author Name",
      "body": "Question body",
      "answers_count": "Number of Answers",
      "comments_count": "Number of Comments",
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
]
```
  <b> Sample Response Body </b>

  Params: HasUpvotes,NoAnswers

```json
[
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 5
  }
  ,
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-02-01T23:04:40.305-05:00",
      "downvotes": 0,
      "email": "Brian@ff.com",
      "id": "61fa02d85a82885c6ef0def9",
      "tags": ["go", "web-development"],
      "title": "How good is Gorilla-Mux framework for web development in Golang?",
      "updatedtime": "2022-02-01T23:04:40.305-05:00",
      "upvotes": 3,
      "views": 10
  }
]
```
| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"author" | Name of the question's author
"body" | Explanation of the question
"answers_count" | Number of answers present in the question
"comments_count" | Number of comments present in the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BGET%5D_FilterQuestions.gif)

</div>


<div>
  <u><h4>GET Sort Questions API </h4></u>

  <b> Sample Request </b>

  ```
  http://<server_url>:<server_port>/api/v1/questions?sort=upvotes
  http://<server_url>:<server_port>/api/v2/search?q=go&sort=upvotes
  http://<server_url>:<server_port>/api/v3/questions/tagged/go?sort=upvotes
  ```
   
  <b>Response Body</b>

```json
[
  {
      "_id": "Question ID",
      "author": "Author Name",
      "body": "Question body",
      "answers_count": "Number of Answers",
      "comments_count": "Number of Comments",
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
]
```
  <b> Sample Response Body </b>

  Param: upvotes

```json
[
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
  ,
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-02-01T23:04:40.305-05:00",
      "downvotes": 0,
      "email": "Brian@ff.com",
      "id": "61fa02d85a82885c6ef0def9",
      "tags": ["go", "web-development"],
      "title": "How good is Gorilla-Mux framework for web development in Golang?",
      "updatedtime": "2022-02-01T23:04:40.305-05:00",
      "upvotes": 3,
      "views": 10
  }
]
```

Param: views

```json
[
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
  ,
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-02-01T23:04:40.305-05:00",
      "downvotes": 0,
      "email": "Brian@ff.com",
      "id": "61fa02d85a82885c6ef0def9",
      "tags": ["go", "web-development"],
      "title": "How good is Gorilla-Mux framework for web development in Golang?",
      "updatedtime": "2022-02-01T23:04:40.305-05:00",
      "upvotes": 3,
      "views": 10
  }
]
```

Param: recent

```json
[
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-02-01T23:04:40.305-05:00",
      "downvotes": 0,
      "email": "Brian@ff.com",
      "id": "61fa02d85a82885c6ef0def9",
      "tags": ["go", "web-development"],
      "title": "How good is Gorilla-Mux framework for web development in Golang?",
      "updatedtime": "2022-02-01T23:04:40.305-05:00",
      "upvotes": 3,
      "views": 10
  },
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "answers_count": 0,
      "comments_count": 0,
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
]
```

| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"author" | Name of the question's author
"body" | Explanation of the question
"answers_count": "Number of Answers",
"comments_count": "Number of Comments",
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BGET%5D_SortQuestions.gif)

</div>

<div>
   <u><h4>DELETE /api/v3/questions/:id/answers/:id</h4></u>
   
  <b>Response Body</b>

```json
  {
      "_id": "Question ID",
      "answers": ["List of Answers"],
      "author": "Author Name",
      "body": "Question body",
      "comments": ["List of Comments"],
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
```
  <b> Sample Response Body </b>

```json 
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "answers": [],
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "comments": [],
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
```

```json
{
    "error": "An unknown error occurred"
}
```

| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"answers" | Answers provided for the question
"author" | Name of the question's author
"body" | Explanation of the question
"comments" | Comments provided for the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BDELETE%5D_DeleteAnswer.gif)

</div>


<div>
   <u><h4>POST /api/v3/questions/:id/update</h4></u>
   
  <b>Request Body</b>
   
```json
  {
      "title": "Question title",
      "body": "Question body"
  }
```
   
  <b>Sample Request Body</b>
   
```json
  {
      "title": "How good is Gin framework for web development in Golang?",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?"
  }
```

  <b>Response Body</b>

```json
  {
      "_id": "Question ID",
      "answers": ["List of Answers"],
      "author": "Author Name",
      "body": "Question body",
      "comments": ["List of Comments"],
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
```

  <b> Sample Response Body </b>

```json 
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "answers": [],
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "comments": [],
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
```

```json
{
    "error": "An unknown error occurred"
}
```

| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"answers" | Answers provided for the question
"author" | Name of the question's author
"body" | Explanation of the question
"comments" | Comments provided for the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_UpdateQuestion.gif)

</div>


<div>
   <u><h4>POST /api/v3/questions/:id/answers/:id/update</h4></u>
   
  <b>Request Body</b>
   
```json
  {
      "body": "Answer body"
  }
```
   
  <b>Sample Request Body</b>
   
```json
  {
      "body": "Gin is a web framework written in Go (Golang). It features a martini-like API with performance that is up to 40 times faster thanks to httprouter. If you need performance and good productivity, you will love Gin."
  }
```

  <b>Response Body</b>

```json
  {
      "_id": "Question ID",
      "answers": ["List of Answers"],
      "author": "Author Name",
      "body": "Question body",
      "comments": ["List of Comments"],
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
```

  <b> Sample Response Body </b>

```json 
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "answers": 
      [
        {
          "author": "John",
          "body": "Gin is a web framework written in Go (Golang). It features a martini-like API with performance that is up to 40 times faster thanks to httprouter. If you need performance and good productivity, you will love Gin.",
          "comments": [],
          "createdtime": "2022-03-31T21:07:33.712-04:00",
          "downvotes": 1,
          "id": "6246505520246471cd2a8cf4",
          "questionid": "61f8501e5a82885c6ef0def7",
          "updatedtime": "2022-03-31T21:07:33.712-04:00",
          "upvotes": 2
        }
      ],
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "comments": [],
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
```

```json
{
    "error": "An Error Occurred"
}
```

| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"answers" | Answers provided for the question
"author" | Name of the question's author
"body" | Explanation of the question
"comments" | Comments provided for the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BPOST%5D_UpdateAnswer.gif)

</div>


<div>
   <u><h4>GET /api/v3/tags</h4></u>
   
   <b>Response Body</b>

```json
  {
      "_id": "Tag Name",
      "count": "Tag Count"
  }
```

  <b> Sample Response Body </b>

```json 
[
  {
    "_id": "web-development",
    "count": 2
  },
  {
    "_id": "react",
    "count": 8
  },
  {
    "_id": "go",
    "count": 2
  },
  {
    "_id": "linux",
    "count": 4
  }
]
```

```json
{
    "error": "An Error Occurred"
}
```

| Parameter | Explanation |
--- | ---
"_id" | Name of the Tag
"count" | Number of Questions with the Tag

   <b> API Demo </b>

   ![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BGET%5D_GetAllTags.gif)

</div>

<div>
   <u><h4>DELETE /api/v4/questions/:id/comments/:id</h4></u>
   
  <b>Response Body</b>

```json
  {
      "_id": "Question ID",
      "answers": ["List of Answers"],
      "author": "Author Name",
      "body": "Question body",
      "comments": ["List of Comments"],
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
```
  <b> Sample Response Body </b>

```json 
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "answers": [],
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "comments": [],
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
```

```json
{
    "error": "An unknown error occurred"
}
```

| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"answers" | Answers provided for the question
"author" | Name of the question's author
"body" | Explanation of the question
"comments" | Comments provided for the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

Success Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BDELETE%5D_DeleteCommentById_I_Success_Response.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BDELETE%5D_DeleteCommentById_I_Error_Response.gif)


</div>

<div>
   <u><h4>DELETE /api/v4/questions/:id/answers/:id/comments/:id</h4></u>
   
  <b>Response Body</b>

```json
  {
      "_id": "Question ID",
      "answers": ["List of Answers"],
      "author": "Author Name",
      "body": "Question body",
      "comments": ["List of Comments"],
      "createdtime": "Question created time",
      "downvotes": "Number of Downvotes",
      "email": "Author Email",
      "tags": ["List of tags"],
      "title": "Question title",
      "updatedtime": "Question updated time",
      "upvotes": "Number of Upvotes",
      "views": "Number of Question Views"
  }
```
  <b> Sample Response Body </b>

```json 
  {
      "_id": "61f8501e5a82885c6ef0def8",
      "answers": 
      [
        {
          "author": "John",
          "body": "Gin is a web framework written in Go (Golang). It features a martini-like API with performance that is up to 40 times faster thanks to httprouter. If you need performance and good productivity, you will love Gin.",
          "comments": [],
          "createdtime": "2022-03-31T21:07:33.712-04:00",
          "downvotes": 1,
          "id": "6246505520246471cd2a8cf4",
          "questionid": "61f8501e5a82885c6ef0def7",
          "updatedtime": "2022-03-31T21:07:33.712-04:00",
          "upvotes": 2
        }
      ],
      "author": "Owen Shah",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "comments": [],
      "createdtime": "2022-01-31T16:09:50.915-05:00",
      "downvotes": 0,
      "email": "owen@ff.com",
      "id": "61f8501e5a82885c6ef0def7",
      "tags": ["go", "web-development"],
      "title": "How good is Gin framework for web development in Golang?",
      "updatedtime": "2022-01-31T16:09:50.915-05:00",
      "upvotes": 4,
      "views": 15
  }
```

```json
{
    "error": "An unknown error occurred"
}
```

| Parameter | Explanation |
--- | ---
"_id" | ID assigned to the question
"answers" | Answers provided for the question
"author" | Name of the question's author
"body" | Explanation of the question
"comments" | Comments provided for the question
"createdtime" | Time of question creation
"downvotes" | Downvotes given for the question
"email" | Email of the question's author
"tags" | Tags relevant to the question
"title" | Title of the question
"updatedtime" | Time of question updation
"upvotes" | Upvotes given for the question
"views" | Number of times the question was viewed

   <b> API Demo </b>

Success Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BDELETE%5D_DeleteCommentById_II_Success_Response.gif)

Failure Response

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BDELETE%5D_DeleteCommentById_II_Error_Response.gif)

</div>


<div>
   <u><h4>GET /api/v4/users/:name</h4></u>
   
  <b>Response body</b>

```json
[
  {
      "id": "User Id",
      "answers": ["List of Answers"],
      "createdtime": "User created time",
      "email": "User Email",
      "firstname": "User's First Name",
      "lastname": "User's Last Name",
      "username": "Username",
      "Questions": ["List of Questions"],
      "tags": ["List of tags"],
  }
]
```

  <b>Sample Response Body</b>

```json
[
  {
    "answers": [
      {
        "body": "<p>Gin is a web framework written in Go (Golang). It features a martini-like API with performance that is up to 40 times faster thanks to httprouter. If you need performance and good productivity, you will love Gin.</p>",
        "createdtime": "2022-04-01T01:07:33.712Z",
        "downvotes": 1,
        "id": "6246505520246471cd2a8cf4",
        "questionid": "61f8501e5a82885c6ef0def7",
        "updatedtime": "2022-04-02T00:54:00.271Z",
        "upvotes": 2
      }
    ],
    "createdtime": "2022-03-31T00:27:58.526Z",
    "email": "admin1@abc.com",
    "firstname": "admin",
    "id": "6244f58e44be2861e447bfda",
    "lastname": "one",
    "questions": [
      {
        "author_email": "admin1@abc.com",
        "body": "<p><strong>Content</strong></p>",
        "createdtime": "2022-04-01T21:02:35.597Z",
        "downvotes": 1,
        "id": "6247686b33ef57dcc70d43f4",
        "tags": [
          "questions",
          "POST",
          "API"
        ],
        "title": "Questions POST API not working test",
        "updatedtime": "2022-04-19T23:29:37.865Z",
        "upvotes": 8,
        "views": 21
      }
    ],
    "tags": [
      {
        "_id": "questions"
      },
      {
        "_id": "mapreduce"
      },
      {
        "_id": "POST"
      },
      {
        "_id": "API"
      }
    ],
    "username": "admin1"
  }
]
```
| Parameter | Explanation |
--- | ---
"id" | ID of the user
"answers" | List of Answers provided by the User
"createdtime" | Time when the user was created
"email" | User Email
"firstname" | User's First Name
"lastname" | User's Last Name
"username" | Username of the User
"Questions" | List of Questions asked by the User
"tags" | List of tags used by the user

  <b>API Demo</b>

![](https://github.com/Blackdeathanton/gatorexchange/blob/master/resources/images/backend/%5BGET%5D_GetUserData.gif)

</div>
