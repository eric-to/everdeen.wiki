```javascript 

{
   entities: {
     users: {
       1: {
         id: 1,
         email: 'erto@berkeley.edu',
         first_name: 'Eric',
         last_name: 'To'
       },
       2: {
         id: 2,
         email: 'joannechen@berkeley.edu'
         first_name: 'Joanne',
         last_name: 'Chen'
       }
     },
     balances: {
        1: {
          id: 1,
          user_id: 1,
          balance: 2000.4
        },
        2: {
          id: 2,
          user_id: 2,
          balance: 20000.2
        }
     },
     transactions: {
       1: {
         id: 1,
         userId: 1,
         symbol: 'GOOG',
         shares: 100,
       },
       2: {
         id: 2,
         userId: 2,
         symbol: CAKE,
         shares: 50
       },
       3: {
         id: 3,
         userId: 2,
         symbol: GOOG,
         shares: -50
       }
     },
     watches: {
       1: {
         userId: 1,
         symbol: 'GOOG'
       },
       2: {
         userId: 1,
         symbol: 'CAKE'
       }
     }
   },
   ui: {
     loading: true/false
   },
   errors: {
     login: ["Incorrect username or password"],
     transactionForm: ["Not enough buying power"]
   },
   session: { currentUserId: 2 }
 }
```