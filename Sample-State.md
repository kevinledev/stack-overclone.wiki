sample

```js
{
  entities:{
    users: {
      1: {
        id: 1,
        username: "Clone1",
        email: "clone1@kevinle.com"
      },
      2: {
        id: 2,
        username: "Clone2",
        email: "clone2@kevinle.com"
      }
      3: {
        id: 3,
        username: "Clone3",
        email: "clone3@kevinle.com"
      }
    },
    questions: {},
    answers: {},
    votes: {}
  }
  ui: {
     loading: true/false
   },
  errors: {
     login: ["Incorrect username/password combination"],
     question_form: ["Question body cannot be blank"],
   },
  session: { currentUserId: 10 }
}
```