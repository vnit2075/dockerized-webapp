# Website CI/CD Pipeline

A simple DevOps project demonstrating Continuous Integration and Continuous Deployment (CI/CD) using GitHub, Jenkins, and Docker.

## Overview

This project automates the process of building and deploying a website. Whenever code is pushed to the GitHub repository, Jenkins automatically triggers a pipeline that builds a Docker image and deploys the latest version of the application.

## Technologies Used

- Git & GitHub
- Jenkins
- Docker
- Docker Hub
- Nginx

## CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub webhook triggers Jenkins.
3. Jenkins pulls the latest source code.
4. Docker image is built automatically.
5. The image is pushed to Docker Hub.
6. The application is deployed using the latest image.

## Features

- Automated build and deployment
- Dockerized application
- GitHub webhook integration
- Jenkins Pipeline as Code
- Continuous Deployment

## Author

**Veerendra Nayari**
