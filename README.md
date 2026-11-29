# Production Docker Application

A production-ready Python Flask application containerized with Docker using a multi-stage build, a non-root user, Docker health checks, image optimization, environment configuration, and Amazon Elastic Container Registry (ECR).

## Project Overview

This project demonstrates Docker production best practices by building and deploying a lightweight Flask application.

### Features

- Multi-stage Docker build (builder and runtime stages)
- Non-root container user (`appuser`)
- Docker health check
- Optimized Docker image using `python:3.12-slim`
- Environment variable configuration
- `.dockerignore` to reduce unnecessary build context
- Amazon ECR image storage and deployment

## Project Structure

```text
Docker_project/
├── app/
│   └── main.py
├── Dockerfile
├── .dockerignore
├── .gitignore
├── .env.example
├── requirements.txt
└── README.md
```

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns the application message and environment |
| `/health` | Returns application health status |

Example response from `/`:

```json
{
  "message": "Production Docker Application",
  "environment": "production"
}
```

Example response from `/health`:

```json
{
  "status": "healthy"
}
```

## Docker Implementation

### 1. Multi-stage Build

The Dockerfile uses two stages:

- **Builder:** Installs Python dependencies.
- **Runtime:** Copies only the installed dependencies and application code into the final image.

This keeps the runtime image free of unnecessary build-stage files.

### 2. Non-root User

The application runs as:

```dockerfile
USER appuser
```

This reduces the security risks associated with running containers as root.

### 3. Health Check

The Dockerfile includes a health check that tests the `/health` endpoint.

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=3)" || exit 1
```

### 4. Image Optimization

Optimization techniques include:

- Lightweight Python base image (`python:3.12-slim`)
- Multi-stage Docker build
- `pip install --no-cache-dir`
- `.dockerignore`
- Pinned Flask dependency

### 5. Environment Configuration

Environment variables are used to configure the application.

Example `.env.example`:

```dotenv
APP_ENV=production
APP_PORT=5000
```

Run the container with environment variables:

```bash
docker run -d \
  --name production \
  -p 5000:5000 \
  -e APP_ENV=production \
  -e APP_PORT=5000 \
  production-docker-app:optimised
```

## Build and Run Locally

Build the Docker image:

```bash
docker build -t production-docker-app:optimised .
```

Run the container:

```bash
docker run -d \
  --name production \
  -p 5000:5000 \
  --env-file .env.example \
  production-docker-app:optimised
```

Check container status:

```bash
docker ps
```

Check health status:

```bash
docker inspect --format='{{.State.Health.Status}}' production
```

Test the application:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
```

## Amazon ECR Deployment

### AWS Configuration

- AWS Region: `us-east-1`
- ECR Repository: `production-docker-app`
- Image Tag: `v1`

### Authenticate Docker with ECR

```bash
aws ecr get-login-password --region us-east-1 | \
docker login --username AWS --password-stdin 732876096732.dkr.ecr.us-east-1.amazonaws.com
```

### Tag the Docker Image

```bash
docker tag production-docker-app:optimised \
732876096732.dkr.ecr.us-east-1.amazonaws.com/production-docker-app:v1
```

### Push to ECR

```bash
docker push 732876096732.dkr.ecr.us-east-1.amazonaws.com/production-docker-app:v1
```

### Pull from ECR

```bash
docker pull 732876096732.dkr.ecr.us-east-1.amazonaws.com/production-docker-app:v1
```

### Run the ECR Image

```bash
docker run -d \
  --name production-test \
  -p 5001:5000 \
  -e APP_ENV=production \
  -e APP_PORT=5000 \
  732876096732.dkr.ecr.us-east-1.amazonaws.com/production-docker-app:v1
```

## Testing and Verification

The following checks have been performed:

| Test | Result |
|---|---|
| Docker multi-stage build | Passed |
| Non-root user verification | Passed (`appuser`) |
| Docker health check | Passed (`healthy`) |
| Environment variable configuration | Passed |
| Image optimization configuration | Verified |
| ECR image push | Passed |
| ECR image pull | Passed |
| ECR image tag `v1` | Confirmed |

## Security Considerations

- Application runs as a non-root user.
- Dependencies are pinned in `requirements.txt`.
- Environment variables are used for application configuration.
- `.env` files are excluded from Git.
- Only required application files are copied into the runtime image.

