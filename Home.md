# Employees List Project Laravel

[![Build](https://img.shields.io/github/actions/workflow/status/dawidolko/Employees-List-Project-Laravel/Build.yml?label=build&logo=github)](https://github.com/dawidolko/Employees-List-Project-Laravel/actions)
[![License](https://img.shields.io/github/license/dawidolko/Employees-List-Project-Laravel)](https://github.com/dawidolko/Employees-List-Project-Laravel/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/dawidolko/Employees-List-Project-Laravel?style=social)](https://github.com/dawidolko/Employees-List-Project-Laravel/stargazers)

## Overview

A comprehensive employee management system built with Laravel framework, featuring staff directory, department organization, and personnel data management. This application provides a complete HR solution for tracking employee information, managing organizational structure, and maintaining workforce records.

### Key Features

- 👥 **Employee Directory** - Browse and search staff members
- 🏢 **Department Management** - Organize by teams and divisions
- 📊 **Employee Profiles** - Detailed personal and professional information
- 🔍 **Advanced Search** - Filter by department, role, or status
- 📝 **CRUD Operations** - Create, read, update, delete employees
- 📱 **Responsive Design** - Mobile-optimized interface
- 🔐 **Role-based Access** - Admin and HR permissions
- 📈 **Reports** - Generate employee statistics and lists

## Technology Stack

- **Laravel** - PHP framework
- **MySQL** - Database management
- **Blade** - Templating engine
- **JavaScript** - Frontend interactivity
- **CSS3** - Styling and layout
- **Bootstrap** - UI components
- **DataTables** - Advanced table features

## Project Structure

```
Employees-List-Project-Laravel/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Services/
├── resources/
│   ├── views/
│   ├── js/
│   └── css/
├── database/
├── routes/
└── README.md
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/dawidolko/Employees-List-Project-Laravel.git

# Navigate to project
cd Employees-List-Project-Laravel

# Install dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate

# Seed database
php artisan db:seed

# Start development server
php artisan serve
```

## Author

**Dawid Olko**
- GitHub: https://github.com/dawidolko

## License

This project is licensed under the MIT License - see the LICENSE file for details.