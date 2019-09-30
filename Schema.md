# Database Schema **(** Instagram **)** 

## **users**

| Column name        | Data type	| Details                   |
| ------------------ | ---------- | ------------------------- |
| `id`	             | integer    | not null, primary key     |
| `username`	       | string	    | not null, indexed, unique |
| `email`	           | string	    | not null, indexed, unique |
| `password_digest`  | string	    | not null                  | 
| `session_token`    | string     | not null, indexed, unique |
| `created_at`	     | datetime	  | not null                  |
| `updated_at`	     | datetime	  | not null                  |


>* index on username, unique: true
>* index on email, unique: true
>* index on session_token, unique: true

<br/>
 
## **posts**

| Column Name      | Data type	| Details                   |
| ---------------- | ---------- | ------------------------- |
| `id	`            | integer    | not null, primary key     |
| `body`           | string	    | not null, indexed, unique |
| `author_id`      | string	    | not null, indexed, unique |
| `created_at`	   | datetime	  | not null                  |
| `updated_at`	   | datetime	  | not null                  |

>* author_id references users
>* index on author_id

<br/>

## **likes**

| Column Name      | Data type	| Details                        |
| ---------------- | ---------- | ------------------------------ |
| `id`	           | integer    | not null, primary key          |
| `user_id`        | integer	  | not null, indexed, foreign key |
| `post_id`        | integer	  | not null, indexed, foreign kye |
| `created_at`	   | datetime	  | not null                       |
| `updated_at`	   | datetime	  | not null                       |

>* user_id references users
>* post_id references chirps
>* index on [:post_id, :user_id], unique: true

<br/>

## **Messages**

| Column Name      | Data type	| Details                          |
| ---------------- | ---------- | -------------------------------- |
| `id`	           | integer    | not null, primary key            |
| `follower_id`    | integer	  | not null, indexed, foreign key   |
| `created_at`	   | datetime	  | not null                         |
| `updated_at`	   | datetime	  | not null                         |

>* follower_id references users
>* follower_id references posts
>* index on [:follower_id, :user_id], unique: true

<br/>

## **Following**

| Column Name      | Data type	| Details                          |
| ---------------- | ---------- | -------------------------------- |
| `user_id`	       | integer	  | not null, indexed, foreign key   |
| `post_id`        | integer    | not null, indexed, foreign key   |
| `hashtag`        | string     | not null, indexed                |
| `created_at`	   | datetime	  | not null                         |
| `updated_at`	   | datetime	  | not null                         |

>* user_id references posts
>* index on [:post_id, :user_id], unique: true

<br/>

## **Followed**

| Column Name      | Data type	| Details                          |
| ---------------- | ---------- | -------------------------------- |
| `follower_id`	   | integer	  | not null, indexed, foreign key   |
| `time`           | datetime   | not null                         |
| `created_at`	   | datetime	  | not null                         |
| `updated_at`	   | datetime	  | not null                         |

>* index on :follower_id, unique: true
****