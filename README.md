# Library Loans — Laravel REST API

A Laravel REST API for managing book loans in a library: record who borrowed which book, track due dates, and mark books as returned.

## Features
- Full CRUD on loans with `apiResource` routes
- Dedicated endpoint to mark a loan as returned
- Request validation (required fields, valid email, dates, allowed statuses)
- Loan status: `active`, `returned` or `overdue`
- Consistent JSON responses with `data`, `message` and a `404` when a loan doesn't exist

## Technologies
- Laravel 12
- PHP 8.4
- MySQL 8
- Docker

## Data model — `loans`
| Field | Type |
|---|---|
| `borrower_name` | string |
| `borrower_email` | string |
| `book_title` | string |
| `borrowed_at` | date (optional) |
| `due_date` | date (optional) |
| `returned` | boolean (default `false`) |
| `status` | `active` / `returned` / `overdue` (default `active`) |

## Endpoints

| Method | URL | Description |
|---|---|---|
| GET | `/api/loans` | List all loans |
| POST | `/api/loans` | Create a loan |
| GET | `/api/loans/{id}` | Show a loan |
| PUT | `/api/loans/{id}` | Update a loan |
| PATCH | `/api/loans/{id}/return` | Mark as returned |
| DELETE | `/api/loans/{id}` | Delete a loan |

## Files in this repository
This repository contains the key files of the exercise, to place in a Laravel project:

| File | Goes in |
|---|---|
| `LoanController.php` | `app/Http/Controllers/` |
| `Loan.php` | `app/Models/` |
| `2026_03_11_100727_create_loans_table.php` | `database/migrations/` |
| `api.php` | `routes/` |

Then run `php artisan migrate` and test the endpoints with Postman.

## Author
**Ahmed Ahrabar** — [@ahmedahrabar-hub](https://github.com/ahmedahrabar-hub) · Computer Science & AI Engineering Department
