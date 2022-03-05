# Backend APIs

The GatorExchange Backend provides APIs for creating and reading questions that are posted by different users.

## Endpoints

 - [`POST /api/v1/questions`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv1questions)
 - [`GET /api/v1/questions`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv1questions)
 - [`GET /api/v1/questions/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#get-apiv1questionsid)
 - [`DELETE /api/v2/questions/:id`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#delete-apiv2questionsid)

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
[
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
  ,
  {
      "_id": "61fa02d85a82885c6ef0defa",
      "answers": [],
      "author": "Brian",
      "body": "I have started to develop a web application with Golang. I have started off with Gin framework. I would like to know if it is a good framework or do you have any suggestions?",
      "comments": [],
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
   <u><h4>DELETE /api/v2/questions:id</h4></u>
   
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