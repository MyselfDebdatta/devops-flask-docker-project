# DevOps Assignment - 8 Steps

**Name:** Debdatta Panda
**Application:** Simple Flask app packaged with Git, GitHub and Docker

### 1. Create the project directory

Created a folder `DevOps-Project` with the Flask app (`app.py`), `requirements.txt`, `templates/index.html` and `.gitignore`.

```powershell
mkdir DevOps-Project
cd DevOps-Project
```

### 2. Initialize Git and make the first commit

Initialized the repository, set my username and email, checked the working tree, staged the files and committed them.

```powershell
git init -b main
git config user.name "Debdatta Panda"
git config user.email "pandadebdatta9@gmail.com"
git status
git add .
git commit -m "Initial commit: add Flask application"
```

### 3. Create a GitHub repository and push main

Created a public GitHub repository, added it as the `origin` remote and pushed the `main` branch.

```powershell
gh repo create devops-flask-docker-project --public
git remote add origin https://github.com/MyselfDebdatta/devops-flask-docker-project.git
git push -u origin main
```

### 4. Create a feature branch and merge a pull request

Created a feature branch, added a `/health` endpoint, pushed the branch and merged pull request #1 into `main`.

```powershell
git checkout -b feature/add-health-endpoint
git add app.py
git commit -m "Add health check endpoint"
git push -u origin feature/add-health-endpoint
gh pr create --title "Add health check endpoint"
gh pr merge 1 --merge
```

### 5. Write the Dockerfile and build the image

Wrote a Dockerfile for the Flask app and built an image named `devops-flask-app` with tag `v1.0`. Verified it with `docker images`.

```powershell
docker build -t devops-flask-app:v1.0 .
docker images devops-flask-app
```

### 6. Run the application in a container

Started the container in detached mode and mapped host port 5000 to container port 5000. Opened `http://localhost:5000` to check the app.

```powershell
docker run -d --name devops-flask-container -p 5000:5000 devops-flask-app:v1.0
docker ps
```

### 7. View, stop, restart and remove the container

Viewed running containers and logs, stopped and restarted the container, then stopped and removed it.

```powershell
docker ps
docker logs devops-flask-container
docker stop devops-flask-container
docker restart devops-flask-container
docker stop devops-flask-container
docker rm devops-flask-container
```

### 8. Add the README

Added `README.md` with the application description, prerequisites, Git commands, Docker build/run commands and testing steps.

```powershell
git add README.md
git commit -m "Add README documentation"
git push origin main
```
