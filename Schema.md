# Postgres Database Schema

## `users`
| column_name       | date type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |