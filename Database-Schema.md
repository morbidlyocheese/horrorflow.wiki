## Database Schema

Schema for PostgreSQL using Sequelize ORM.

### Users
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, indexed, unique
email | string | not null, indexed, unique
hashedPassword | string | not null
birthdate | date | not null
fullName | string | not null
gender | string | not null
createdAt | datetime | not null
updatedAt | datetime | not null