# End-to-End Java CI/CD Pipeline using Jenkins, Maven, AWS EC2 and Docker

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline that automates the build, packaging, containerization, and deployment of a Java web application.

The pipeline is implemented using a Declarative Jenkinsfile and integrates GitHub, Maven, AWS EC2, Docker, Docker Hub, and Apache Tomcat.

## Architecture

GitHub → Jenkins → Maven → SSH → AWS EC2 → Docker → Docker Hub → Tomcat

## Technologies Used

- **Source Code Management:** Git, GitHub
- **CI/CD:** Jenkins (Declarative Pipeline)
- **Build Tool:** Maven
- **Cloud Platform:** AWS EC2
- **Operating System:** Ubuntu Linux
- **Remote File Transfer:** SSH
- **Containerization:** Docker
- **Container Registry:** Docker Hub
- **Application Server:** Apache Tomcat

## Pipeline Stages

1. **Git Checkout:** Pulls application source code from GitHub.
2. **Build:** Uses Maven to compile and package the Java application into a WAR file.
3. **Transfer Files:** Transfers the WAR artifact and Dockerfile to the AWS EC2 Docker server using SSH.
4. **Docker Build & Push:** Builds the Docker image and pushes it to Docker Hub.
5. **Deploy Application:** Pulls the image and deploys the application inside a Docker container running Tomcat.

## Deployment

The application is deployed on an AWS EC2 Ubuntu server using Docker.

The application can be accessed using:

`http://<EC2-PUBLIC-IP>:8080/webapp/`

## Key Learnings

- Writing Declarative Jenkins pipelines.
- Automating Maven builds.
- Integrating Jenkins with GitHub.
- Configuring SSH-based communication between Jenkins and AWS EC2.
- Automating Docker image creation and registry uploads.
- Deploying Java web applications using Docker and Tomcat.
- Troubleshooting CI/CD pipeline issues.

## Author

DevOps Learner | AWS | Linux | Jenkins | Docker | CI/CD
