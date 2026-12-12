# Dockerized Node.js Microservice

A containerized Node.js and Express microservice packaged with Docker for consistent, portable deployment across local and cloud-native environments.

## Tech Stack

* **Runtime & Framework:** Node.js, Express.js
* **Containerization:** Docker, Docker Compose
* **Registry:** Docker Hub

## Key Highlights

* **Container Packaging:** Built a lightweight container image using a custom `Dockerfile` with optimized layer caching and `.dockerignore` exclusions.
* **Port Mapping & Isolation:** Configured container networking and port forwarding to expose RESTful API endpoints reliably.
* **Multi-Container Readiness:** Structured for orchestration and environment consistency using Docker Compose.

## Getting Started

### Prerequisites

* [Docker](https://www.docker.com/) installed and running

### Build and Run with Docker

1. Build the Docker image:
   ```bash
   docker build -t node-microservice .
