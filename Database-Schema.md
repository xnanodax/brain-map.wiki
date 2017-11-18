### `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| img_url         | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### `decks`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| title        | string    | not null, indexed              |
| author_id    | integer   | not null, indexed, foreign key |
| tag_ids      | integer   | not null, indexed, foreign key | //this will be an array of tag ids
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

* `author_id` references `users`
* `tag_id` references `tag`

### `cards`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| keyword     | string    | not null                       |
| body        | text      | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| deck_id     | integer   | not null, indexed, foreign key |
| user_rating | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `author_id` references `users`
* `deck_id` references `tag`

### `tags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
