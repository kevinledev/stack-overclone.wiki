## Components
- `Root`
  - `App`
    - `Nav`
    - `Content`
    - `Footer`

## Frontend Routes
- `/` - landing page

- `/login` - login page
  - `SessionForm`

- `/signup` - signup page
  - `SessionForm`

- `/users` - `SHOW` page of all users

- `/questions` - `INDEX` of all questions
  - `QuestionIndex`
    - `QuestionIndexItem`

- `/questions/:questionId` - `SHOW` page of a specific question
  - `QuestionThread`

- `questions/new` - `CREATE` a question (ask a question)
  - `QuestionForm` 
    - form action changes depending on frontend route


<div class="panel panel-gitlab-orange">
**Heading**
{: .panel-heading}
<div class="panel-body">

- `questions/:questionId/edit` - `EDIT` question text (only for the question asker)
  - `QuestionForm` 
    - form action changes depending on frontend route

</div>
</div>






