# Windsurf - Privacy-First Therapy App

This is a monorepo for the Windsurf application, a privacy-first therapy app with a Django backend and a React frontend.

## Prerequisites

- Docker
- Docker Compose

## Getting Started

1.  **Clone the repository.**

2.  **Set up environment variables.**

    Create a `.env` file in the `backend` directory by copying the example file:
    ```bash
    cp backend/.env.example backend/.env
    ```
    Update the `backend/.env` file with your actual secrets and configuration. You will need to generate a `DJANGO_SECRET_KEY`. A simple way to do this is:
    ```bash
    python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
    ```

    Create a `.env` file in the `frontend` directory:
    ```bash
    cp frontend/.env.example frontend/.env
    ```
    The default `VITE_API_BASE_URL` should work for local development.

3.  **Build and run the application.**
    ```bash
    docker-compose up --build -d
    ```
    The `-d` flag runs the containers in detached mode.

4.  **Access the application.**
    -   Frontend: [http://localhost:3000](http://localhost:3000)
    -   Backend API: [http://localhost:8000](http://localhost:8000) (e.g., /api/auth/login)

## Development

- To see logs: `docker-compose logs -f`
- To stop the services: `docker-compose down`

### Running Backend Commands

To run Django management commands (e.g., `makemigrations`, `test`), use `docker-compose exec`:
```bash
# Example: create a superuser
docker-compose exec backend python manage.py createsuperuser

# Example: run tests
docker-compose exec backend python manage.py test
```
