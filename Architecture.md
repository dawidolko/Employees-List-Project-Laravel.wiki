# Architecture

A server-rendered Laravel application in `backend/` that reads an existing MySQL dataset from `database/`. The migrations add the framework tables (users, cache, jobs, personal access tokens) and, for a database without the dataset, the employee tables.

## Folder structure

```text
Employees-List-Project-Laravel/
├── backend/
│   ├── app/Http/Controllers/
│   │   ├── EmployeeController.php   # list, filters, record, PDF and CSV exports
│   │   ├── DepartmentController.php # comparison of the departments
│   │   └── AuthController.php       # Sanctum auth methods, all commented out
│   ├── app/Http/Middleware/DemoMode.php
│   ├── app/Support/                 # Directory (search, filters, sorting), Timeline, Scale, Asset
│   ├── app/Models/                  # Employee, Salary, Title, Department, DeptEmp, User
│   ├── resources/views/
│   │   ├── employees/               # index, show, export (list PDF), export_employee (record PDF)
│   │   └── layouts/
│   └── routes/web.php
├── database/                        # schema SQL, loader script, data dumps
├── deploy/                          # the public demo in one container
├── docs/                            # documentation, ERD, screenshots, Lighthouse
└── .tools/docker/                   # Dockerfile, compose, nginx, helper scripts
```

## Routes

| Route | Action |
| --- | --- |
| `GET /`, `GET /employees` | The directory: search, filters, sorting, pages |
| `GET /departments` | Comparison of the departments |
| `GET /employees/export/pdf` | PDF of the filtered list (A4 landscape, max 1,000 rows, `EXPORT_PDF_ROWS`) |
| `GET /employees/export/pdf/check` | JSON check: refuses with 400 when the filter matches more than 1,000 rows |
| `GET /employees/export/csv` | CSV of the filtered list |
| `GET /employees/{emp_no}` | One employee |
| `GET /employees/{emp_no}/export/pdf` | PDF of one employee (A4 portrait) |

## Models and "current" rows

The dataset stores history with `from_date` / `to_date`. A current row has `to_date = '9999-01-01'`. The `Employee` model exposes `deptEmps`, `titles`, `salaries` and the current variants `currentDeptEmp`, `currentDepartment`, `currentTitle`, `currentSalary`. Filters by department, position and pay use the last known value, so people who have left are found where they worked. `App\Support\Directory` builds one query for the list, the counts beside the filters and the exports. Exports are limited to 20 a minute for one visitor (`EXPORTS_PER_MINUTE`).

```mermaid
erDiagram
    EMPLOYEES ||--o{ SALARIES : "paid (history)"
    EMPLOYEES ||--o{ TITLES : "titled (history)"
    EMPLOYEES ||--o{ DEPT_EMP : "works in"
    DEPARTMENTS ||--o{ DEPT_EMP : has
    EMPLOYEES ||--o{ DEPT_MANAGER : manages
    DEPARTMENTS ||--o{ DEPT_MANAGER : "managed by"
```

![Entity relationship diagram of the six tables of the employees database](https://raw.githubusercontent.com/dawidolko/Employees-List-Project-Laravel/main/docs/ERD.png)

## Request flow

```mermaid
flowchart LR
    U[Filter form] --> C[EmployeeController]
    C --> Q[Query of App\Support\Directory]
    Q --> DB[(MySQL employees)]
    Q -->|pages| V[Blade list]
    Q -->|same filters| P[dompdf PDF]
    Q -->|same filters| S[CSV download]
```
