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
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many asked_questions`
+ `has_many answers`
+ `has_many answers_voted_on`
<br>

## `questions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | text      | not null                       |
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
| `body`               | string    | not null                       |
| `answerer_id`        | integer   | not null, indexed, foreign key |
| `question_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ `answerer_id` references `users`
+ `question_id` references `questions`
+ `belongs_to answerer` 
+ `belongs_to question`
<br>

## `votes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `voter_id`        | integer   | not null, indexed, foreign key |
| `voteable_id`     | integer   | not null, indexed, foreign key |      
| `voteable_type`   | string    | not null                       |    
| `value`           | integer   | not null                       |           
+ `value: 1` = upvote, `-1` = downvote
+ `voter_id` references `users`  
+ `question_id` references `questions`
+ index on `[:question_id, :voter_id], unique: true`
+ `belongs_to answer`
+ `belongs_to voter`
 * only upvotes on answers for now - integrating upvotes for questions later *

