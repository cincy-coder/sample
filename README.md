# MyProject

A simple Django web application that displays a greeting message.

## Description

This project is a basic Django application with a single view that returns "Hello, Maple 🚀" when accessed at the root URL.

## Features

- Simple home page with a greeting
- Django admin interface
- SQLite database for development

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd myproject
   ```

2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install django
   ```

4. Run migrations:
   ```bash
   python manage.py migrate
   ```

5. Create a superuser (optional, for admin access):
   ```bash
   python manage.py createsuperuser
   ```

6. Run the development server:
   ```bash
   python manage.py runserver
   ```

7. Open your browser and go to `http://127.0.0.1:8000/`

## Project Structure

```
myproject/
├── core/                 # Main application
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── myproject/            # Project settings
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── db.sqlite3            # SQLite database
└── manage.py             # Django management script
```

## API Endpoints

- `/` - Home page (returns "Hello, Maple 🚀")
- `/admin/` - Django admin interface

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

This project is licensed under the MIT License.