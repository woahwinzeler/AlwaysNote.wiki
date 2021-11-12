## `users`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
|  `username` | string   | not null, unique, indexed   |
|  `email` | string  |  not null, unique, indexed  |
| `password_digest`  | string  |  not null |
|   `session_token`| string  | not null, indexed, unique  |
|  `timestamps` | datetime  |  not null |

## `notes`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `user_id`  |  integer | not null, foriegn key  |
|  `title` | string  |  not null   |
|  `body` | string  |  not null   |
|  `timestamps` | datetime  |  not null |
|   |   |   |
|   |   |   |

## `todos`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `note_id`  |  integer | not null, foriegn key  |
| `due_date` | datetime  | not null  |
| `title` |  string | not null|
| `description` |  string | not null  |
|  `ToDoparent` | integer  | not null, self-referential foriegn key  |
|  `timestamps` | datetime  |  not null |
|   |   |   |

note: ToDoparent will have a default value of 0, meaning it is not nested under any other todos
