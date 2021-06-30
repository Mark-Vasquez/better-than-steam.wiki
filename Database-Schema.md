# `Users`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
username       | string          | not null, unique, indexed
email          | string          | not null, unique, indexed
hashedPassword | binary string   | not null
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* Index on `username`
* Index on `email`

# `Games`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
title          | string          | not null
description    | text            | not null
imageUrl       | string          | 
publisher      | string          | 
genre          | string          | 
snippet        | text            | 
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
* Index on `gameId`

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
* Unique Index on `[userId, commentId]`

# `Upvotes`
  column name  |    data type    | details
-------------- | --------------- | -------
id             | integer         | not null, primary key
userId         | integer         | not null, indexed, foreign key
gameId         | integer         | not null, indexed, foreign key
createdAt      | date/time       | not null
updatedAt      | date/time       | not null
* `userId` references `Users` table
* `gameId` references `Games` table
* Unique Index on `[userId, gameId]`