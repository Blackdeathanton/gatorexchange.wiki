# Backend APIs

The GatorExchange Backend provides APIs for creating and reading questions that are posted by different users.

## Endpoints

 - `GET /api/v1/questions`
 - `GET /api/v1/questions/:id`
 - [`POST /api/v1/questions`](https://github.com/Blackdeathanton/gatorexchange/wiki/Backend#post-apiv1questions)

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
    "id": "Question ID"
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

</div>