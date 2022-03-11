# Postgres Database Schema
<br>

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many questions`
+ `has_many answers`
+ `has_many upvoted_answers`
<br>

## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `asker_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `asker_id` references `users`
+ index on `asker_id`
+ `belongs_to asker`
+ `has_many answers`
<br>

## `answers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `answerer_id`        | integer   | not null, indexed, foreign key |
| `question_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `answerer_id` references `users`
+ `question_id` references `questions`
+ `belongs_to answerer` 
+ `belongs_to question`

## `upvotes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `question_id`     | integer   | not null, indexed, foreign key |      
| `is_upvote`       | boolean   | not null                       |         
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ `is_upvote: true` = upvote, `false` = downvote
+ `user_id` references `users`  
+ `question_id` references `questions`
+ index on `[:question_id, :user_id], unique: true`
+ `belongs_to answer`
+ `belongs_to upvoting_user`
 * only upvotes on answers for now - integrating upvotes for questions later *

