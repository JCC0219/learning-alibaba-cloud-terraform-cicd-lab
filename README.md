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

The final application is a simple shared notes board where users can
view, add, and edit notes.

### Responsibilities

| Tool | Responsibility |
| --- | --- |
| Terraform | Provision and update cloud infrastructure |
| GitHub Actions | Run infrastructure and application workflows |
| OIDC + RAM Roles | Provide temporary Alibaba Cloud credentials |
| Docker Hub | Store versioned application images |
| Docker Compose | Run the application on each ECS instance |
| Database initialization SQL | Create the initial notes table |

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
                       notes table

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

Each ECS instance must have enough capacity to serve the application alone.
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

Bootstrap and sandbox use separate Terraform states.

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
- Keep the workflow's audience and subject consistent with the trust policy.
- Grant `id-token: write` only to jobs that need OIDC authentication.
- Use least-privilege permissions.
- Prefer separate plan, apply, and application deployment roles.
- Avoid long-lived Alibaba Cloud AccessKeys in GitHub.
- Do not let routine sandbox deployment modify its own CI permissions.

### Remote State

- Enable OSS encryption and versioning.
- Restrict access to state and locking resources.
- Configure TableStore locking and verify it works.
- Use separate state keys for bootstrap and sandbox.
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

Infrastructure CI/CD begins in this phase.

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

Validate routing using test containers first.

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

Gunicorn is the application server inside the container, not an additional
cloud service.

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
- Keep persistent application data outside individual containers.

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

Serialize application deployments. Check Cloud Assistant command completion
and application health before reporting success.

If an update fails, stop the rollout, restore the previous image
where needed, and report the deployment as failed.

### Expected Output

```text
Git push updates the application without recreating ECS
```

---

## Phase 7 - Add PostgreSQL and Shared Notes

### Goal

Connect the application to RDS PostgreSQL and build a simple shared notes board.

### Infrastructure — Terraform

- Provision an RDS PostgreSQL instance.
- Create a database and application account.
- Configure database permissions and private access from both ECS instances.
- Configure backups and supported deletion protection.
- Keep credentials out of Git and container images.

Start with an affordable edition. Review database multi-AZ options
and their cost separately from the ECS design.

If Terraform manages passwords, treat the resulting state as sensitive.

### Database Initialization

Store a small initialization script in `database/init.sql`.

The script creates one `notes` table:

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
5. Verify the table exists before deploying the database-backed application.

The runtime application account needs only the required data-access permissions.

No migration framework is required for the initial schema.
`CREATE TABLE IF NOT EXISTS` does not update an existing table's structure.

### Simple Application

Use Flask templates and plain HTML forms.
No separate frontend framework is required.

Features:

- List shared notes.
- Add a note.
- Edit a note.
- Display the serving instance and application version.

Example page:

```text
Shared Notes Board
-------------------------------

New note:
[ Hello from Alibaba Cloud   ]
[ Save ]

Saved notes:
- Terraform deployment works!  [Edit]
- Hello from ECS               [Edit]

Served by: ecs-a
Version: abc1234
```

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
Shared notes application behind ALB
Two ECS instances sharing persistent data in PostgreSQL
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
remote state management, multi-AZ ECS hosting behind ALB, and automated
container deployments for a shared notes application backed by PostgreSQL.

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
- [ ] Database initialization creates the notes table automatically.
- [ ] Users can list, add, and edit shared notes.
- [ ] Notes persist after application updates.
- [ ] No routine manual infrastructure changes are required after bootstrap.
