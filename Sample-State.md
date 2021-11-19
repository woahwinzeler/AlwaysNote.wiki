
```js
{
  entities: {
    notebooks: {
      1: {
          id: 1,
          title: "My notebook",
          description: "My first notebook"
          userId: 1,
          notes: [3, 8, 19]
          }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw"    
      }
    },
    notes: {
        1: {
           id: 1, 
           userId: 11,
           title: "Today's note"
           body:  "the body of my note"
           notebookId: 3
           tags: [2]

        }
    }
  },
  tags: {
    2: {
        id: 2 
        title: 'tag'
        color: [101, 99, 210]
        userId: 11
        notes: [12, 99, 122] 
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    message: ["You must save a note to a Notebook"],
  },
  session: { currentUserId: 11 }
}
```