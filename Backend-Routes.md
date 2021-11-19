## HTML

* ```GET /````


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

* ```POST /tags/.id``` -- creates new note
* ```PATCH /tags/.id``` -- updates note
* ```DELETE /tags/.id``` -- Deletes notes

### ```Notebooks```

* ```GET /notebooks/``` -- returns index of Notebooks 
* ```GET /notebooks/.id``` -- returns notebook with noteIndex 
* ```POST /notebooks/.id``` -- creates new notebook
* ```PATCH /notebooks/.id``` -- updates notebook
* ```DELETE /notebooks/.id``` -- Deletes notebook

