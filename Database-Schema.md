# `Users`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
username       | string          | not null, unique
email          | string          | not null, unique, indexed
hashedPassword | binary string   | not null
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* Indexed on `email`

# `Games`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
name           | string          | not null
createdAt      | date/time       | not null
updatedAt      | date/time       | not null

# `Comments`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
content        | text            | not null
userId         | integer         | not null, foreign key
gameId         | integer         | not null, indexed, foreign key
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* `userId` references `Users` table
* `gameId` references `Games` table
* Indexed on `gameId`

# `Likes`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
userId         | integer         | not null, indexed, foreign key
commentId      | integer         | not null, indexed, foreign key
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* `userId` references `Users` table
* `commentId` references `Comments` table
* Uniquely Indexed on `[userId, commentId]`

# `Votes`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
userId         | integer         | not null, indexed, foreign key
gameId         | integer         | not null, indexed, foreign key
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* `userId` references `Users` table
* `gameId` references `Games` table
* Uniquely Indexed on `[userId, gameId]`