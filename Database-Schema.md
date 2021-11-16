# [Image of Schema](https://github.com/NJSim/capstone/blob/main/github_files/Gamestagram%20DB%20Schema.pdf)

## `users`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| email          | string      | 
| username       | string      | not null,  unique
| hashedPassword | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

## `posts`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| user_id        | integer     | not null
| caption        | text        | 
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

## `likes`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| user_id        | integer     | not null
| post_id        | integer     | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

## `Users`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| username       | string      | not null,  unique
| email          | string      | 
| hashedPassword | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

## `Users`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| username       | string      | not null,  unique
| email          | string      | 
| hashedPassword | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

## `Users`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| username       | string      | not null,  unique
| email          | string      | 
| hashedPassword | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null

