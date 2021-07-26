[Database Schema](https://dbdiagram.io/d/60ff15b728da596eb54e2cac)

## Users
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|username       |string   |not null, unique     |
|email          |string   |not null, unique     |
|hashed_password|string   |not null             |
|profile_img    |string   |not null             |
|created_at     |datetime |not null             |
|updated_at     |datetime |not null             |

## Drawings
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|title          |string   |not null             |
|path           |string   |not null             |
|userId         |string   |not null, foreign key|
|created_at     |datetime |not null             |
|updated_at     |datetime |not null             |

## Favorites
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|userId         |string   |not null, foreign key|
|drawingId      |string   |not null, foreign key|
|created_at     |datetime |not null             |
|updated_at     |datetime |not null             |

## SharedDrawings
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|userId         |string   |not null, foreign key|
|drawingId      |string   |not null, foreign key|
|created_at     |datetime |not null             |
|updated_at     |datetime |not null             |

## Viewers
|column name    |data type|details              |
|---------------|---------|---------------------|
|id             |integer  |not null, primary key|
|userId         |string   |not null, foreign key|
|sharedDrawingId|string   |not null, foreign key|
