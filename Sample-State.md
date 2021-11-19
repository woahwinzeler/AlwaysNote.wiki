
```js
{
  entities: {
    Notebooks: {
      1: {
          id: 1,
          title: "My notebook",
          Description: "My first notebook"
          userId: 1,
          Notes: [3, 8, 19]
          }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",  
        tags: [1, 2]     
      }
    },
    notes: {
        1: {
           id: 1, 
           userId: 11,
           title: "Today's note"
           body:  "the body of my note"
           NotebookId: 3
           tags: [2]

        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    Note: ["You must save a note to a Notebook"],
  },
  session: { currentUserId: 11 }
}
```