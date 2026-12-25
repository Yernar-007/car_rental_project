# Car Rental System

A web application for renting cars, developed as a university team project using Python and Django.

The system allows users to explore available cars, view rental prices and book a car for a selected period.

## Project Overview

The main goal of this project is to create a simple and convenient car rental platform with a modern interface.

The project helps students practise backend development, database management, authentication and teamwork using Git and GitHub.

## Technologies Used

- Python 3.12
- Django 5.1
- SQLite
- HTML
- CSS
- Bootstrap
- Git and GitHub

## Main Features

- User registration and login
- Car catalog
- Car information and daily rental prices
- Car availability status
- Car categories
- Car filtering
- Car management (Create, Read, Update, Delete)
- Database management through Django Admin

## Car Categories

- Standard
- Lux
- Electric

## Database

The Car model contains the following fields:

- Brand
- Model
- Year
- Price per day
- Availability
- VIN number

Each car has a unique VIN number.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/myrzaulykbek/car-rental-system.git
cd car-rental-system
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

On macOS or Linux:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install django==5.1.7
```

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Run the project

```bash
python manage.py runserver
```

Open the following address in your browser:

http://127.0.0.1:8000/

## Admin Panel

To create an administrator account:

```bash
python manage.py createsuperuser
```

Open the admin panel:

http://127.0.0.1:8000/admin/

## Project Structure

```text
car-rental-system/
├── car_rental/
├── main/
│   ├── migrations/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   └── admin.py
├── manage.py
└── README.md
```

## My Contribution

- Car management (CRUD)
- Car filtering
- Database model improvements
- Field validation
- Testing and debugging
- Frontend improvements

## Future Improvements

- Online payment integration
- Email booking confirmations
- Advanced search filters
- User reviews and ratings
- Improved mobile interface

## Authors

- Ernar Tagabay
- Myrza

## Project Status

University team project — under development.
