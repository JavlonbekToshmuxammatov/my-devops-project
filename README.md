# DevOps Demo: Flask + Docker + Nginx + CI/CD

![CI](https://github.com/JavlonbekToshmuxammatov/my-devops-project/actions/workflows/ci.yml/badge.svg)

A small Flask API containerized with Docker and served behind an Nginx
reverse proxy. Every push to `main` is automatically tested with GitHub
Actions, and the resulting Docker image is published to GitHub Container
Registry (ghcr.io).

## Architecture

    Client -> Nginx (:8080) -> Flask/Gunicorn (:5000)

## Tech Stack

- Python (Flask, Gunicorn)
- Docker and Docker Compose
- Nginx (reverse proxy)
- GitHub Actions (CI/CD)
- GitHub Container Registry (ghcr.io)

## Getting Started

Prerequisites: Docker and Docker Compose.

    git clone https://github.com/JavlonbekToshmuxammatov/my-devops-project.git
    cd my-devops-project
    docker compose up --build

Then test the endpoints:

    curl http://localhost:8080
    curl http://localhost:8080/health

## Running Tests

    pip install -r requirements.txt pytest
    pytest

## CI/CD Pipeline

1. A push to `main` (or a pull request) triggers the workflow
2. `pytest` runs the test suite
3. If tests pass, the Docker image is built
4. On `main`, the image is pushed to ghcr.io

Pull the published image:

    docker pull ghcr.io/javlonbektoshmuxammatov/my-devops-project:latest

## Project Structure

    .
    ├── app.py                  # Flask application
    ├── test_app.py             # Unit tests
    ├── requirements.txt        # Python dependencies
    ├── Dockerfile              # Container image definition
    ├── docker-compose.yml      # App + Nginx services
    ├── nginx/default.conf      # Nginx reverse proxy config
    └── .github/workflows/ci.yml  # CI/CD pipeline

## Design Decisions

- **Slim base image** to keep the image small
- **Non-root user** inside the container for security
- **Gunicorn** instead of Flask's development server
- **Reverse proxy**: the app port is not exposed; only Nginx is reachable

## Roadmap

- Infrastructure as Code with Terraform
- Monitoring with Prometheus and Grafana
- Deployment to Kubernetes
