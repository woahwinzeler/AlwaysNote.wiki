## `users`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
|  `username` | string   | not null, unique, indexed   |
|  `email` | string  |  not null, unique, indexed  |
| `password_digest`  | string  |  not null |
|   `session_token`| string  | not null, unique, indexed |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

* index on ```username, unique: true```
* index on ```session_token, unique: true```
* index on ```email, unique: true```
* ```has_many notebooks```
* ```has_many notes, through: notebook```
* ```has_many tags```
* ```has many notes, through: tags```


## `notes`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `notebook_id`  |  integer | not null, foriegn key, indexed  |
| `title` |  string | not null|
| `body` |  string |  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

* ```notebook_id``` references ```notebook```
* index on ```notebook_id``` 
* ```belongs_to notebook```
* ```has_and_belongs_to_many tags```

## `tags`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `name`  |  string | not null  |
| `color`  |  string | not null  |
| `user_id`  |  integer | not null, foriegn key  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

* 
* ```has_and_belongs_to_many notes```
* ```belongs_to users```

## `note_tags`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `tag_id`  | integer  | not null  |
| `note_id`  |  integer | not null  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

## `notebooks`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `author_id` |  integer | not null, forgein key |
| `title` |  string | not null|
| `description` |  string | not null  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

* ```author_id``` references ```user```
* ```has_one user```
* ```has_many notes```


