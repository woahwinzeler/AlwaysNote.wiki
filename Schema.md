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

## `todos`

