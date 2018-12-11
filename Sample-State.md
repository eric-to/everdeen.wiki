## Sample State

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
         email: 'joanne@joanne.joanne'
         first_name: 'Joanne',
         last_name: 'Joanne'
       }
     },
     deposits: {
        1: {
          id: 1,
          user_id: 1,
          balance: 4060.89,
          created_at: 2012-11-11-21T09:33:28Z
        },
        2: {
          id: 2,
          user_id: 2,
          balance: 22222.22,
          created_at: 2012-11-12-21T09:33:28Z
        }
     },
     transactions: {
       1: {
         id: 1,
         userId: 2,
         symbol: 'GOOG',
         shares: 100,
         created_at: 2012-12-09-21T09:33:28Z
       },
       2: {
         id: 2,
         userId: 1,
         symbol: CAKE,
         shares: 50,
         created_at: 2012-12-12-21T09:33:28Z
       },
       3: {
         id: 3,
         userId: 2,
         symbol: GOOG,
         shares: -50,
         created_at: 2012-12-20-21T09:33:28Z
       }
     },
     watches: {
       1: {
         userId: 1,
         symbol: 'GOOG'
       },
       2: {
         userId: 2,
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