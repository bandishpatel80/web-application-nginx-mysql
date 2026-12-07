# Web Application Deployment with Nginx and MySQL

A Django-based Notes Web Application deployed using Docker, Nginx, and MySQL. The application uses Nginx as a reverse proxy to forward incoming HTTP requests to the Django application.

## Technologies Used

- Python / Django
- MySQL
- Docker
- Docker Compose
- Nginx
- Gunicorn
- Linux
- Git & GitHub
- Jenkins

## Architecture

The application consists of three main services:

1. **Nginx:** Acts as a reverse proxy and handles incoming HTTP requests.
2. **Django:** Runs the Notes application using Gunicorn.
3. **MySQL:** Stores application data.

The services communicate through a Docker network.

## Project Structure

```text
django-notes-app/
│
├── api/
├── mynotes/
├── notesapp/
├── nginx/
│   ├── Dockerfile
│   └── default.conf
│
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── requirements.txt
├── manage.py
└── README.md
```

## Prerequisites

- Linux / Ubuntu
- Docker
- Docker Compose
- Git

## Installation and Deployment

### 1. Clone the repository

```bash
git clone https://github.com/bandishpatel80/web-application-nginx-mysql.git
cd web-application-nginx-mysql
```

### 2. Configure environment variables

Create a `.env` file in the project root.

Configure the following variables with your own database credentials:

```env
DB_NAME=test_db
DB_USER=root
DB_PASSWORD=your_mysql_root_password
DB_HOST=db
DB_PORT=3306
SECRET_KEY=your_django_secret_key
MYSQL_ROOT_PASSWORD=your_mysql_root_password
```

Do not upload your actual `.env` file or passwords to GitHub.

### 3. Build and start containers

```bash
docker compose up --build -d
```

### 4. Check running containers

```bash
docker compose ps
```

### 5. View application logs

```bash
docker compose logs
```

### 6. Access the application

Open your browser:

```text
http://localhost
```

Django Admin:

```text
http://localhost/admin/
```

## Useful Docker Commands

Stop containers:

```bash
docker compose down
```

Restart containers:

```bash
docker compose restart
```

View running containers:

```bash
docker ps
```

## Key Features

- Containerized Django application.
- MySQL database integration.
- Nginx reverse proxy configuration.
- Docker Compose multi-container deployment.
- Environment-based database configuration.
- Health checks for application services.

## Author

Bandish Patel

GitHub: https://github.com/bandishpatel80
