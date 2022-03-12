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
      },
      33: {
        id: 33,
        username: "Clone33",
        email: "clone3@kevinle.com"
      }
    },
    questions: {
      1: {
        id: 1,
        askerId: 11
        title: "How do I make a website clone?",
        body: "Not sure where to start for a website clone. What does everyone think?",
      },
      2: {
        id: 1,
        askerId: 11
        title: "How do I make a website clone?",
        body: "Not sure where to start for a website clone. What does everyone think?",
      },
      3: {
        id: 1,
        askerId: 11
        title: "How do I make a website clone?",
        body: "Not sure where to start for a website clone. What does everyone think?",
      }
    }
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