# Employee Directory

![Employee Directory: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Employees-List-Project-Laravel/images/banner.jpg)

Employee Directory is a Laravel and Blade interface for the public [MySQL Employees Sample Database](https://github.com/datacharmer/test_db): six tables, about 300,000 employees and their salary, title and department history. It lists employees with pagination, filters the list by department, gender, salary range and current or former employment, and opens a single employee's record with titles, departments and salary history.

PDF and CSV exports are built from the same filtered query as the list on screen.

**Video demo:** [YouTube walkthrough](https://youtu.be/IrXowM1RJ0U?si=BhE7ExEXMQ9pChby)

## Features

- Paginated employee list (15 rows per page)
- Filters that combine: department, gender, minimum and maximum current salary, current or former employee
- Employee record with current and past departments, titles and salaries
- PDF export of the filtered list (up to 1,000 rows) with a pre-check endpoint, and CSV export
- PDF export of a single employee
- Lighthouse reports for desktop and mobile in [`docs/lighthouse`](https://github.com/dawidolko/Employees-List-Project-Laravel/tree/main/docs/lighthouse)
- An accessibility panel on every page (text size, contrast, font, motion)

![Employee directory with the filters, the export buttons and the paginated table](https://raw.githubusercontent.com/dawidolko/Employees-List-Project-Laravel/main/docs/img/GUI2.png)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), Blade views |
| PDF | barryvdh/laravel-dompdf ^3.1 |
| Other | laravel/sanctum ^4.0, laravel/tinker |
| Asset build | Vite 5, laravel-vite-plugin |
| Database | MySQL 8 with the Employees sample database |
| Local stack | Docker Compose (app, MySQL 8.0, phpMyAdmin) |

## Data

The sample dataset is included in [`database/`](https://github.com/dawidolko/Employees-List-Project-Laravel/tree/main/database) (schema SQL, a loader script and the data dumps), so it does not have to be downloaded separately. The ERD is in [`docs/ERD.png`](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/docs/ERD.png).

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT, see [LICENSE](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/LICENSE).
