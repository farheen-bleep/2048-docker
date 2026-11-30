# Dockerized 2048 Game

A browser-based implementation of the classic 2048 puzzle game, containerized using Docker and deployed using AWS Elastic Beanstalk.

## Project Overview

This project demonstrates how to package a web application into a Docker container and deploy it using AWS Elastic Beanstalk.

## Technologies Used

- **Docker** – Containerization
- **AWS Elastic Beanstalk** – Application deployment
- **HTML, CSS, JavaScript** – Game interface and functionality
- **Git & GitHub** – Version control and project hosting

## Project Structure

```text
2048-game/
├── Dockerfile
└── screenshots/
```

## Run Locally Using Docker

### 1. Clone the repository

```bash
git clone https://github.com/farheen-bleep/2048-docker.git
cd 2048-docker
```

### 2. Build the Docker image

```bash
docker build -t 2048-game .
```

### 3. Run the container

```bash
docker run -d -p 8080:80 --name 2048-container 2048-game
```

Open `http://localhost:8080` in your browser.

*Note: Adjust the container port if your Dockerfile uses a different application port.*

## AWS Deployment

The Dockerized application was deployed using AWS Elastic Beanstalk.

Screenshots of the application and deployment are available in the `screenshots/` directory.

The AWS environment may no longer be active after project cleanup.

## What I Learned

- Writing a Dockerfile to containerize a web application.
- Building and running Docker images and containers.
- Understanding container port mapping.
- Deploying a containerized application using AWS Elastic Beanstalk.
- Managing project files using Git and GitHub.

## Original Game

The original 2048 game was created by [Gabriele Cirulli](https://github.com/gabrielecirulli/2048). This project uses the original game source as the application being containerized.