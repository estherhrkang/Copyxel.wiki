## [Database Schema](https://dbdiagram.io/d/60ff15b728da596eb54e2cac)

## Users
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|username       |string   |not null, unique     |
|email          |string   |not null, unique     |
|hashed_password|string   |not null             |
|profile_img    |string   |not null             |

## Drawings
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|title          |string   |not null             |
|rows           |string   |not null             |
|date_created   |datetime |not null             |

## Favorites
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|user_id        |string   |not null, foreign key|
|drawing_id     |string   |not null, foreign key|

## Users_drawings
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|user_id        |string   |not null, foreign key|
|drawing_id     |string   |not null, foreign key|

## Comments
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|content        |string   |not null             |
|user_id        |string   |not null, foreign key|
|drawing_id     |string   |not null, foreign key|
