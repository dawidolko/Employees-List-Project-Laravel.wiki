# Deployment

## The public demo

[employees.dawidolko.pl](https://employees.dawidolko.pl) runs from the folder [`deploy/`](https://github.com/dawidolko/Employees-List-Project-Laravel/tree/main/deploy): one container of at most 160 MB with nginx, PHP-FPM and one SQLite file. The file is built from `EmployeesSeeder.php` at every start: 3000 made-up employees instead of the sample database. No page writes to it, so nothing has to be reset or backed up. `release.sh` builds a commit, starts it, checks two pages and goes back when they do not answer. The steps are in [`deploy/README.md`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/deploy/README.md).

A PDF file holds up to 100 employees there and a visitor can make 10 exports a minute.

There is no CI workflow in the repository.

## Local Docker stack

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/.tools/docker/docker-compose.yml) (project name `employeeslist-project`):

| Service | Image | Host port | Notes |
| --- | --- | --- | --- |
| `mysql` | mysql:8.0 | 3307 | mounts `database/` as init scripts, `max_allowed_packet=256M` |
| `app` | built from `.tools/docker/Dockerfile` | 8000 | mounts `backend/` |
| `phpmyadmin` | phpmyadmin/phpmyadmin:latest | 8080 | `platform: linux/amd64` |

The app container waits 15 seconds, runs `composer install --no-dev`, creates `.env` from `.env.example` if missing, generates a key, rewrites the `DB_*` lines in `.env` to point at the `mysql` service, fixes permissions, runs `php artisan migrate --force` and starts Supervisor. Database credentials for the stack are set in the compose file. More in [`.tools/docker/README.md`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/.tools/docker/README.md) and [`ARCHITECTURE.md`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/.tools/docker/ARCHITECTURE.md).

## Environment variables

From [`backend/.env.example`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/backend/.env.example) (standard Laravel set):

| Name | Purpose |
| --- | --- |
| `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_TIMEZONE` | Application basics |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE`, `APP_FAKER_LOCALE` | Language (default `en`) |
| `APP_MAINTENANCE_DRIVER`, `APP_MAINTENANCE_STORE` | Maintenance mode |
| `BCRYPT_ROUNDS` | Password hashing cost |
| `LOG_CHANNEL`, `LOG_STACK`, `LOG_DEPRECATIONS_CHANNEL`, `LOG_LEVEL` | Logging |
| `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | MySQL connection (database `employees`) |
| `SESSION_DRIVER`, `SESSION_LIFETIME`, `SESSION_ENCRYPT`, `SESSION_PATH`, `SESSION_DOMAIN` | Sessions (default `file`) |
| `CACHE_STORE`, `CACHE_PREFIX` | Cache |
| `BROADCAST_CONNECTION`, `FILESYSTEM_DISK`, `QUEUE_CONNECTION` | Laravel drivers |
| `MEMCACHED_HOST`, `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PASSWORD`, `REDIS_PORT` | Optional cache backends |
| `MAIL_*` | Mail (unused by the app) |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_BUCKET`, `AWS_USE_PATH_STYLE_ENDPOINT` | Optional S3 storage |
| `VITE_APP_NAME` | App name exposed to Vite |
| `EXPORT_PDF_ROWS`, `EXPORT_PDF_MEMORY`, `EXPORTS_PER_MINUTE` | Limits of the exports (1000, 4096M, 20) |
| `DEMO_MODE`, `DEMO_INDEX` | The public demo |
