# oddball-code-challenge-repo-1756131472171

# Coding Challenge

## Introduction
Welcome to the DevOps Engineer coding challenge at Oddball! This challenge is designed to test your skills in automation, CI/CD pipelines, and infrastructure as code (IaC). The challenge will require you to create and improve a sample CI/CD pipeline, implement infrastructure using Terraform, and write an Ansible playbook. 

## Problem Description
Hello, [User's Name]! In this challenge, you will simulate the creation of a CI/CD pipeline for a sample application using GitHub Actions. You will also provision the necessary infrastructure on AWS using Terraform and automate the deployment with Ansible. Your goal is to improve the provided starter code, fix any bugs, and ensure that it functions correctly. 

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Triggers on push to the `main` branch.
   - Builds a Docker image of a sample application.
   - Pushes the image to a Docker registry (you can use Docker Hub).
   - Deploys the application to an ECS cluster.

2. **Infrastructure as Code**: Use Terraform to:
   - Create an S3 bucket for storing application artifacts.
   - Set up an ECS cluster with a service that runs the Docker image.

3. **Configuration Management**: Write an Ansible playbook that:
   - Deploys the application to the ECS service.
   - Ensures that the application is running and accessible.

## Technical Specifications
- You may use the following starter code files:
  - `github_actions.yml`: A GitHub Actions workflow file.
  - `main.tf`: A Terraform configuration file.
  - `playbook.yml`: An Ansible playbook.

### Starter Code Files

#### `github_actions.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      
      - name: Build Docker image
        run: |
          docker build -t myapp:latest .
      
      - name: Push Docker image
        run: |
          echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin
          docker push myapp:latest
      
      - name: Deploy to ECS
        run: |
          # Add commands to deploy to ECS here
          echo "Deploying to ECS..."
```

#### `main.tf`
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "app_bucket" {
  bucket = "myapp-artifacts"
  acl    = "private"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "myapp-cluster"
}

resource "aws_ecs_task_definition" "app_task" {
  family                   = "myapp"
  container_definitions    = jsonencode([{
    name      = "myapp-container"
    image     = "myapp:latest"
    essential = true
  }])
}

resource "aws_ecs_service" "app_service" {
  name            = "myapp-service"
  cluster         = aws_ecs_cluster.app_cluster.id
  task_definition = aws_ecs_task_definition.app_task.arn
  desired_count   = 1
}
```

#### `playbook.yml`
```yaml
---
- name: Deploy application to ECS
  hosts: localhost
  tasks:
    - name: Ensure ECS service is running
      ecs_service:
        cluster: myapp-cluster
        service: myapp-service
        desired_count: 1
      register: service_status

    - name: Wait for service to stabilize
      wait_for:
        timeout: 300
        delay: 10
        state: started
        port: 80
      when: service_status.changed
```

## Evaluation Criteria
- **Functionality**: The CI/CD pipeline should work as intended, building the Docker image and deploying it to the ECS service.
- **Code Quality**: Code should follow best practices, including proper indentation, naming conventions, and comments.
- **Bug Fixing**: Any bugs present in the starter code should be resolved.
- **Documentation**: Clear documentation on how to set up and run the pipeline, Terraform configurations, and Ansible playbook.

## Submission Instructions
1. Fork the repository containing this challenge.
2. Implement the required features and fix the bugs in the starter code.
3. Push your changes to your forked repository.
4. Submit a pull request with a description of your changes and any relevant documentation.
5. Ensure that your code is well-commented and easy to understand.

You have 90 minutes to complete this challenge. Good luck, [User's Name]!