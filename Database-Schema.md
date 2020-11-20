# Database Schema
---
Schema for PostgreSQL using Sequelize ORM.

Users
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, unique
email | string | not null, unique
questionId | integer | fk Question.id
answerId | integer | not null, fk Answer.id
createdAt | datetime | not null
updatedAt | datetime | not null

Questions
---
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
question | text | not null
userId | integer | not null, fk User.id
answerId | integer | not null, fk Answer.id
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
createdAt | datetime | not null
updatedAt | datetime | not null