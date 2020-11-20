# Database Schema
---
Schema for PostgreSQL using Sequelize ORM.

Relations:
---
- Users have many questions
- Users have many answers
- Questions have many answers
- Questions have one User
- Question has rating (Upvote/downvote)
- Answers have one User
- Answers have one question
- Answers have rating (Upvote/downvote)

The database diagram was made using [Quickdatabasediagrams.com](https://app.quickdatabasediagrams.com/)

![diagram](./resources/diagram.png)

Users
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, unique
email | string | not null, unique
createdAt | datetime | not null
updatedAt | datetime | not null

Questions
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
question | text | not null
userId | integer | not null, fk User.id
rating | integer |
createdAt | datetime | not null
updatedAt | datetime | not null

Answers
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
answer | text | not null
questionId | integer | not null, fk Question.id
userId | integer | not null, fk User.id
rating | integer |
createdAt | datetime | not null
updatedAt | datetime | not null