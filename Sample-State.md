sample

```js
{
  entities:{
    users: {
      1: {
        id: 1,
        username: "Kevin",
        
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