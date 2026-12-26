# Getting Started

## Option A: Docker

```bash
git clone https://github.com/dawidolko/Employees-List-Project-Laravel.git
cd Employees-List-Project-Laravel/.tools/docker
docker compose up -d --build
```

On the first start MySQL imports the dataset from `database/` (mounted as `/docker-entrypoint-initdb.d`), which takes a few minutes. The app is on http://localhost:8000, phpMyAdmin on http://localhost:8080, MySQL on port 3307.

Helper scripts in `.tools/docker`: `manage.sh` / `manage.bat`, `reset-docker.sh` / `reset-docker.bat`, `diagnose-db.sh`. See [`QUICKSTART.md`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/.tools/docker/QUICKSTART.md) and the Docker [`FAQ.md`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/.tools/docker/FAQ.md).

## Option B: local PHP and MySQL

Prerequisites: PHP 8.2 or newer (`"php": "^8.2"`) with Composer, MySQL 8 or MariaDB.

### 1. Load the dataset

From the repository root, create the schema, then load the dumps in this order:

```bash
cd database
mysql -u root -p < 001-employees-complete.sql
for f in load_departments load_employees load_dept_emp load_dept_manager load_titles load_salaries1 load_salaries2 load_salaries3; do
  mysql -u root -p employees < $f.dump
done
```

This is what `002-load-employees.sh` does inside the Docker MySQL container. Alternatively import `employees.sql` from a checkout of [datacharmer/test_db](https://github.com/datacharmer/test_db), as the README describes.

### 2. Install and run the app

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate        # Laravel's own tables (users, cache, jobs, tokens)
php artisan serve          # http://127.0.0.1:8000
```

`.env.example` expects `DB_DATABASE=employees` on `127.0.0.1:3306`; set your credentials.

### Start scripts

`backend/start.sh` copies `.env.example` to `.env`, runs `composer install`, `composer require laravel/sanctum`, `composer require barryvdh/laravel-dompdf`, `php artisan key:generate`, `storage:link` and `php artisan serve`. `backend/start.bat` does the same on Windows but publishes the dompdf config instead of requiring it, and also runs `php artisan migrate`. Neither loads the dataset.

## Without MySQL

A small set of 3000 made-up employees runs on SQLite. In `backend/.env` set `DB_CONNECTION=sqlite` and `DB_DATABASE` to the full path of an empty file, then:

```bash
php artisan migrate --seed
php artisan serve
```

The style sheet and the script are plain files, so there is no front-end build.

## Tests

```bash
cd backend
php artisan test
```

The tests cover the list, the filters, the page of a person, the exports and the rules of the demo.
