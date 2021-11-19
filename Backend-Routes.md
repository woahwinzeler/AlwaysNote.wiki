## HTML

* ```GET /```


## API Endpoints
### ```users```

* ```POST /api/users```

### ```Sessions```

* ```POST /api/sessions``` login
* ```DELETE /api/sessions``` logout 

### ```Notes```

* ```POST /note/.id``` Creates new note
* ```PATCH /notes/.id``` Updates note
* ```DELETE /note/.id``` Deletes note

### ```Tags```

* ```GET /tags/``` Returns tag index 
* ```GET /tag/:id``` Returns notesIndex for a particular tag 
* ```POST /tag/:tagId``` Creates new tag
* ```DELETE /tag/:tagId``` Deletes tag

### ```Notebooks```

* ```GET /notebooks/``` Returns index of Notebooks for a particular user 
* ```GET /notebooks/.id``` Returns a Notebook with a notesIndex 
* ```POST /notebook/.id``` Creates new notebook
* ```PATCH /notebook/.id``` Updates a notebook
* ```DELETE /notebook/.id``` Deletes a notebook

