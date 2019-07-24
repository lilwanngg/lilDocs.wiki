## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| **`id`**         | integer   | not null, primary key     |
| **`email`**          | string    | not null, indexed, unique |
| **`password_digest`** | string    | not null                  |
| **`session_token`**   | string    | not null, indexed, unique |
| **`created_at`**      | datetime  | not null                  |
| **`updated_at`**      | datetime  | not null                  |


* indexed on `email` and `session_token`

***

## Comments
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| **`id`**          | integer   | not null, primary key          |
| **`comment`**     | text    | not null, indexed              |
| **`start_index`**     | integer    | not null              |
| **`end_index`**     | integer    | not null              |
| **`user_id`**     | integer   | not null, indexed, foreign key |
| **`parent_id`**   | integer   | indexed, foreign key |
| **`doc_id`**      | integer   | not null, indexed, foreign key |
| **`resolved`**   | boolean   |                                |
| **`created_at`**  | datetime  | not null                       |
| **`updated_at`**  | datetime  | not null                       |


* indexed on `comment`
* indexed on `user_id`, `parent_id`, & `doc_id` as foreign keys belonging to the respective ids
* only parent comment needs the boolean flag of resolved
* first comment of a chain will not have a `parent_id`

***

## Documents
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| **`id`**          | integer   | not null, primary key          |
| **`title`**       | string    | not null, indexed, default: Untitled              |
| **`content`**     | text      |                        |
| **`user_id`**     | integer   | not null, indexed, foreign key |
| **`created_at`**  | datetime  | not null                       |
| **`updated_at`**  | datetime  | not null                       |


* indexed on `user_id`, which is also a foreign key
* content may be null

***

## Edit Permissions
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| **`id`**          | integer   | not null, primary key          |
| **`doc_id`**       | integer    | not null, indexed, foreign key      |
| **`user_id`**     | integer   | not null, indexed, foreign key |
| **`created_at`**  | datetime  | not null                       |
| **`updated_at`**  | datetime  | not null                       |

* indexed on `doc_id` and `user_id` as foreign keys

***

## View Permissions
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| **`id`**          | integer   | not null, primary key          |
| **`doc_id`**       | integer    | not null, indexed, foreign key      |
| **`user_id`**     | integer   | not null, indexed, foreign key |
| **`created_at`**  | datetime  | not null                       |
| **`updated_at`**  | datetime  | not null                       |

* indexed on `doc_id` and `user_id` as foreign keys