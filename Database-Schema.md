## User

| Column Name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| username       | string        | not null, unique      |
| firstname     | string        | not null              |
| lastname      | string        | not null              |
| email          | string        | not null, unique      |
| profile_pic    | string        |                       |
| hashed_password| string.binary | not null              |

## Task

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| user_id        | int           | not null, foreign key |
| category       | strin         | not null              |
| name           | string        | not null              |
| description    | text          | not null              |
| price          | int           | not null              |
| category       | string        | not null              |
| pictures       | string        | not null              |

## Appointments

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| user_id        | int           | not null, foreign key |
| task_id        | int           | not null, foreign key |
| date           | datetime      | not null              |
| time           | datetime      | not null              |

## Ratings

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| user_id        | int           | not null, foreign key |
| task_id        | int           | not null, foreign key |
| rating         | int           | not null              |
| comment        | text          | not null              |
