# Alibaba Cloud DevOps Lab

A hands-on project for learning Infrastructure as Code and CI/CD on Alibaba Cloud using Terraform, GitHub Actions, and Docker.

> Status: Planning and initial setup.
> This repository is a learning lab, not a production-ready platform.

## Overview

The goal is to build an end-to-end deployment workflow that provisions cloud infrastructure and deploys a containerized application behind an Application Load Balancer.

The project focuses on understanding the complete deployment lifecycle before introducing orchestration tools such as Kubernetes.

## Technology Stack

| Area | Technology |
| --- | --- |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| Containers | Docker |
| Application | Python / Flask |
| Networking | Alibaba Cloud VPC, VSwitch, and Security Groups |
| Compute | Alibaba Cloud ECS |
| Load Balancing | Alibaba Cloud ALB |
| Remote State | Alibaba Cloud OSS |
| Container Registry | Alibaba Cloud ACR or another compatible registry |

## Planned Architecture

```text
Internet
    |
    v
Alibaba Cloud ALB
    |
    v
ECS Instance
    |
    v
Docker Container
    |
    v
Flask Application
```

Supporting infrastructure includes a VPC, VSwitches, Security Groups,
a container registry, and an OSS bucket for Terraform state.

The initial deployment uses a single ECS instance and is not highly available.

## Planned CI/CD Workflow

```text
Pull Request
    |
    v
Terraform Format Check and Validate
    |
    v
Terraform Plan

Merge to Main
    |
    v
Terraform Plan and Apply
    |
    v
Build and Push Docker Image
    |
    v
Deploy Image to ECS
    |
    v
Verify Application Health through ALB
```

Deployment credentials will be managed outside the repository.
Images will use traceable version tags, such as Git commit SHAs.

## Roadmap

- [ ] Provision VPC, VSwitches, and Security Groups with Terraform
- [ ] Provision an ECS instance and verify administrative access
- [ ] Install Docker and run a test container
- [ ] Configure ALB, a server group, a listener, and health checks
- [ ] Build and deploy a containerized Flask application
- [ ] Configure an OSS backend for Terraform state
- [ ] Integrate a container registry
- [ ] Automate infrastructure and application deployment with GitHub Actions
- [ ] Verify that a Git push updates the running application
- [ ] Document setup, validation, and cleanup procedures

## Planned Repository Structure

```text
.
├── terraform/              # Infrastructure configuration
├── app/                    # Sample application and Dockerfile
├── scripts/                # Deployment and operational scripts
├── .github/
│   └── workflows/          # CI/CD workflows
└── README.md
```

The structure may evolve as the project progresses.

## Getting Started

Implementation and setup instructions will be added as each phase is completed.

Expected prerequisites include:

- An Alibaba Cloud account with appropriate permissions
- Terraform
- Docker
- Git and a GitHub account

Region-specific resource availability, ALB networking requirements,
and pricing should be reviewed before provisioning infrastructure.

## Security and Cost Considerations

- Never commit cloud credentials, SSH private keys, or Terraform state.
- Use least-privilege permissions for local access and CI/CD.
- Restrict administrative access and avoid exposing application ports unnecessarily.
- Treat Terraform state and saved plan files as sensitive data.
- Review Terraform plans before applying infrastructure changes.
- Cloud resources may incur charges while provisioned.
- Remove unused resources and manage the remote-state backend separately.

## Future Improvements

- Deployment rollback
- Multiple environments
- Multiple ECS instances across availability zones
- Monitoring and alerting
- Centralized application logs
- Infrastructure security scanning

## Learning Outcomes

By completing this project, I aim to gain practical experience in:

- Terraform workflows and remote state management
- Cloud networking and access controls
- Container image builds and deployment
- CI/CD pipeline design
- Load balancing and health checks
- Operational validation and resource cleanup
