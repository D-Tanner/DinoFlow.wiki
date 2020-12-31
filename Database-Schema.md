# Users
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|


# Questions
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| title | string | not null, string(255) | 
| content | text | not null, text(5000) |
| userId | integer | not null, foreign key | 


# Answers
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| content | text | not null, text(20000) |
| questionId | integer | not null, foreign key |
| userId | integer | not null, foreign key |

# Votes for Questions
| column name | data type | details |
|-------------|------------|--------|
| userId | integer | not null, foregin key, unique(together but not not individually) |
| answerId | integer | not null, foreign key, unique(together but not not individually) |
| upvotes | integer | not null, default 0 |
| downvotes | integer | not null, default 0 |

# Votes for Answers
| column name | data type | details |
|-------------|------------|--------|
| userId | integer | not null, foregin key, unique(together but not not individually) |
| answerId | integer | not null, foreign key, unique(together but not not individually) |
| upvotes | integer | not null, default 0 |
| downvotes | integer | not null, default 0 |