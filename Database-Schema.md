## User

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| username       | string        | not null, unique      |
| firstName      | string        | not null              |
| lastName       | string        | not null              |
| email          | string        | not null, unique      |
| profilePic     | string        |                       |
| hashedPassword | string.binary | not null              |

## Task

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| userId         | int           | not null, foreign key |
| name           | string        | not null              |
| description    | text          | not null              |
| price          | int           | not null              |
| category       | string        | not null              |
| pictures       | string        |                       |

## Appointments

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| userId         | int           | not null, foreign key |
| taskId         | int           | not null, foreign key |
| date           | datetime      | not null              |
| time           | datetime      | not null              |

## Ratings

| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |
| userId         | int           | not null, foreign key |
| rating         | int           | not null              |
| comment        | text          | not null              |
