# [Image of Schema](https://github.com/NJSim/capstone/blob/main/github_files/Gamestagram%20DB%20Schema.pdf)

## `Users`
| Column Name    | Data Type   | Details                  |
| -------------- | ----------- | ------------------------
| id             | integer     | not null, primary key
| username       | string      | not null,  unique
| email          | string      | 
| hashedPassword | string      | not null
| createdAt      | timestamp   | not null
| updatedAt      | timestamp   | not null