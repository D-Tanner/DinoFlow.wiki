# Users
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

# Votes for Questions
| column name | data type | details |
|-------------|------------|--------|
| userId | integer | not null, foreginKey, unique(together but not not individually) |
| questionId | integer | not null, foreignKey, unique(together but not not individually) |



# Questions
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| title | string | not null, string(255) | 
| content | text | not null, text(5000) |
| upvotes | integer | not null, (default 0) |
| downvotes | integer | not null, (default 0) |


# Answers
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| content | text | not null, text(20000) |
| upvotes | integer | not null, default 0 |
| downvotes | integer | not null, default 0 |
| questionId | integer | not null, foreign key |
