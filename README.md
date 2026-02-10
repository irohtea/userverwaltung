# User Management Web Application

## Overview

This project is a simple **user management web application** built with **Symfony (PHP)**.  
It was created as part of a technical assignment for an Ausbildung position in software development.

The application provides authentication, role-based access control, and basic CRUD functionality for user administration.

---

## Features

### Authentication

- User login / logout
- Secure password hashing
- Session-based authentication

### Role-Based Access

- `ROLE_USER` – regular user
- `ROLE_ADMIN` – administrator access
- Admin-only user management panel

### User Administration (Admin Only)

- List all users
- Create new users
- Edit username, password and role
- Delete users

---

## Security

The application includes basic security best practices:

- Password hashing using Symfony Security component
- SQL Injection prevention via Doctrine ORM (prepared statements)
- XSS protection via Twig auto-escaping
- CSRF protection in forms

---

## Tech Stack

- PHP 8.x
- Symfony Framework
- MariaDB / MySQL
- Doctrine ORM
- Twig templating engine
- Bootstrap (CDN)

---

## Installation

### 1. Clone the project

```bash
git clone <repository-url>
cd project-folder

```

### 2. Install dependencies

```bash
composer install

```

### 3. Configure environment

Edit the .env file:

DATABASE_URL="mysql://user:[actual-password]@127.0.0.1:3306/userverwaltung"

For local development, you can use .env.local instead

### 4. Database setup

Create database:

```bash
php bin/console doctrine:database:create
```

run migrations

```bash
php bin/console doctrine:migrations:migrate
```

Alternatively, import SQL dump.

### 5. Run the application

```bash
symfony serve
```

Open in browser: http://127.0.0.1:8000

### Default Test Users

username: admin
password: admin123

username: user1
password: user123

### Notes

I generated some parts of code using AI.

All functionality was implemented and verified manually.
