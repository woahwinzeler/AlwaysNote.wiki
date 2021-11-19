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
| `title` |  string | not null|
| `body` |  string |  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

## `tags`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `name`  |  string | not null  |
| `color`  |  string | not null  |

## `note_tags`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `tag_id`  | integer  | not null  |
| `note_id`  |  integer | not null  |

## `Notebooks`

|column name   |   data type	|  details |
|---|---|---|
| `id`  | integer  |  not null, primary key |
| `user_id` |  integer | not null, forgein key |
| `title` |  string | not null|
| `description` |  string | not null  |
|  `updated_at` | datetime  |  not null |
|  `created_at` | datetime  |  not null |

