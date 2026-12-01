# Django Authentication System

A simple user authentication web application built with **Python, Django, HTML, CSS, and JavaScript**, featuring user registration, login, and logout functionality.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Django | Backend Framework |
| SQLite | Database |
| HTML5 | Page Structure |
| CSS3 | Styling |
| JavaScript | Frontend Interactivity |
| Docker | Application Containerization |
| Docker Compose | Container Management |

## Features

- User Registration
- User Login
- User Logout
- Password Validation
- Session Management
- Django Built-in Authentication
- Dockerized Development Environment
- Persistent SQLite Database Storage

## Getting Started

### Option 1: Run with Docker (Recommended)

**Prerequisites**
- Docker Desktop
- Docker Compose

**1. Clone the Repository**

```bash
git clone https://github.com/devbabayev/django-authentication-system.git
cd django-authentication-system
```

**2. Build and Start the Container**

```bash
docker compose up --build
```

This command builds the Docker image and starts the Django application.

**3. Apply Database Migrations**

Open another terminal and run:

```bash
docker exec django_app python manage.py migrate
```

**4. Access the Application**

Open your browser:

```text
http://localhost:8000/
```

Authentication pages:

- Login: `http://localhost:8000/accounts/login/`
- Register: `http://localhost:8000/accounts/register/`
- Admin: `http://localhost:8000/admin/`

**5. Stop the Container**

```bash
docker compose down
```

The SQLite database is stored in a Docker volume to preserve data between container restarts.

### Option 2: Run Locally

**1. Create a Virtual Environment**

```bash
python -m venv venv
venv\Scripts\activate
```

**2. Install Dependencies**

```bash
pip install -r requirements.txt
```

**3. Apply Migrations**

```bash
python manage.py migrate
```

**4. Run the Development Server**

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Learning Objectives

- Django project structure and architecture
- URL routing, views, and templates
- User authentication and session management
- Database integration and migrations
- Docker fundamentals and containerization
- Docker Compose and volume management
- Frontend development with HTML, CSS, and JavaScript

## Author

**Nurlan Babayev**

- GitHub: [@devbabayev](https://github.com/devbabayev)

---

*Built as part of my backend development learning journey.*