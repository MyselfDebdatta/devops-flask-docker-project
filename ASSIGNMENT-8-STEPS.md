# DevOps Assignment - 8 Steps

**Name:** Debdatta Panda
**Application:** Simple Flask app with Git, GitHub and Docker

**1. Create the project directory.** Created `DevOps-Project` with `app.py` (Flask app), `requirements.txt`, `templates/index.html` and `.gitignore`.
Commands: `mkdir DevOps-Project` `cd DevOps-Project`

**2. Initialize Git and commit.** Initialized the repository, set my name and email, checked the working tree, staged the files and made the first commit.
Commands: `git init -b main` `git config user.name "Debdatta Panda"` `git config user.email "pandadebdatta9@gmail.com"` `git status` `git add .` `git commit -m "Initial commit: add Flask application"`

**3. Create a GitHub repository and push.** Created a public repository, added it as the `origin` remote and pushed `main`.
Commands: `gh repo create devops-flask-docker-project --public` `git remote add origin https://github.com/MyselfDebdatta/devops-flask-docker-project.git` `git push -u origin main`

**4. Feature branch and pull request.** Created a branch, added a `/health` endpoint, pushed the branch, opened PR #1 and merged it into `main`.
Commands: `git checkout -b feature/add-health-endpoint` `git add app.py` `git commit -m "Add health check endpoint"` `git push -u origin feature/add-health-endpoint` `gh pr create --title "Add health check endpoint"` `gh pr merge 1 --merge`

**5. Dockerfile and image.** Wrote the Dockerfile, built the image `devops-flask-app:v1.0` and verified it.
Commands: `docker build -t devops-flask-app:v1.0 .` `docker images devops-flask-app`

**6. Run the container.** Started the container and mapped host port 5000 to container port 5000. Opened `http://localhost:5000` to check the app.
Commands: `docker run -d --name devops-flask-container -p 5000:5000 devops-flask-app:v1.0` `docker ps`

**7. Manage the container.** Viewed the running container and logs, stopped it, restarted it, stopped it again and removed it.
Commands: `docker logs devops-flask-container` `docker stop devops-flask-container` `docker restart devops-flask-container` `docker stop devops-flask-container` `docker rm devops-flask-container`

**8. Add the README.** Added `README.md` with the application details, prerequisites, Git commands, Docker build/run commands and testing steps.
Commands: `git add README.md` `git commit -m "Add README and assignment documentation"` `git push origin main`

**GitHub repository:** https://github.com/MyselfDebdatta/devops-flask-docker-project
**Pull request:** https://github.com/MyselfDebdatta/devops-flask-docker-project/pull/1
