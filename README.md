# Alibaba Cloud IaC & CI/CD Project
> A production-like learning project, not a production-ready platform.

---

## Personal Learning Goal

This project simulates the responsibilities of a Cloud Engineer / DevOps Engineer.

Focus Areas:

- Infrastructure as Code
- Secure Cloud Authentication
- CI/CD Automation
- Cloud Networking
- Container Deployment
- Load Balancing
- Database Connectivity

The objective is to understand the complete deployment lifecycle without
introducing Kubernetes.

---

## Goal

Build a repeatable deployment platform using:

- Terraform
- GitHub Actions
- GitHub OIDC and Alibaba Cloud RAM Roles
- Docker and Docker Hub
- Two Alibaba Cloud ECS instances across availability zones
- Alibaba Cloud ALB
- Alibaba Cloud OSS for Terraform state
- Alibaba Cloud TableStore for Terraform state locking
- Alibaba Cloud RDS PostgreSQL

### Responsibilities

| Tool | Responsibility |
| --- | --- |
| Terraform | Provision and update cloud infrastructure |
| GitHub Actions | Run infrastructure and application workflows |
| OIDC + RAM Roles | Provide temporary Alibaba Cloud credentials |
| Docker Hub | Store versioned application images |
| Docker Compose | Run the application on each ECS instance |
| Application migrations | Create and update database tables |

Infrastructure changes and application releases are separate workflows.
Updating application code does not require recreating ECS.

---

## Target Architecture

```text
                       Internet
                           |
                           v
                       Public ALB
                           |
               +-----------+-----------+
               |                       |
        Availability Zone A     Availability Zone B
               |                       |
             ECS A                   ECS B
               |                       |
        Docker Application      Docker Application
               |                       |
               +-----------+-----------+
                           |
                    Private Connection
                           |
                           v
                    RDS PostgreSQL

ECS A / ECS B → EIPs → Docker Hub

Terraform → OSS State + TableStore Locking
```

### Initial Design

- Create two ECS instances in different supported availability zones.
- Use small instance sizes appropriate for the application.
- Each ECS has an EIP and the routing needed for public outbound access.
- No NAT Gateway is planned.
- Public application traffic enters through ALB.
- Restrict ECS application ports to the required ALB backend traffic.
- Prefer Cloud Assistant for administration and deployment.
- Keep PostgreSQL accessible through its private endpoint only.
- OSS is used only for Terraform state.

Multi-AZ initially applies to ECS and ALB. RDS availability depends on
the selected edition and deployment configuration.

Two small ECS instances do not automatically guarantee high availability.
Each instance must have enough capacity to serve the application alone.

---

## Repository Structure

```text
project/
├── terraform/
│   ├── bootstrap/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── provider.tf
│   │   ├── bootstrap.tfvars.example
│   │   └── backend.bootstrap.hcl.example
│   └── sandbox/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       ├── provider.tf
│       ├── backend.tf
│       ├── sandbox.tfvars.example
│       └── backend.sandbox.hcl.example
├── app/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── migrations/
├── compose.yml
├── scripts/
│   └── deploy.sh
└── .github/
    └── workflows/
        ├── infra.yml
        └── deploy.yml
```

Bootstrap and sandbox use separate state keys.

Commit Terraform dependency lock files.
Do not commit credentials, private keys, state files, saved plans,
or secret variable files.

---

## Phase 1 - Bootstrap Authentication and Remote State

### Goal

Prepare everything GitHub Actions needs before deploying application infrastructure.

Create through Terraform:

- GitHub OIDC Provider in Alibaba Cloud RAM
- CI RAM Roles and permission policies
- Private OSS bucket for Terraform state
- TableStore instance and locking table

### First-Time Setup

```text
Authorized Administrator Identity
    ↓
Run Bootstrap Terraform Locally
    ↓
Create OIDC, RAM Roles, OSS, and TableStore
    ↓
Migrate Bootstrap State to OSS
    ↓
Configure GitHub Actions
    ↓
Deploy Sandbox Resources through OIDC
```

The first bootstrap run uses local state because the backend does not exist yet.
After creating it, configure the OSS backend and migrate the bootstrap state.

Keep local state secure during this process. Do not commit it.

### Authentication

```text
GitHub Actions OIDC Token
    ↓
RAM Validates Issuer, Audience, and Subject
    ↓
Assume RAM Role
    ↓
Temporary STS Credentials
    ↓
Terraform
```

Requirements:

- Restrict trust to the intended repository and branch or GitHub Environment.
- Use least-privilege permissions.
- Prefer separate plan, apply, and application deployment roles.
- Avoid long-lived Alibaba Cloud AccessKeys in GitHub.
- Do not let routine sandbox deployment modify its own CI permissions.

### Remote State

- Enable OSS encryption and versioning.
- Restrict access to state and locking resources.
- Configure TableStore locking and verify it works.
- Use separate keys for bootstrap and sandbox state.
- Keep backend resources outside routine sandbox teardown.

### Expected Output

```text
OIDC authentication working
Remote state and locking ready
```

---

## Phase 2 - Terraform Variables and Core Network

### Goal

Prepare environment configuration and provision networking through GitHub Actions.

### Variable Files

Use `sandbox.tfvars` for non-secret infrastructure inputs.

Example:

```hcl
project_name = "alibaba-devops-lab"
environment  = "sandbox"
region       = "<selected-region>"

availability_zones = [
  "<zone-a>",
  "<zone-b>",
]

ecs_instance_type = "<supported-instance-type>"
```

Validate instance availability in both zones before choosing a type.

Use a separate backend configuration file for:

- OSS bucket and region
- State prefix and key
- TableStore endpoint and locking table

Backend configuration does not read values from `tfvars`.

Example commands from the sandbox directory:

```bash
terraform init -backend-config=backend.sandbox.hcl
terraform plan -var-file=sandbox.tfvars -out=tfplan
terraform apply tfplan
```

Do not pass `-var-file` again when applying a saved plan.

Non-secret environment configuration may be committed.
Keep secrets in protected secret storage, not in committed `tfvars`
or backend configuration files.

### Network Resources

- VPC
- VSwitches across two availability zones
- Security Groups and rules

### Expected Output

```text
Repeatable environment configuration and multi-AZ network ready
```

---

## Phase 3 - Deploy ECS and Install Docker

### Goal

Provision two ECS instances and prepare them for container deployment.

Resources and configuration:

- Two ECS instances across availability zones
- EIPs and outbound connectivity
- Required instance RAM Roles
- Docker Engine and Docker Compose
- Restricted inbound access

Use ECS initialization configuration to install Docker automatically.

Validate:

- Initialization completes successfully.
- Cloud Assistant can execute administrative commands.
- Both instances can pull images from Docker Hub.
- A test container runs on each instance.

Remove test containers before deploying the application.

### Expected Output

```text
Two ECS instances ready for application deployment
```

---

## Phase 4 - Configure ALB

### Goal

Route public traffic to both ECS instances.

Resources:

- Public ALB across supported availability zones
- Server Group
- ECS backend registrations
- Listener
- Health Check

Validate HTTP routing first.

Add a domain, certificate, and HTTPS listener before handling
real credentials or sensitive data.

### Expected Output

```text
ALB routes traffic to healthy ECS backends
```

---

## Phase 5 - Build the Sample Application

### Goal

Start with a minimal application before adding database functionality.

Stack:

- Python / Flask
- Gunicorn to run Flask inside the container
- Docker Compose

Example response:

```json
{
  "message": "Hello from Alibaba Cloud",
  "hostname": "container-hostname",
  "environment": "sandbox",
  "version": "git-commit-sha"
}
```

Requirements:

- Provide a `/health` endpoint.
- Expose the deployed version.
- Write logs to standard output and standard error.
- Keep secrets out of source code and images.
- Keep application state outside individual containers.

### Docker Hub

```text
docker.io/<username>/<application>:<git-commit-sha>
```

- Tag images with the Git commit SHA.
- Deploy by image digest.
- Use a scoped access token for pushes.
- For private repositories, use separate read-only pull credentials on ECS.
- Keep the previous image digest for rollback.

### Expected Output

```text
The same application image runs on both ECS instances
```

---

## Phase 6 - Complete Application CI/CD

Infrastructure CI/CD starts in Phase 2.
This phase adds automated application delivery.

### Infrastructure Workflow

```text
Pull Request
    ↓
Format Check → Validate → Plan for Trusted Changes
    ↓
Review

Merge to Main
    ↓
Generate and Save Plan
    ↓
Approval
    ↓
Apply the Saved Plan
```

- Do not give cloud credentials to untrusted pull request code.
- Protect plan artifacts because they can contain sensitive data.
- Use state locking and serialize infrastructure operations.
- Configure deployment approval protection where available.

### Application Workflow

```text
Git Push
    ↓
Test Application
    ↓
Build Image and Push to Docker Hub
    ↓
Deploy through Cloud Assistant
    ↓
Health Checks through ALB
```

For updates, deploy one ECS instance at a time:

1. Verify the other instance is healthy.
2. Remove the target from traffic and allow connections to drain.
3. Pull and start the new image.
4. Verify local readiness.
5. Return the target to ALB and wait until healthy.
6. Repeat for the second instance.

The first deployment uses a bootstrap path because no previous
healthy application version exists.

If an update fails, stop the rollout, restore the previous image
where needed, and report the deployment as failed.

### Expected Output

```text
Git push updates the application without recreating ECS
```

---

## Phase 7 - Add RDS PostgreSQL

### Goal

Extend the application with a small database-backed feature.

Terraform provisions:

- RDS PostgreSQL instance
- Database and application account
- Required private network access configuration
- Backup settings and supported deletion protection

Start with an affordable edition. Review multi-AZ database options
and their cost separately from the ECS design.

### Application Integration

1. Verify private connectivity from both ECS instances.
2. Inject database connection settings securely.
3. Run a simple `SELECT 1` connection test.
4. Add a feature for creating and listing messages.
5. Manage table changes through application migrations.

Run each migration once per release, not independently on both ECS instances.
Use backward-compatible schema changes for rolling deployments.

Keep database credentials out of Git and images.
If Terraform manages passwords, treat the resulting state as sensitive.

Application rollback does not automatically undo database migrations.

### Expected Output

```text
Both application instances share data through private RDS connectivity
```

---

## Cost and Cleanup

ECS, EIPs, ALB, RDS, OSS, TableStore, and network traffic may incur charges.

- Review regional prices before provisioning.
- Verify Docker Hub connectivity in the selected region.
- Choose small but sufficient instance sizes.
- Configure budget alerts.
- Review destructive Terraform plans carefully.
- Back up required database data before teardown.
- Destroy sandbox resources separately from bootstrap resources.
- Retain the state backend until all dependent infrastructure is managed safely.

---

## Resume Statement

Use after completing and verifying the project:

Built an end-to-end IaC and CI/CD platform using Terraform, GitHub Actions,
Docker, and Alibaba Cloud. Implemented OIDC-based cloud authentication,
remote state management, multi-AZ ECS application hosting behind ALB,
and automated container deployments with private PostgreSQL connectivity.

---

## Success Criteria

- [ ] OIDC and remote state are configured before sandbox deployment.
- [ ] Infrastructure is managed through Terraform and GitHub Actions.
- [ ] Environment inputs and backend configuration are clearly separated.
- [ ] Terraform state locking is configured and tested.
- [ ] Two ECS instances run across availability zones.
- [ ] Versioned images are stored in Docker Hub.
- [ ] Application traffic passes through ALB.
- [ ] Application updates deploy one instance at a time.
- [ ] Failed deployments are detected and rollback is tested.
- [ ] RDS PostgreSQL is accessible privately from both ECS instances.
- [ ] Database migrations run through a controlled release step.
- [ ] No routine manual infrastructure changes are required after bootstrap.
