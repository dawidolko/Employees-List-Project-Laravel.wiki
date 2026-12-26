# Employee Directory

![Employee Directory: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Employees-List-Project-Laravel/images/banner.jpg)

Employee Directory is a Laravel application over the public [MySQL Employees Sample Database](https://github.com/datacharmer/test_db): six tables with about 300,000 employees and their salary, title and department history. The first page is the directory itself. Every person has a career line on one time axis, every filter says how many people it would leave, and the page of a person shows pay, positions and departments on one axis.

PDF and CSV exports are built from the same filtered query as the list on screen.

**Live demo:** [employees.dawidolko.pl](https://employees.dawidolko.pl), with 3000 made-up employees · **Version:** 2.0.0, see the [changelog](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/CHANGELOG.md) · **Video of version 1:** [YouTube walkthrough](https://youtu.be/IrXowM1RJ0U)

## Features

- Search by name or employee number while typing, sorting by five columns
- Filters by status, department, gender and pay with their counts, a histogram of the pay and chips that take a filter away; the address keeps them all
- Page of a person: pay, positions and departments over the years, the raise of every year, the place of the pay in the department, colleagues in the same position
- Page that compares the departments: head count over the years, range and median of the pay, commonest positions
- CSV export of the filtered list or of the ticked people, PDF export of up to 1,000 rows, PDF record of one person
- Light and dark theme; the pages also work without JavaScript
- Read-only: the application never changes the employee data
- An accessibility panel on every page (text size, contrast, font, motion)

![The directory with the search, the filters and a career line for every person](https://raw.githubusercontent.com/dawidolko/Employees-List-Project-Laravel/main/docs/img/directory.webp)

![The page of a person: pay over the years with positions and departments](https://raw.githubusercontent.com/dawidolko/Employees-List-Project-Laravel/main/docs/img/person.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), Blade views |
| PDF | barryvdh/laravel-dompdf ^3.1 |
| Other | laravel/sanctum ^4.0, laravel/tinker |
| Front end | CSS and JavaScript written by hand, no framework and no build |
| Database | MySQL 8 with the Employees sample database, or SQLite with made-up employees |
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
