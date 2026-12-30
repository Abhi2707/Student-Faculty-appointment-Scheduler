# Faculty Availability Portal

PHP and MySQL portal where teachers set their status and students check who is available.

## Features

- Teachers sign in and set their status to Busy, Available or a custom message
- Students choose a teacher and see the current status

The portal shows availability only. It does not book appointments.

## Tech stack

PHP, MySQL, HTML and CSS

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP server.
2. Copy this folder into the web root as `faculty-portal` (for XAMPP, `htdocs/faculty-portal`).
3. Start Apache and open `http://localhost/faculty-portal/login.php`.
4. Create the database:

```sql
CREATE DATABASE teacher;
USE teacher;
CREATE TABLE login (
  Teacher_ID   INT PRIMARY KEY,
  Teacher_Name VARCHAR(100),
  PASSWORD     VARCHAR(100),
  data         VARCHAR(255)
);
```

The repository has no SQL file. This table is worked out from the queries in the code, so adjust the column types if you need to.

5. Update `connection.php` if your MySQL settings differ from the XAMPP defaults.

## Pages

| File | Purpose |
|---|---|
| `login.php` | Teacher login |
| `data.php` | Teacher status page |
| `view.php` | Student view with a fixed list of teachers |
| `indexx.php` | Student view with teachers from the database |
| `logout.php` | Ends the session |

## Known issues

- The form in `indexx.php` submits to `index.php`, which does not exist. Rename the file to `index.php` to use it.
- This is a learning project and is not safe to put online. Passwords are stored as plain text and user input goes directly into SQL queries.
