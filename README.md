# University Chatbot

A question-and-answer chatbot built for the University of Agriculture, Makurdi.

## Features

- Chat window that finds a stored reply for each question
- Admin login and page for adding questions and replies

## Built with

- PHP
- MySQL (MySQLi)
- jQuery

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/chatbot_system.git
   ```
3. Create a MySQL database named `chatbot` and import `sql/chatbot.sql` (for example in phpMyAdmin).
4. Set your database host, user and password in `classes/db/db.php`.
5. Start Apache and MySQL, then open `http://localhost/chatbot_system/`.

## Database tables

`bot`

## Project structure

| Folder | Contents |
| --- | --- |
| `api/` | API file |
| `classes/` | Database, CRUD and login classes |
| `js/` | JavaScript files |
| `library/` | Helper functions |
| `sql/` | Database file |
