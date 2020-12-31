# Users
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null |
| country_code | integer | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

- Sequelize hasMany Questions association
- Sequelize hasMany Answers association

# Questions
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| title | string | not null | 
| content | text | not null |
| userId | integer | not null, foreign key |
| continent_name | string | not null |

- userId references Users table
- Sequelize belongsTo Users association
- Sequelize hasMany Answers association

# Answers
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| content | text | not null, text |
| questionId | integer | not null, foreign key |
| userId | integer | not null, foreign key |
| continent_name | string | not null |

- questionId references Questions table
- userId references Users table
- Sequelize belongsTo Questions association
- Sequelize belongsTo Users association

# Votes
| column name | data type | details |
|-------------|------------|--------|
| userId | integer | foreign key, indexed unique(together but not individually) |
| answerId | integer | foreign key, indexed unique(together but not individually) |
| upvotes | integer | not null, default 0 |
| downvotes | integer | not null, default 0 |

- userId references Users table
- answerId references Answers table
- Sequelize belongsTo Answers association
- Sequelize belongsTo Users association

> unique index on `[userId, answerId]` will only not allow an upvote/downvote by
the same user more than once.

