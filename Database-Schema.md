## `users`
| **column name**     | **datatype**| **details**|
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `session_token`   | integer  | not null, indexed, unique |
| `password_digest` | string   | not null                  |
| `username`        | string   | not null, indexed, unique |
| `email_address`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

## `videos`
| **column name**     | **datatype**| **details**|
|-----------------|----------|---------------------------|
| `id`          | integer  | not null, primary key          |
| `title`       | string   | not null, indexed              |
| `description` | string   | not null                       |
| `uploader_id` | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

## `comments`
| **column name**       | **datatype**| **details**|
|-------------------|----------|-----------------------|
| `id`                | integer  | not null, primary key |
| `body`              | string   | not null              |
| `commenter_id`      | integer  | not null, foreign key |
| `video_id`          | integer  | not null, foreign key |
| `parent_comment_id` | integer  | not null, foreign key |
| `created_at`        | datetime | not null              |
| `updated_at`        | datetime | not null              |

## `likes`
| **column name** | **datatype**| **details**|
|-------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `liker_id`    | integer  | not null, foreign key |
| `video_id`    | integer  | not null, foreign key |
| `like_type`  | string   | not null, foreign key |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

## `subscriptions`
| **column name**   | **datatype**| **details**|
|---------------|----------|-----------------------|
| `id`            | integer  | not null, primary key |
| `subscriber_id` | integer  | not null, foreign key |
| `subscribee_id` | integer  | not null, foreign key |
| `created_at`    | datetime | not null              |
| `updated_at`    | datetime | not null              |