# Sample State

   entities: {
     questions: {
       1: {
         id: 1,
         title: "I can't log to the console in ruby"
         body: "I've been up all night and I can't get this to work!",
         asker_id: 10,
         vote_ids: []
       },
       2: {
         id: 2,
         title: "Why won't my code work?"
         body: "Look at the below: <pretend you see some broken code here>",
         asker_id: 20,
         vote_ids: []
       }
     },
     users: {
       10: {
         id: 10,
         email: "aaaaa@yah00.com",
         display_name: "steelydanrules",
         asked_questionsIds: [1],
         liked_questionsIds: [10],       
       },
       20: {
         id: 20,
         email: "Omelnykov21@gmaillil.com",
         display_name: "shakhtarnumber1fan",
         asked_questionsIds: [2],
         liked_questionsIds: [1],       
       },
       30: {
         id: 30,
         email: "yoko_ono@hothothotmail.com",
         display_name: "john_lennon",
         asked_questionsIds: [],
         liked_questionsIds: [1, 2],       
       },
     },
   answers: { 
      1: {
        id: 1,
        answerer_id: 10,
        question_id: 2,
        parent_answer_id: [] ,
        body: "throw a console.log on line 16",
        likerIds: [20],
      },
      2: {
        id: 2,
        answerer_id: 20,
        question_id: 1,
        parent_answer_id: [] ,
        body: "you have to use 'print' in ruby--not console.log...LOL"
        likerIds: [10],
      },
      3: {
        id: 3,
        answerer_id: 30,
        question_id: 1,
        parent_answer_id: 2 ,
        body: "lol get a load of this guy"
        likerIds: [20],
      },
   },
   ui: {
     loading: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     question_form: ["Question body cannot be blank"],
   },
   session: { currentUserId: 10 }
 }