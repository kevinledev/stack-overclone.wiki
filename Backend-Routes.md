Backend Routes

## HTML
+ `GET /` - `StaticPagesController#root`

## API Endpoints
## `users`
+ `GET /api/users` - returns user information of displayed questions
+ `POST /api/users` - signup

## `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

## `questions`
+ `GET /api/questions` - returns questions
+ `GET /api/questions/:id` - returns specific question
+ `POST /api/questions` - create(ask) a question
+ `PATCH /api/questions/:id` - edit(update) a question
+ `DELETE /api/questions/:id` - remove a question

## `votes`
+ `POST /api/votes` - upvote or downvote a question
+ `DELETE /api/votes/:id` - undo upvote/downvote
 