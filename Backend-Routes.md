## HTML

* ```GET /```


## API Endpoints
### ```users```

* ```POST /api/users```

### ```Sessions```

* ```POST /api/sessions``` login
* ```DELETE /api/sessions``` logout 

### ```Notes```

* ```POST /notes/.id``` -- creates new note
* ```PATCH /notes/.id``` -- updates note
* ```DELETE /notes/.id``` -- Deletes notes

### ```Tags```

* ```GET /tags/``` -- returns tag index 
* ```GET /tags/:id``` -- returns notesIndex for a particular tag 
* ```POST /tags/:tagId``` -- Creates new tag
* ```DELETE /tags/:tagId``` -- Deletes tags

### ```Notebooks```

* ```GET /notebooks/``` -- returns index of Notebooks for a particular user 
* ```GET /notebooks/.id``` -- returns notebook with noteIndex 
* ```POST /notebooks/.id``` -- creates new notebook
* ```PATCH /notebooks/.id``` -- updates notebook
* ```DELETE /notebooks/.id``` -- Deletes notebook

