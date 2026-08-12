# Dockerized Static Website

A simple static website containerized with **Docker** and served using **Nginx**.

## 📁 Project Structure

```
dockerized-application/
├── Dockerfile
├── README.md
├── screenshots/
│   ├── 01-dockerfile.png
│   ├── 02-docker-build.png
│   ├── 03-docker-images.png
│   ├── 04-doccker-container-running.png
│   └── 05-dockerized-app-running.png
└── website/
    ├── index.html
    └── style.css
```

## 🚀 Overview

This project packages a static HTML/CSS website into a lightweight Docker container. Nginx runs inside the container and serves the site on port 80, making the app portable and easy to deploy anywhere Docker is supported.

## 🛠️ Tech Stack

- HTML5
- CSS3
- Docker
- Nginx (Alpine)

## 📋 Getting Started

### Prerequisites
- [Docker](https://docs.docker.com/get-docker/) installed on your machine

### 1. Clone the Repository

```bash
git clone https://github.com/Divis-ben/dockerized-application.git
cd dockerized-application
```

### 2. Build the Docker Image

```bash
docker build -t dockerized-static-site .
```

### 3. Run the Container

```bash
docker run -d -p 8080:80 dockerized-static-site
```

### 4. View the App

Open your browser and go to:

```
http://localhost:8080
```

## 🐳 Dockerfile Overview

- Base image: `nginx:alpine` (lightweight)
- Copies the `website/` folder contents into Nginx's default serving directory
- Exposes port `80`
- Runs Nginx in the foreground

## 🔧 Useful Docker Commands

| Command | Description |
|---|---|
| `docker ps` | List running containers |
| `docker stop <container_id>` | Stop the running container |
| `docker images` | List local Docker images |
| `docker logs <container_id>` | View container logs |

## 📸 Screenshots

### Docker file
![Docker file](screenshots/01-dockerfile.png)

### Docker build in progress
![Docker build in progress](screenshots/02-docker-build.png)

### Docker images list
![Docker images list](screenshots/03-docker-images.png)

### Docker container running
![Docker container running](screenshots/04-docker-container-running.png)

### Dockerized app running in browser
![Dockerized app running](screenshots/05-dockerized-app-running.png)



## 📄 License

This project is open source and available under the [MIT License]
## 👤 Author

Built by [Divis-ben](https://github.com/Divis-ben) — feel free to connect or reach out with questions.
