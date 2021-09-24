## `users`
| **column name**     | **datatype**| **details**|
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `session_token`   | integer  | not null, indexed, unique |
| `password_digest` | string   | not null                  |
| `username`        | string   | not null, indexed, unique |
| `email`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |
* `session_token` - indexed to determine current user
* `username` - users will often login and be searched by username
* `email` - users will often login by email

## `videos`
| **column name**     | **datatype**| **details**|
|-----------------|----------|---------------------------|
| `id`          | integer  | not null, primary key          |
| `title`       | string   | not null, indexed              |
| `description` | string   | not null                       |
| `uploader_id` | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |
* `title` - videos will be searched mostly by title
* `uploader_id` - videos will be sorted by uploaders when users look at a channel's feed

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
* `commenter_id` - links user primary key to comment
* `video_id` - links video primary key to comment
* `parent_comment_id` - links a parent comment's primary key to comment

## `likes`
| **column name** | **datatype**| **details**|
|-------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `liker_id`    | integer  | not null, foreign key |
| `video_id`    | integer  | not null, foreign key |
| `like_type`  | string   | not null               |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |
* `liker_id - links user to like
* `video_id` - links video to like
* `like_type` - describes whether a like is a like or dislike

## `subscriptions`
| **column name**   | **datatype**| **details**|
|---------------|----------|-----------------------|
| `id`            | integer  | not null, primary key |
| `subscriber_id` | integer  | not null, foreign key |
| `subscribee_id` | integer  | not null, foreign key |
| `created_at`    | datetime | not null              |
| `updated_at`    | datetime | not null              |
* `subscriber_id` - links the user that is subscribing to a channel
* `subscribee_id` - links the channel that is subscribed by a user