# Task Management API

A RESTful API built with Laravel 11 for managing tasks, user profiles, categories, and favorites.

## Project Overview

An individual backend project developed to practice RESTful API development, database relationships, authentication, and request validation.

## Technologies

- PHP 8.2+
- Laravel 11
- MySQL
- Laravel Sanctum
- Eloquent ORM
- Composer

## Features

- User registration, login, and logout.
- Token-based authentication using Laravel Sanctum.
- Task creation, retrieval, updating, and deletion.
- Task sorting by priority.
- Task categories and favorites.
- User profile management.
- Role-based middleware.
- Form Request validation.
- Exception handling and JSON responses.

## Installation

1. Clone the repository:

   `git clone https://github.com/osama-osoo/Task-Manager-Laravel-API.git`

2. Navigate to the project directory:

   `cd Task-Manager-Laravel-API`

3. Install dependencies:

   `composer install`

4. Create the environment file:

   `cp .env.example .env`

5. Generate the application key:

   `php artisan key:generate`

6. Configure your MySQL database in the `.env` file.

7. Run database migrations:

   `php artisan migrate`

8. Start the development server:

   `php artisan serve`

## Authentication

Protected API endpoints require a Bearer token generated through the
