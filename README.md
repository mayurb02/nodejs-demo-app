# Node.js Demo App - CI/CD with GitHub Actions

A sample Node.js (Express) app with an automated CI/CD pipeline using GitHub Actions and Docker.

## Pipeline flow
Push to `main` -> Run tests (Jest) -> Build Docker image -> Push to DockerHub

## Tools
GitHub, GitHub Actions, Node.js, Docker, DockerHub

## Run locally
```bash
npm install
npm test
npm start
```

## Run with Docker
```bash
docker build -t nodejs-demo-app .
docker run -p 3000:3000 nodejs-demo-app
```

## Required GitHub Secrets
- DOCKERHUB_USERNAME
- DOCKERHUB_TOKEN

## Screenshots
See the screenshots uploaded in this repository (pipeline run, DockerHub image, running app).
![Screenshot 1](Screenshot%20(673).png)
![Screenshot 2](Screenshot%20(674).png)
![Screenshot 3](Screenshot%20(675).png)
