# FAQ

### Do I need to sign in?

No. The README mentions registration and sign-in, but `routes/web.php` has no auth routes or middleware, and the register, login and logout methods in `AuthController` (and the matching routes in `routes/api.php`) are commented out. Every page is public. Sanctum is installed but not used.

### Why is the PDF export refused?

The list PDF is limited to 1,000 rows. `/employees/export/pdf/check` returns HTTP 400 with a message when the current filters match more than that, and the export itself redirects back with an error. Narrow the filters, or use the CSV export, which has no such limit.

### PDF generation runs out of memory.

The export methods raise `memory_limit` to 4096M with `ini_set`. If your PHP setup does not allow that, large PDFs can still fail.

### Where does the data come from, and do I need test_db?

The repository already contains the schema (`database/001-employees-complete.sql`) and the data dumps (`load_*.dump`, about 170 MB in total). Docker imports them automatically. Without Docker, load them yourself (see [[Getting Started|Getting-Started]]) or import test_db as the README says.

### What does "current" mean for salary and department?

The row whose `to_date` is `9999-01-01`. The "current" and "former" status filter checks `dept_emp` for such a row.

### Why does `php artisan migrate` not create the employee tables?

The Laravel migrations only create framework tables (users, password resets, sessions, cache, jobs, personal access tokens). The six employee tables come from the SQL in `database/`.

### Which ports does Docker use?

App 8000, phpMyAdmin 8080, MySQL 3307 (so it does not clash with a local MySQL on 3306).

### The first Docker start is slow.

MySQL imports about 300,000 employees and 2.8 million salary rows on the first start. The app container also waits 15 seconds before installing dependencies. Follow progress with `docker compose logs -f`.

### Which Laravel version is it?

`composer.json` requires `laravel/framework ^12.0` and the lockfile resolves to 12.x. The README badge says Laravel 11.
