# CI-CD Docker (Flask) — Local Pipeline with GitHub Actions + Minikube

This repository contains a minimal Flask app and a full CI/CD setup using GitHub Actions to:
- run tests with pytest
- build a Docker image
- push the image to Docker Hub (requires repository secrets)

It also contains Kubernetes manifests to deploy the image locally with Minikube.

## Quick local steps

1. Build & run locally with docker-compose
   ```bash
   docker-compose up --build
   ```
   Visit http://localhost:5000

2. Test locally with pytest
   ```bash
   pip install -r app/requirements.txt
   pytest -q
   ```

3. Push image to Docker Hub (local)
   ```bash
   docker build -t <your-dockerhub-username>/flask-cicd:latest .
   docker login
   docker push <your-dockerhub-username>/flask-cicd:latest
   ```

4. Deploy to Minikube
   ```bash
   minikube start
   kubectl apply -f kubernetes/
   minikube service flask-service
   ```

## GitHub Actions
Add the following secrets to your GitHub repo: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.
