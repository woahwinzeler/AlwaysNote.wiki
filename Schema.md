## `users`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
|  `username` | string   | not null, unique, indexed   |
|  `email` | string  |  not null, unique, indexed  |
| `password_digest`  | string  |  not null |
|   `session_token`| string  | not null, indexed, unique  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

## `notes`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `user_id`  |  integer | not null, foriegn key  |
|  `title` | string  |  not null   |
|  `body` | string  |  not null   |
| `notebook_id`  |  integer | not null, foriegn key  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

## `Notebooks`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `user_id` |  integer | not null, forgein key |
| `title` |  string | not null|
| `description` |  string | not null  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

