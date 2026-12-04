# Alibaba Cloud IaC & CI/CD Project

> Status: Planning.
> A production-like learning project, not a production-ready platform.

---

## Personal Learning Goal

This project simulates the responsibilities of a Cloud Engineer / DevOps Engineer.

Focus Areas:

- Infrastructure as Code
- Secure Cloud Authentication
- CI/CD Automation
- Cloud Networking
- Object Storage
- Container Deployment
- Load Balancing
- Database Connectivity

The objective is to understand the complete deployment lifecycle without
introducing Kubernetes or unnecessary application complexity.

---

## Goal

Build a repeatable deployment platform using:

- Terraform
- GitHub Actions
- GitHub OIDC and Alibaba Cloud RAM Roles
- Docker and Docker Hub
- Two Alibaba Cloud ECS instances across availability zones
- Alibaba Cloud ALB
- Alibaba Cloud OSS for Terraform state and application images
- Alibaba Cloud RDS PostgreSQL

The final application is a simple shared notes board:

- View, add, and edit notes.
- Display a few static images from OSS.
- Show the serving instance and application version.

### Responsibilities

| Tool | Responsibility |
| --- | --- |
| Terraform | Provision and update cloud infrastructure |
| GitHub Actions | Run workflows and serialize Terraform operations |
| OIDC + RAM Roles | Provide temporary Alibaba Cloud credentials |
| Docker Hub | Store versioned application images |
| Docker Compose | Run the application on each ECS instance |
| Database initialization SQL | Create the initial notes table |

Infrastructure changes and application releases are separate workflows.
Updating application code does not require recreating ECS.

---

## Target Architecture

```text
                      User / Browser
                         |       |
              Page / API |       | Images via signed HTTPS URLs
                         v       v
                    Public ALB   OSS Image Bucket
                         |       (Private)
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
              Private DB Connection
                         |
                         v
                  RDS PostgreSQL
                     notes table

Both ECS Applications
    └── Instance RAM Role → OSS Image Bucket
        Generate short-lived signed URLs for the browser

Both ECS Instances
    └── EIPs → Docker Hub


Infrastructure Delivery (separate from application traffic)

GitHub Actions
    |
    +── Concurrency Control
    |
    └── OIDC / RAM Role → Terraform
                              |
                              +── Provision Cloud Resources
                              └── OSS State Bucket (Private)
```

### Initial Design

- Deploy two ECS instances across supported availability zones.
- Use small instance sizes appropriate for the application.
- Each ECS has an EIP and the routing needed for public outbound access.
- No NAT Gateway is planned.
- Public application traffic enters through ALB.
- Restrict ECS application ports to the required ALB backend traffic.
- Prefer Cloud Assistant for administration and deployment.
- Keep PostgreSQL accessible through its private endpoint only.
- Use two separate private OSS buckets: one for state and one for images.
- Grant the application access only to the image bucket.
- Serialize Terraform operations through GitHub Actions concurrency.

Multi-AZ initially applies to ECS and ALB. RDS availability depends on
the selected edition and deployment configuration.

Each ECS instance must be able to handle expected traffic independently.
Two ECS instances do not eliminate database or regional failure risks.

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
│   └── templates/
│       └── index.html
├── assets/
│   └── images/
├── database/
│   └── init.sql
├── compose.yml
├── scripts/
│   └── deploy.sh
└── .github/
    └── workflows/
        ├── infra.yml
        └── deploy.yml
```

Bootstrap and sandbox use separate state keys in the same state bucket.

Commit Terraform dependency lock files.
Do not commit credentials, private keys, state files, saved plans,
or secret variable files.

The dependency lock file, `.terraform.lock.hcl`, records provider dependencies.
It is not a state concurrency lock.

---

## Phase 1 - Bootstrap Authentication and Remote State

### Goal

Prepare authentication and remote state before deploying sandbox resources.

Create through Terraform:

- GitHub OIDC Provider in Alibaba Cloud RAM
- CI RAM Roles and permission policies
- Private OSS bucket for Terraform state

### First-Time Setup

```text
Authorized Administrator Identity
    ↓
Run Bootstrap Terraform Locally
    ↓
Create OIDC, RAM Roles, and OSS State Bucket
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
Bootstrap itself can be managed through Terraform; individual cloud resources
do not need to be created manually in the console.

### Authentication

```text
GitHub Actions OIDC Token
    ↓
RAM Validates Issuer, Audience, and Subject
    ↓
Assume RAM Role
    ↓
Temporary STS Credentials
```

Requirements:

- Restrict trust to the intended repository and branch or GitHub Environment.
- Keep audience and subject conditions consistent with the workflow.
- Grant `id-token: write` only to jobs that need OIDC.
- Use least-privilege permissions.
- Prefer separate plan, apply, and application deployment roles.
- Avoid long-lived Alibaba Cloud AccessKeys in GitHub.
- Do not let routine sandbox deployment modify its own CI permissions.

### Remote State

- Enable OSS encryption and versioning.
- Restrict access to state.
- Use separate state keys for bootstrap and sandbox.
- Keep backend resources outside routine sandbox teardown.
- Retain previous state versions for recovery.

### Concurrency and State Locking

This project does not deploy TableStore and therefore does not enable
the OSS backend's TableStore-based state locking.

Instead, Terraform workflows use GitHub Actions concurrency:

```yaml
concurrency:
  group: terraform-sandbox
  cancel-in-progress: false
```

- Place this at workflow level to cover the plan-to-apply workflow.
- Use the same group for all workflows operating on the same state.
- Use different groups for independent states and workloads.
- Do not automatically cancel an active apply.
- After bootstrap, run routine sandbox Terraform operations only through Actions.
- Do not run local operations against the same state while Actions is active.

Concurrency prevents overlapping runs in the same repository and group.
It does not protect against operations from another repository or computer.
OSS versioning helps recovery but does not replace state locking.

For comparison, Terraform's S3 backend supports native S3 lock files through
`use_lockfile = true`. The current OSS backend documents TableStore-based
locking; the S3 setting cannot be applied to the OSS backend.

### Expected Output

```text
OIDC authentication working
Remote state ready
Terraform workflow concurrency configured
```

---

## Phase 2 - Terraform Variables and Core Network

### Goal

Prepare environment configuration and deploy networking through GitHub Actions.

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

Infrastructure CI/CD begins in this phase:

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

- Do not expose cloud credentials to untrusted pull request code.
- Protect plan artifacts because they can contain sensitive data.
- Serialize operations against the same state.
- Configure deployment approval protection where available.
- Regenerate and review a plan if it becomes stale.

### Expected Output

```text
Repeatable environment configuration and multi-AZ network ready
```

---

## Phase 3 - Prepare OSS Static Images

### Goal

Prepare a few static images for the application without adding upload features.

### Infrastructure — Terraform

- Create a private OSS bucket for application images.
- Keep it separate from the Terraform state bucket.
- Enable encryption and block anonymous public access.
- Prepare an ECS instance RAM Role with read access to application images only.

### Image Deployment

- Store a few small project-owned images in `assets/images`.
- Upload them through a GitHub Actions job using OIDC.
- Grant the asset deployment role only the required bucket permissions.
- Verify that the uploaded objects exist.

When the application is ready, it will generate short-lived signed HTTPS URLs
using credentials supplied by the ECS instance RAM Role.

The browser loads images directly from OSS using these URLs.
Generate browser-facing URLs using the public OSS endpoint, not an internal endpoint.

Never send permanent cloud credentials to the browser.

User uploads, image processing, and CDN configuration are outside scope.

### Expected Output

```text
Private application image bucket ready with sample images
```

---

## Phase 4 - Deploy ECS and Install Docker

### Goal

Provision two ECS instances and prepare them for container deployment.

Resources and configuration:

- Two ECS instances across availability zones
- EIPs and outbound connectivity
- Instance RAM Roles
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

## Phase 5 - Configure ALB

### Goal

Route public traffic to both ECS instances.

Resources:

- Public ALB across supported availability zones
- Server Group
- ECS backend registrations
- Listener
- Health Check

Validate routing using test containers first.

Add a domain, certificate, and HTTPS listener before handling
real credentials or sensitive data.

### Expected Output

```text
ALB routes traffic to healthy ECS backends
```

---

## Phase 6 - Build the Sample Application

### Goal

Build a minimal application before adding database functionality.

Stack:

- Python / Flask
- Gunicorn to run Flask inside the container
- Plain HTML templates
- Docker Compose

Gunicorn runs inside the application container; it is not an additional
cloud service.

Initial page:

- Display a greeting.
- Display images stored in OSS.
- Show the serving instance and application version.

Requirements:

- Provide a `/health` endpoint.
- Write logs to standard output and standard error.
- Keep secrets out of source code and images.
- Keep persistent application data outside containers.
- Use the ECS instance RAM Role to access the image bucket.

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
The application runs on both ECS instances and displays OSS images
```

---

## Phase 7 - Complete Application CI/CD

### Goal

Automate application delivery separately from infrastructure changes.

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

Serialize application releases using a separate concurrency group:

```yaml
concurrency:
  group: application-sandbox
  cancel-in-progress: false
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

Check command completion and application health before reporting success.
Avoid running infrastructure changes affecting ECS or ALB during an application rollout.

If an update fails, stop the rollout, restore the previous image
where needed, and report the deployment as failed.

Application-only changes do not require an infrastructure apply.

### Expected Output

```text
Git push updates the application without recreating ECS
```

---

## Phase 8 - Add PostgreSQL and Shared Notes

### Goal

Extend the application into a simple shared notes board.

### Infrastructure — Terraform

- Provision an RDS PostgreSQL instance.
- Create a database and application account.
- Configure permissions and private access from both ECS instances.
- Configure backups and supported deletion protection.

Start with an affordable edition. Review database multi-AZ options
and their cost separately from the ECS design.

Keep credentials out of Git and container images.
If Terraform manages passwords, treat the resulting state as sensitive.

### Database Initialization

Store a small initialization script in `database/init.sql`.

Create one `notes` table:

| Column | Purpose |
| --- | --- |
| id | Unique note identifier |
| content | Note text |
| updated_at | Last update time |

Initialization process:

1. Verify private database connectivity from ECS.
2. Execute the script from one ECS instance through the deployment workflow.
3. Use a controlled initialization identity to create the table and grant permissions.
4. Use `CREATE TABLE IF NOT EXISTS` so the initial script can be rerun.
5. Verify the table before deploying the database-backed application.

Give the runtime account only the permissions required to read, add,
and edit notes.

No migration framework is required for the initial schema.
`CREATE TABLE IF NOT EXISTS` does not update an existing table's structure.

### Simple Application

Features:

- List shared notes.
- Add a note.
- Edit a note.
- Display OSS images.
- Show the serving instance and application version.

Example page:

```text
Shared Notes Board
-------------------------------
[Logo from OSS]

New note:
[ Hello from Alibaba Cloud   ]
[ Save ]

Saved notes:
- Terraform deployment works!  [Edit]
- Hello from ECS               [Edit]

Served by: ecs-a
Version: abc1234
```

Use Flask templates and plain HTML forms.
No separate frontend framework is required.

Both ECS instances use the same PostgreSQL database.
For simultaneous edits, the last saved update wins.

Use parameterized SQL queries and validate note input.

Authentication, real-time collaboration, and file uploads are outside scope.
Restrict demo access to trusted sources because editing has no login protection.

### Validation

- Both ECS instances connect through the RDS private endpoint.
- Notes created through one instance are visible through the other.
- Notes can be edited successfully.
- Notes persist after container replacement.
- Initialization and deployment checks report database errors explicitly.

### Expected Output

```text
Shared notes application with OSS images
Two ECS instances sharing persistent data in PostgreSQL
```

---

## Cost and Cleanup

ECS, EIPs, ALB, RDS, OSS, and network traffic may incur charges.
TableStore is not provisioned in this project.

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
Docker, and Alibaba Cloud. Implemented OIDC-based authentication, OSS remote
state, serialized infrastructure workflows, multi-AZ ECS hosting behind ALB,
and automated deployments for a PostgreSQL-backed shared notes application
with OSS static images.

---

## Success Criteria

- [ ] OIDC and remote state are configured before sandbox deployment.
- [ ] Infrastructure is managed through Terraform and GitHub Actions.
- [ ] Environment inputs and backend configuration are clearly separated.
- [ ] OSS state encryption and versioning are enabled.
- [ ] Terraform workflows use concurrency to prevent overlapping runs against the same state.
- [ ] The absence of backend state locking is documented.
- [ ] Application images and Terraform state use separate OSS buckets.
- [ ] Static images are uploaded through the deployment workflow.
- [ ] Two ECS instances run across availability zones.
- [ ] Versioned container images are stored in Docker Hub.
- [ ] Application traffic passes through ALB.
- [ ] The application displays images from OSS.
- [ ] Application updates deploy one instance at a time.
- [ ] Failed deployments are detected and rollback is tested.
- [ ] RDS PostgreSQL is accessible privately from both ECS instances.
- [ ] Database initialization creates the notes table automatically.
- [ ] Users can list, add, and edit shared notes.
- [ ] Notes persist after application updates.
- [ ] No routine manual infrastructure changes are required after bootstrap.
