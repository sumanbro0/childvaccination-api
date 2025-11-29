# Child Vaccination Tracking API

A government service API designed to track and manage child vaccinations in rural areas. This system helps health professionals monitor vaccination schedules, send timely reminders to parents, and ensure children receive proper immunizations.

## Overview

The Child Vaccination Tracking API is built to address the challenge of vaccination coverage in rural areas by providing:

- **Health Professional Management**: Verified health workers can register and manage patient records
- **Parent & Child Profiles**: Track families and their children's vaccination history
- **Vaccination Recommendations**: Age-appropriate vaccine and nutrition recommendations
- **Automated Reminders**: Email notifications for upcoming vaccinations
- **Vaccination Locations**: Information about vaccination centers and schedules

## Features

- User authentication with token-based authorization
- Health professional profile management with verification
- Parent and child profile management
- Vaccination tracking and history
- Age-based nutrition and vaccination recommendations
- Automated weekly recommendation emails
- Daily vaccination reminder notifications
- Vaccination location management with schedules
- RESTful API with Swagger/OpenAPI documentation

## Tech Stack

- **Framework**: Django 4.2.9 with Django REST Framework 3.14.0
- **Task Queue**: Celery 5.3.6 with Redis
- **Scheduling**: Django Celery Beat for periodic tasks
- **API Documentation**: drf-yasg (Swagger/OpenAPI)
- **Database**: SQLite (development) / PostgreSQL (production)
- **Static Files**: WhiteNoise
- **Server**: Gunicorn

## Project Structure

```
childvaccination-api/
├── accounts/           # User authentication and management
│   ├── models.py       # Custom user model
│   ├── views.py        # Sign up, sign in, sign out endpoints
│   ├── serializers.py  # User serializers
│   └── urls.py         # Account routes
├── profiles/           # Profile management
│   ├── models.py       # HealthProfessional, Parent, Child profiles
│   ├── views.py        # Profile CRUD operations
│   ├── serializers.py  # Profile serializers
│   └── urls.py         # Profile routes
├── recommendation/     # Vaccination and nutrition recommendations
│   ├── models.py       # Vaccination, Nutrition, PlacesOfVaccination
│   ├── views.py        # Recommendation endpoints
│   ├── tasks.py        # Celery tasks for email notifications
│   └── urls.py         # Recommendation routes
├── core/               # Django project settings
│   ├── settings.py     # Project configuration
│   ├── urls.py         # Main URL routing
│   └── celery.py       # Celery configuration
├── templates/          # Email templates
├── static/             # Static files
├── media/              # Uploaded files (profile pics, documents)
├── manage.py           # Django management script
├── requirements.txt    # Python dependencies
├── Procfile            # Heroku deployment config
└── runtime.txt         # Python version specification
```

## Installation

### Prerequisites

- Python 3.9+
- Redis (for Celery task queue)
- pip (Python package manager)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/sumanbro0/childvaccination-api.git
   cd childvaccination-api
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   
   Create a `.env` file in the project root:
   ```env
   SECRET_KEY=your-secret-key
   DEBUG=True
   EMAIL_HOST_USER=your-email@example.com
   EMAIL_HOST_PASSWORD=your-email-password
   CELERY_BROKER_URL=redis://localhost:6379/0
   ```

5. **Run database migrations**
   ```bash
   python manage.py migrate
   ```

6. **Create a superuser**
   ```bash
   python manage.py createsuperuser
   ```

7. **Start the development server**
   ```bash
   python manage.py runserver
   ```

8. **Start Celery worker and beat (in separate terminals)**
   ```bash
   # Terminal 1: Celery worker
   celery -A core worker --loglevel=info
   
   # Terminal 2: Celery beat scheduler
   celery -A core beat --loglevel=info
   ```

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/accounts/signup/` | Register a new user |
| POST | `/accounts/signin/` | Login and get auth token |
| GET | `/accounts/signout/` | Logout (requires auth) |

### Profiles

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/profiles/health-professional/` | Get health professional profile |
| PUT | `/profiles/health-professional/` | Update health professional profile |
| GET | `/profiles/parent/` | List all parent profiles |
| GET | `/profiles/parent/<id>/` | Get specific parent profile |
| POST | `/profiles/parent/` | Create parent profile |
| PUT | `/profiles/parent/<id>/` | Update parent profile |
| DELETE | `/profiles/parent/<id>/` | Delete parent profile |
| GET | `/profiles/child/` | List child profiles |
| POST | `/profiles/child/` | Create child profile |
| PUT | `/profiles/child/` | Update child profile |
| DELETE | `/profiles/child/` | Delete child profile |

### Recommendations

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/recommendation/vaccines/` | List all available vaccines |

### API Documentation

- **Swagger UI**: `/swagger/`
- **ReDoc**: `/redoc/`
- **OpenAPI Schema**: `/swagger.json` or `/swagger.yaml`

## Scheduled Tasks

The system includes automated tasks managed by Celery Beat:

1. **Weekly Recommendations** (Sundays at 6:00 AM)
   - Sends age-appropriate nutrition and vaccination recommendations to parents

2. **Daily Vaccination Reminders** (Daily at 11:59 PM)
   - Sends reminders for upcoming vaccinations (1-3 days before scheduled date)

## Deployment

The application is configured for deployment on Heroku:

```bash
# The Procfile contains:
web: celery -A core worker --loglevel=info -P solo & celery -A core beat --loglevel=info & python manage.py migrate && gunicorn core.wsgi --log-file -
```

> **Note**: For production deployments, consider using separate dynos/processes for the web server and Celery workers for better process management, monitoring, and graceful shutdowns.

### Environment Variables for Production

- `SECRET_KEY`: Django secret key
- `DEBUG`: Set to `False` in production
- `DATABASE_URL`: PostgreSQL connection URL
- `REDIS_URL`: Redis connection URL for Celery
- `EMAIL_HOST_USER`: Email for sending notifications
- `EMAIL_HOST_PASSWORD`: Email password or app-specific password

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is developed as a government service for tracking vaccinations in rural areas.

## Contact

For questions or support regarding this vaccination tracking system, please open an issue in the repository.
