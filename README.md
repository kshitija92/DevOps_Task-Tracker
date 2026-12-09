# Task Tracker

A Java Spring Boot application for managing team resources and dated tasks.

## Requirements

- **JDK:** 25
- **Maven:** 3.6.3 or newer
- **Internet access:** Required on the first build to download Maven dependencies and Bootstrap CDN assets.

## Run the Application

Run the following command from the project root:

```bash
mvn clean spring-boot:run
```

Open the application in your browser:

http://localhost:8080

## Data Storage

- The application uses Java in-memory collections to store data.
- It does not use MySQL, PostgreSQL, H2, or any other database.
- All application data is lost when the application stops or restarts.
- Bootstrap assets are loaded through a CDN.

## Jenkins CI/CD Automation

This project uses **Jenkins** to automate the build and artifact management process.

### Pipeline Workflow

1. A developer pushes code changes to the GitHub repository.
2. GitHub sends a webhook notification to Jenkins.
3. Jenkins automatically triggers the pipeline.
4. Jenkins checks out the latest source code.
5. Maven builds the Spring Boot application.
6. A new versioned JAR artifact is generated for every successful build.
7. The JAR artifact is uploaded to an AWS S3 bucket.
8. Docker builds a container image using the generated JAR artifact.
9. The Docker image is pushed to Amazon Elastic Container Registry (ECR).

### Version Management

- Every successful build receives a unique build-number-based artifact name.
- Previous JAR artifacts are preserved in S3.
- Docker images are tagged with the corresponding application version and Jenkins build number.
- This approach maintains build history and makes artifact identification easier.

### Technologies Used

- **Source Code Management:** Git and GitHub
- **CI/CD:** Jenkins
- **Build Tool:** Apache Maven
- **Programming Language:** Java 25
- **Application Framework:** Spring Boot
- **Containerization:** Docker
- **Artifact Storage:** AWS S3
- **Container Registry:** Amazon ECR

## Project Objective

The primary objective of this project is to implement an automated CI/CD workflow that builds, versions,