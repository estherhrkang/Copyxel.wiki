# [Database Schema](https://dbdiagram.io/d/60ff15b728da596eb54e2cac)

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
|line           |string   |not null             |
|public         |boolean  |not null             |
|created_at     |datetime |not null             |
|updated_at     |datetime |not null             |

## Favorites
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|user_id        |string   |not null, foreign key|
|drawing_id     |string   |not null, foreign key|

## Users_Drawings
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|user_id        |string   |not null, foreign key|
|drawing_id     |string   |not null, foreign key|

# Backend Routes

## Users
```GET /api/users```
- Returns the information for all users

```GET /api/users/:id```
- Returns the information for one user

## Sessions
```GET /api/auth```
- Returns the information for the logged in user

```POST /api/auth```
- Registers/log in a user

```DELETE /api/users/:id/session```
- Log out a user

## Drawings
GET /api/drawings
GET /api/drawings/:id
POST /api/drawings
DELETE /api/drawings/:id


