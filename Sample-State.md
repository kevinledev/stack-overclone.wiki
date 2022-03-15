sample

```js
{
  entities: {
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
        askerId: 11,
        title: "How do I make a website clone?",
        body: "Not sure where to start for a website clone. What does everyone think?",
      },
      2: {
        id: 2,
        askerId: 22,
        title: "Ruby or Javascript as a first language?",
        body: "Hello Stack Overclones. I want to pick up coding. I am reading that it is recommended that 
               I learn Ruby or Javascript as my first language. Which of those two would you recommend?",
      },
      3: {
        id: 3,
        askerId: 33,
        title: "How do I make a website clone?",
        body: "Not sure where to start for a website clone. What does everyone think?",
      }
    },
    answers: {
      1: {
        id: 1,
        questionId: 1,
        answererId: 22,
        body: "App Academy Open has a great guide on building a website clone - I recommend checking that out."
      },
      2: {
        id: 2
      },
      3: {
        id: 3
      }
    },
    votes: {
      1: {
        id: 1,
        voter_id: 22,
        question_id: 1,
        isUpvote: false
      },
      2: { 
        id: 2,
        voter_id: 11,
        isUpvote: true
      }
    }
  },
  ui: {
     loading: true/false
   },
  errors: {
     login: ["Incorrect username/password combination"],
     question_form: ["Question body cannot be blank"],
   },
  session: { currentUserId: 11 }
}
```