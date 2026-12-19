# Cloud-Native Container Infrastructure on Amazon EKS and ECS

## Project Overview

This project demonstrates container infrastructure design
using Kubernetes, Amazon EKS, Amazon ECS, Helm, and
GitHub Actions.

The project focuses on container orchestration,
service networking, scaling configuration, and
automated validation.

## Architecture

architecture/eks-ecs-architecture.png

## Technologies Used

- Amazon EKS architecture design
- Amazon ECS
- AWS Fargate configuration
- Kubernetes
- Helm
- GitHub Actions
- Docker container images
- GitHub

## Kubernetes Components

- Nginx Deployment
- Kubernetes ClusterIP Service
- Kubernetes Ingress
- Horizontal Pod Autoscaler

## Helm

Created a reusable Helm chart containing
Deployment and Service templates.

## Amazon ECS

Created sample configurations for:

- ECS Fargate task definition
- ECS Service with desired task count of two
- Application Load Balancer target group reference

## CI Automation

GitHub Actions validates:

1. Kubernetes manifests
2. Helm chart structure
3. Helm template rendering
4. ECS JSON syntax

## Project Status

Infrastructure configuration project.

Kubernetes workloads and AWS resources have not
been deployed.

AWS-specific runtime validation has not been performed.

## Future Improvements

- Deploy a test environment on AWS
- Configure the EKS load balancer integration
- Add monitoring and logging
- Introduce cloud cost monitoring
- Test autoscaling behaviour
