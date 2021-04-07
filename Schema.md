This project uses **postgresql** on the back-end.

## Basic features:

### `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `full_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true

### `channels`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `description` | string    |                       |
| `is_private`  | boolean   | not null              |
| `is_direct`   | boolean   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

### `messages`
| column name   | data type | details                         |
|---------------|-----------|---------------------------------|
| `id`          | integer   | not null, primary key           |
| `content`     | string    | not null                        |
| `author_id`   | integer   | foreign key (not null, indexed) |
| `channel_id`  | integer   | foreign key (not null, indexed) |
| `created_at`  | datetime  | not null                        |
| `updated_at`  | datetime  | not null                        |
| `updated_at`  | datetime  | not null                        |

* index on `author_id`
* `author_id` references `users`
* index on `channel_id`
* `channel_id` references `channels`

### `channel_members`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| member_id   | integer   | foreign key (not null, indexed)|
| channel_id  | integer   | foreign key (not null, indexed)|

* supports the many-to-many relationship between `users` and `channels`
* index on `member_id`
* `member_id` references `users`
* index on `channel_id`
* `channel_id` references `channels`

## Bonus features:

### `replies`
| column name       | data type | details                         |
|-------------------|-----------|---------------------------------|
| `id`              | integer   | not null, primary key           |
| `content`         | string    | not null                        |
| `author_id`       | integer   | foreign key (not null, indexed) |
| `message_id`      | integer   | foreign key (not null, indexed) |
| `parent_reply_id` | integer   | foreign key (not null, indexed) |
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

* index on `author_id`
* `author_id` references `users`
* index on `message_id`
* `message_id` references `messages`
* index on `parent_reply_id`
* `parent_reply_id` references `replies`

### `workspaces`
| column name   | data type | details                         |
|---------------|-----------|---------------------------------|
| `id`          | integer   | not null, primary key           |
| `name`        | string    | not null                        |
| `owner_id`    | integer   | foreign key (not null, indexed) |
| `created_at`  | datetime  | not null                        |
| `updated_at`  | datetime  | not null                        |

* index on `owner_id`
* `owner_id` references `users`
* would require `messages` to have a new foreign key, `workspaces_id`