# Alibaba Cloud IaC & CI/CD Project

> This is a production-like learning project, not a production-ready platform.



## Personal Learning Goal

This project simulates the responsibilities of a Cloud Engineer / DevOps Engineer.

Focus Areas:

- Infrastructure as Code
- Secure Cloud Authentication
- CI/CD Automation
- Cloud Networking
- Container Deployment
- Load Balancing

The initial goal is to complete the infrastructure and application deployment
lifecycle. Kubernetes, databases, and advanced monitoring are outside the
first milestone.

---

## Goal

Build a repeatable deployment pipeline using:

- Terraform
- GitHub Actions
- GitHub OIDC and Alibaba Cloud RAM Roles
- Docker and Docker Hub
- Alibaba Cloud ECS
- Alibaba Cloud ALB
- Alibaba Cloud OSS for Terraform state

### Responsibilities

| Tool | Responsibility |
| --- | --- |
| Terraform | Create and update cloud infrastructure |
| GitHub Actions | Run infrastructure checks and application deployments |
| OIDC + RAM Roles | Provide temporary Alibaba Cloud credentials |
| Docker Hub | Store versioned application images |
| Docker Compose | Run and update the application on ECS |

Terraform manages infrastructure. Application updates do not require
recreating ECS.

### Final Workflow

```text
Infrastructure Changes
    ↓
GitHub Actions → OIDC Authentication
    ↓
Terraform Validate → Plan → Approval → Apply

Application Changes
    ↓
GitHub Actions → Test → Docker Build
    ↓
Push to Docker Hub
    ↓
Deploy to ECS → Health Check
```

---

## Learning Objectives

### Infrastructure as Code

- Terraform workflow
- Resource dependencies and outputs
- Remote state and state locking
- Terraform modules when reuse is needed

### CI/CD

- GitHub Actions workflows
- OIDC authentication
- Least-privilege RAM Roles
- Pull request validation and deployment approval
- Image versioning and basic rollback

### Alibaba Cloud

- VPC
- VSwitch
- Security Group
- ECS
- EIP
- ALB
- OSS Backend

### Containerization

- Dockerfile
- Docker Build
- Docker Hub
- Docker Compose
- Port mapping and environment variables
- Container lifecycle

---

## Target Architecture

```text
                  Internet
                     |
                     v
                 Public ALB
                     |
                     v
                ECS Instance
                     |
                     v
              Docker Container
                     |
                     v
              Sample Application

ECS → EIP → Docker Hub

Terraform → OSS Remote State
```

### Initial Network Design

- ECS uses a VSwitch with public connectivity and an EIP.
- Configure the routing required for public outbound access.
- No NAT Gateway is planned for the initial version.
- ECS uses its EIP to pull images from Docker Hub.
- Users access the application through ALB.
- Restrict ECS application ports to the required ALB backend traffic.
- Prefer Cloud Assistant for administration.
- Restrict any temporary SSH access to a trusted source IP.
- Provision the VSwitches and availability zones required by ALB.

The initial version uses one ECS instance. It is not highly available,
and application updates may cause brief downtime.

---

## Repository Structure

```text
project/
├── terraform/
│   ├── bootstrap/          # OIDC, CI roles, remote-state infrastructure
│   └── sandbox/            # Network, ECS, and ALB
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       ├── provider.tf
│       └── backend.tf
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── compose.yml
├── scripts/
│   └── deploy.sh
└── .github/
    └── workflows/
        ├── infra.yml
        └── deploy.yml
```

Bootstrap and sandbox use separate Terraform states.

Do not commit credentials, private keys, Terraform state, saved plans,
or secret variable files. Commit the Terraform dependency lock file.

---

## Phase 1 - Build Core Network

### Goal

Provision networking resources using Terraform.

Resources:

- VPC
- VSwitches
- Security Group and rules

Terraform resources:

```text
alicloud_vpc
alicloud_vswitch
alicloud_security_group
```

### Expected Output

```text
Network and security rules ready
```

---

## Phase 2 - Deploy ECS

### Goal

Provision an ECS instance with an EIP.

Tasks:

- Choose the region, operating system, and instance size.
- Configure public outbound connectivity.
- Restrict inbound access.
- Verify administrative access through Cloud Assistant.
- Verify connectivity to Docker Hub.

### Expected Output

```text
ECS ready for container deployment
```

---

## Phase 3 - Install Docker

### Goal

Run a container manually before automating deployment.

Install:

- Docker Engine
- Docker Compose plugin

Test:

```bash
docker run -d --name nginx-test -p 80:80 nginx
```

Validate locally on ECS. For temporary browser testing through the EIP,
allow access only from a trusted source IP.

Remove the test container afterward.

Once verified, automate Docker installation through ECS initialization
configuration. Use initialization for server setup, not routine app releases.

### Expected Output

```text
Container running successfully on ECS
```

---

## Phase 4 - Configure ALB

### Goal

Expose the application through an Application Load Balancer.

Resources:

- Public ALB
- Server Group
- ECS backend registration
- Listener
- Health Check

Terraform resources include:

```text
alicloud_alb_load_balancer
alicloud_alb_server_group
alicloud_alb_listener
```

Learning Focus:

- Layer 7 load balancing
- Listener configuration
- Backend registration
- Health checks

Validate HTTP routing first. Add a domain and certificate for HTTPS
before handling real credentials or sensitive data.

### Expected Output

```text
ALB → ECS → Application
```

---

## Phase 5 - Build Sample Application

### Goal

Deploy a minimal containerized application without a database.

Recommended Stack:

- Python / Flask
- A production WSGI server such as Gunicorn to run Flask
- Docker Compose

Gunicorn runs the Python application inside the container; it is not
an additional cloud service.

Example response:

```json
{
  "message": "Hello from Alibaba Cloud",
  "hostname": "container-hostname",
  "environment": "sandbox",
  "version": "git-commit-sha"
}
```

Application requirements:

- Provide a `/health` endpoint.
- Expose the deployed version.
- Write logs to standard output and standard error.
- Keep secrets out of source code and images.
- Remain stateless for the initial milestone.

### Docker Hub

Use your own Docker Hub repository:

```text
docker.io/<username>/<application>:<git-commit-sha>
```

- Build images in GitHub Actions.
- Tag images with the Git commit SHA.
- Deploy a specific image digest.
- Use a scoped access token for pushes.
- For private repositories, use separate read-only pull credentials on ECS.
- Retain the previous deployed digest for rollback.

### Expected Output

```text
Versioned application reachable through ALB
```

---

## Phase 6 - Terraform Backend and CI Identity

### Goal

Prepare remote state and secure authentication before enabling CI/CD.

### OSS Backend

```hcl
terraform {
  backend "oss" {}
}
```

Requirements:

- Dedicated OSS state bucket
- Restricted access
- Encryption and versioning
- Configured and tested state locking using the supported backend mechanism

An OSS bucket alone does not configure state locking.

### OIDC Authentication

```text
GitHub Actions OIDC Token
    ↓
Alibaba Cloud RAM Role
    ↓
Temporary STS Credentials
    ↓
Terraform
```

Requirements:

- Restrict trust to the intended repository and branch or GitHub Environment.
- Configure matching audience and subject conditions.
- Use least-privilege permissions.
- Prefer separate plan and apply roles.
- Give application deployment only the permissions it needs.
- Avoid long-lived Alibaba Cloud AccessKeys in GitHub.

Bootstrap these resources once using an authorized administrator identity.
Bootstrap can also use Terraform; retain its state securely.

If earlier phases used local state, migrate it to the remote backend before CI/CD.

### Expected Output

```text
Remote state ready and GitHub Actions authenticating through OIDC
```

---

## Phase 7 - GitHub Actions CI/CD

### Infrastructure Workflow

Pull Request:

```text
Terraform Format Check
    ↓
Terraform Validate
    ↓
Terraform Plan for Trusted Changes
    ↓
Review
```

Merge to Main:

```text
Generate and Save Terraform Plan
    ↓
Approval
    ↓
Apply the Saved Plan
```

- Do not expose cloud credentials to untrusted pull request code.
- Protect plan artifacts because they can contain sensitive data.
- Serialize infrastructure operations and enable state locking.
- Use deployment approval protection where available for the repository.

### Application Workflow

```text
Git Push
    ↓
Application Tests
    ↓
Docker Build
    ↓
Push to Docker Hub
    ↓
Execute Deployment through Cloud Assistant
    ↓
ECS Pulls Image and Updates Container
    ↓
Health Check
```

- Wait for ECS initialization to complete before the first deployment.
- Check command completion and application health.
- Restore the previous image if an update fails.
- Report failed deployments even if rollback succeeds.
- Serialize application deployments.
- Do not run infrastructure apply for application-only changes.

### Expected Output

```text
Git push updates the application without recreating ECS
```

---

## Future Enhancements

These are not required for the initial milestone.

### RDS PostgreSQL

- Provision a database using Terraform.
- Connect through the RDS private endpoint.
- Start with a simple connection test.
- Add a small feature such as creating and listing messages.
- Manage schema changes through application migrations.

### OSS Application Storage

- Use a separate bucket from Terraform state.
- Store uploaded files or static assets.
- Grant application access through an ECS instance RAM Role.

### Other Improvements

- Infrastructure security scanning
- Additional environments
- Two ECS instances and rolling deployments
- Monitoring and centralized logs
- Private ECS networking with a planned outbound path
- Alibaba Cloud ACR if a regional registry becomes useful

Kubernetes remains outside the initial scope.

---

## Cost and Cleanup

ECS, EIP, ALB, OSS, and network traffic may incur charges.

- Review regional pricing before provisioning.
- Verify Docker Hub connectivity in the selected region.
- Add paid resources only when needed.
- Configure budget alerts.
- Review Terraform plans before applying changes.
- Destroy unused sandbox resources intentionally.
- Manage bootstrap and remote-state resources separately from sandbox cleanup.

---

## Resume Statement

Use after completing and verifying the project:

Built an end-to-end Infrastructure-as-Code and application deployment
pipeline using Terraform, GitHub Actions, Docker, and Alibaba Cloud.
Used OIDC-based authentication to provision VPC, ECS, Security Groups,
and ALB, with automated versioned container deployments through Docker Hub.

---

## Success Criteria

- [ ] Infrastructure is managed through Terraform.
- [ ] GitHub Actions authenticates to Alibaba Cloud using OIDC.
- [ ] Infrastructure changes follow plan, review, and apply.
- [ ] Terraform state is stored remotely with locking configured and tested.
- [ ] Application images are versioned and stored in Docker Hub.
- [ ] The application runs inside Docker on ECS.
- [ ] User traffic passes through ALB.
- [ ] Git push updates the application without recreating ECS.
- [ ] Failed deployments are detected and rollback is tested.
- [ ] No routine manual infrastructure changes are required after bootstrap.

PostgreSQL, application file storage, and monitoring are not required
to complete the initial milestone.
