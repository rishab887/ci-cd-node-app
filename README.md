# CI/CD Node.js REST API

A complete CI/CD pipeline implementation for a Node.js Express API with automated testing, Docker containerization, and GitHub Actions deployment.

## Application Overview

Simple Express.js REST API with the following endpoints:

- **GET /health** - Returns server status

## Features

- ✅ Express.js REST API
- ✅ Docker containerization with multi-stage build
- ✅ GitHub Actions CI/CD pipeline
- ✅ Automated testing
- ✅ Container registry integration
- ✅ Health checks

## Local Setup

### Prerequisites
- Node.js 18+
- Docker & Docker Compose
- Git

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm start

# Test the API
curl http://localhost:3000/health
```

### Run with Docker

```bash
# Build Docker image
docker build -t ci-cd-node-app .

# Run container
docker run -p 3000:3000 ci-cd-node-app

# Test
curl http://localhost:3000/health
```

### Run with Docker Compose

```bash
docker-compose up
```

## CI/CD Pipeline

The GitHub Actions pipeline (`.github/workflows/ci-cd.yml`) includes:

### 1. **Test Stage**
   - Checkout code
   - Setup Node.js environment
   - Install dependencies
   - Run health check endpoint

### 2. **Build Stage**
   - Build Docker image
   - Push to GitHub Container Registry (GHCR)
   - Generate metadata and tags

### 3. **Deploy Preparation Stage**
   - Generate deployment summary
   - Upload artifacts for deployment

### 4. **Pipeline Status**
   - Verify all stages completed successfully

## Triggering the Pipeline

Push changes to `main`, `master`, or `develop` branches:

```bash
git add .
git commit -m "This is the new CI/CD pipeline for CA2"
git push origin main
```

The pipeline will automatically:
1. Run tests
2. Build Docker image
3. Push to registry
4. Prepare deployment artifacts

## Environment Variables

Create a `.env` file (not included in repository):

```env
PORT=3000
NODE_ENV=production
```

## Project Structure

```
.
├── index.js                    # Express application
├── package.json               # Project dependencies
├── Dockerfile                 # Docker image definition
├── docker-compose.yml         # Docker Compose configuration
├── .github/
│   └── workflows/
│       └── ci-cd.yml         # GitHub Actions workflow
├── .gitignore                # Git ignore rules
├── .dockerignore             # Docker ignore rules
└── README.md                 # This file
```

## Health Check

The API includes a built-in health check endpoint:

```bash
curl http://localhost:3000/health
# Response: { "status": "Server is running ✅" }
```

Docker also performs periodic health checks on the running container.

## Deployment

The image can be deployed to any Docker-compatible platform:
- Docker Hub
- GitHub Container Registry
- Azure Container Registry
- AWS ECR
- Google Container Registry

## License

ISC
