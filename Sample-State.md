sample

```js
{
  entities:{
    users: {
      11: {
        id: 11,
        username: "Clone11",
        email: "clone1@kevinle.com"
      },
      22: {
        id: 22,
        username: "Clone22",
        email: "clone2@kevinle.com"
      }
      33: {
        id: 33,
        username: "Clone33",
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