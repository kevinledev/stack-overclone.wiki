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

- `/questions` - `INDEX` of all questions
  - `QuestionIndex`
    - `QuestionIndexItem`

- `/questions/:questionId` - `SHOW` page of a specific question
  - `QuestionThread`

- `questions/new` - `CREATE` a question (ask a question)
  - `QuestionForm`

- `questions/:questionId/edit` - `EDIT` question text (only for the question asker)
  - `QuestionForm`




