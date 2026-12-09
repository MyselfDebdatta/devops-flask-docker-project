# DevOps Demo App

A small Flask web application built for a college DevOps assignment. It has a simple home page and a health-check endpoint, and it is packaged and run with Docker.

## About the Application

- `/` - home page (HTML)
- `/health` - health check (JSON)

Technology used: Python 3.12, Flask 3.1.0, Git, GitHub and Docker.

## Project Structure

```
DevOps-Project/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
├── Dockerfile
├── .dockerignore
├── .gitignore
├── README.md
├── ASSIGNMENT-8-STEPS.md
└── screenshots/
```

## Prerequisites

- Git
- Docker Desktop (Docker Engine + Docker CLI)
- Python 3.12+ (only needed to run the app without Docker)
- A GitHub account

## Run Locally (without Docker)

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open <http://localhost:5000> in a browser.

## Git Commands Used

```powershell
git init -b main
git config user.name "Debdatta Panda"
git config user.email "pandadebdatta9@gmail.com"
git status
git add .
git commit -m "Initial commit: add Flask application"

git remote add origin https://github.com/MyselfDebdatta/devops-flask-docker-project.git
git push -u origin main

git checkout -b feature/add-health-endpoint
git add app.py
git commit -m "Add health check endpoint"
git push -u origin feature/add-health-endpoint
# Create a pull request on GitHub and merge it

git checkout main
git pull origin main
```

## Docker Build and Run

Build the image:

```powershell
docker build -t devops-flask-app:v1.0 .
```

Verify the image:

```powershell
docker images devops-flask-app
```

Run a container and map host port 5000 to container port 5000:

```powershell
docker run -d --name devops-flask-container -p 5000:5000 devops-flask-app:v1.0
```

## How to Test the Application

Open <http://localhost:5000> in a browser, or use curl:

```powershell
curl.exe http://localhost:5000/
curl.exe http://localhost:5000/health
```

Expected health response:

```json
{"service":"devops-demo-app","status":"ok"}
```

## Docker Management Commands

```powershell
docker ps
docker logs devops-flask-container
docker stop devops-flask-container
docker restart devops-flask-container
docker stop devops-flask-container
docker rm devops-flask-container
```

The container must be stopped before it can be removed. Alternatively, use `docker rm -f devops-flask-container`.

## Screenshots

Step-by-step evidence is available in the `screenshots/` folder.

## Assignment Notes

A short write-up of all eight steps is available in [ASSIGNMENT-8-STEPS.md](ASSIGNMENT-8-STEPS.md).
