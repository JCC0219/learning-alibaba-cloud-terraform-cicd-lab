# Highly Available Web Platform on Alibaba Cloud — Terraform & GitHub Actions

> Status: Planning.
> A production-like learning project, not a production-ready platform.

Provision and operate a complete, production-like Alibaba Cloud environment
built on the classic **highly available three-tier ECS architecture**
(public ALB → private ECS across two zones → private RDS, with NAT Gateway
egress), delivered end-to-end through **Terraform** and **GitHub Actions**.

---

## Personal Learning Goal

The main goal is to learn **Terraform** the way it is used in production
teams, on a small but realistic Alibaba Cloud architecture.

The application is deliberately simple. It only exists so the infrastructure
has something real to run. Everything that is not Terraform is kept to the
minimum needed to make the system work.

Terraform focus areas:

- Providers, version pinning, and the dependency lock file
- Remote state, state locking, and state migration
- Variables, validation, locals, outputs, and data sources
- `count`, `for_each`, `dynamic` blocks, and resource references
- `templatefile` for instance initialization
- `lifecycle` rules: `prevent_destroy`, `create_before_destroy`, `ignore_changes`
- Sensitive values and why state is sensitive
- Modules and refactoring with `moved` blocks
- `import` blocks and `terraform state` commands
- Drift detection, `check` blocks, and `terraform test`
- Plan / approve / apply through CI with OIDC (no long-lived keys)

Supporting cloud topics (learned through what Terraform builds):

- Tiered VPC networking, private compute, and NAT egress
- Load balancing across availability zones
- Object storage and least-privilege RAM roles
- Private managed database connectivity

Kubernetes, complex application features, and a full observability stack
are out of scope.

---

## Goal

Use Terraform and GitHub Actions to deliver a complete, production-like set
of Alibaba Cloud resources that follows the common highly available ECS web
architecture pattern:

| Layer | Pattern | Resources |
| --- | --- | --- |
| Edge | Single public entry point with TLS termination | ALB across two zones, HTTPS listener |
| Compute | Stateless, private, multi-AZ application tier | Two ECS instances, no public IPs, Docker |
| Egress | Outbound-only internet access | NAT Gateway, SNAT, EIP |
| Data | Private managed database | RDS PostgreSQL |
| Storage | Private object storage with signed access | OSS image bucket |
| Identity | Keyless CI authentication, least privilege | GitHub OIDC, RAM roles |
| State | Shared remote state with locking | OSS state bucket, TableStore |
| Delivery | Reviewed infrastructure changes, separate app releases | GitHub Actions, Docker Hub, Cloud Assistant |

Everything is created through Terraform and deployed through GitHub Actions.
No routine manual changes in the console.

The final application is a simple shared notes board:

- View, add, and edit notes.
- Display a static image from OSS.
- Show the serving instance and application version.

---

## How to Use This README

1. Read **Glossary**, **Goal**, and **Target Architecture** first. Draw the
   diagrams yourself on paper until you can explain every arrow.
2. Do the phases in order. Each phase builds on the previous one.
3. In every phase, finish the **Terraform You Will Learn** list and the
   **Break It on Purpose** exercises before moving on.
4. Destroy the sandbox at the end of each study session to save cost
   (keep bootstrap).
5. Write half a page of notes per phase: what you built, what broke,
   how you fixed it.

---

## Before You Start

One-time setup before Phase 1. No cloud resources are created here.

GitHub repository settings:

- [x] `.gitignore` excludes `.terraform/`, `*.tfstate*`, plan files,
      `*.tfvars` (except `*.tfvars.example`), and `.env`.
- [x] Environment `sandbox`: required reviewer = yourself (self-review
      allowed), admin bypass off, deployment branches = selected branch
      `main` (not "Protected branches only"), no secrets or variables yet.
- [x] Actions → General: require approval for all external contributors;
      default workflow permissions = read-only; do not allow Actions to
      create or approve PRs.
- [ ] Settings → Branches: protect `main` so changes require a pull request
      (do this before Phase 2).

Alibaba Cloud account:

- [x] Region and zones chosen (examples use `cn-shanghai`, zones
      `cn-shanghai-m` and `cn-shanghai-n`). No custom domain, so no ICP filing.

Warm-up (10 minutes, recommended for first-time GitHub Actions users):

```yaml
# .github/workflows/hello.yml
on: push                      # when: every push
jobs:
  hello:
    runs-on: ubuntu-latest    # where: a temporary GitHub-hosted Linux machine
    steps:
      - run: echo "Hello"     # what: run this command
```

Push it, open the **Actions** tab, and read the run log. Delete the file afterwards.

Two rules for every workflow in this project:

- Trigger pull request workflows with `on: pull_request`.
  Never use `pull_request_target`: it gives fork PRs your secrets and
  ignores the fork approval setting.
- Always use `runs-on: ubuntu-latest`. Never use self-hosted runners.

---

## Daily Workflow

From Phase 2 onward, every change goes through a branch and a pull request:

```bash
git checkout -b phase2-network        # 1. new branch
# ... edit code ...
git add . ; git commit -m "Add VPC"
git push -u origin phase2-network     # 2. push the branch
# 3. open a PR on GitHub → read the plan comment → merge
# 4. approve the apply job in the Actions tab
```

A typical study session:

```text
Run infra.yml (apply, approve)  →  study and practice  →  run destroy.yml (approve)
```

Bootstrap resources are never destroyed between sessions.

---

## Glossary

| Term | Meaning in this project |
| --- | --- |
| Region / Zone | A region is a geographic location; a zone is an independent data center inside it. Two zones = survive one data center failure. |
| VPC | Your private network in Alibaba Cloud. |
| VSwitch | A subnet inside the VPC, tied to one zone. |
| Security group | A firewall attached to resources; decides which traffic is allowed in and out. |
| ECS | A virtual machine. |
| ALB | Application Load Balancer; the only public entry point; spreads traffic over both ECS. |
| NAT Gateway / SNAT | Lets private ECS reach the internet (outbound only) through one public IP (EIP). |
| EIP | Elastic IP; a public IP address you can attach to a resource. |
| RDS | Managed PostgreSQL database. |
| OSS | Object storage (files, images, Terraform state). |
| TableStore | NoSQL table service; used here only for the Terraform state lock. |
| RAM role | An Alibaba Cloud identity with permissions, assumed temporarily instead of using passwords or keys. |
| OIDC | Lets GitHub Actions prove "I am this repo" to Alibaba Cloud and get temporary credentials (STS) without stored keys. |
| Cloud Assistant | Runs commands on ECS from the API; replaces SSH. |
| State | Terraform's record of what it created. Contains sensitive values. |
| State lock | Prevents two Terraform runs from changing the same state at once. |
| Plan / Apply | Plan shows what will change; apply makes the change. |
| Drift | Real infrastructure differs from the code (for example, a manual console change). |
| GitHub Environment | A protected deployment target (`sandbox`) with approval rules and its own secrets. |

---

## What Terraform Manages — and What It Does Not

Rule of thumb: **Terraform manages things that exist (resources).
Processes that happen (builds, releases, uploads, schema changes) belong
to other tools.** If something changes on every release, it does not
belong in Terraform.

| Item | Owner | Why |
| --- | --- | --- |
| VPC, VSwitches, NAT, EIP, security groups | Terraform | Core infrastructure |
| ECS, ALB, RDS instance, DB account | Terraform | Core infrastructure |
| OSS buckets, TableStore, RAM roles, OIDC provider | Terraform | Core infrastructure |
| Docker installation on ECS | Terraform passes a `templatefile` user-data script; ECS runs it at first boot | Terraform delivers the script, it does not run it |
| Uploading images to OSS | GitHub Actions (`ossutil`) | File content is not infrastructure |
| Building and pushing the Docker image | GitHub Actions | Build process |
| Deploying / updating the application | GitHub Actions + Cloud Assistant | A release must not recreate ECS |
| Creating the `notes` table | `database/init.sql` run by the deploy workflow | Schema belongs to the application |
| Secret values (DB password, Docker Hub tokens) | GitHub secrets (repository and `sandbox` environment) | Never committed; DB password passed to Terraform as a sensitive variable |

Infrastructure changes and application releases are separate workflows.
Updating application code does not require a Terraform apply.

---

## Terraform Learning Map

| Phase | Builds | Terraform features learned |
| --- | --- | --- |
| 1. Bootstrap | OIDC, RAM roles, OSS state bucket, TableStore lock | Providers, `required_providers`, local → remote state (`-migrate-state`), state locking, `force-unlock`, outputs |
| 2. Network + CI | VPC, VSwitches, NAT, SNAT, security groups, `infra.yml` | `variable` + `validation`, `.tfvars`, `locals` (tags, naming), `for_each` over zones, `data` sources, saved plans |
| 3. OSS images | Image bucket, bucket policy, ECS RAM role | `jsonencode` for policies, `lifecycle { prevent_destroy }` |
| 4. ECS | Two private ECS instances | `templatefile`, `count` vs `for_each`, `depends_on`, `ignore_changes`, `-replace` |
| 5. ALB | ALB, self-signed certificate, HTTPS listener, server group | Multiple providers (`tls` + `alicloud`), `dynamic` blocks, cross-resource references, `create_before_destroy`, outputs |
| 6. Application | Flask container | Tags as the contract between Terraform and CI (deploy finds ECS by tag, not by reading state) |
| 7. App CI/CD | `deploy.yml`, rolling deploy | Why application releases must not need a Terraform apply |
| 8. RDS | RDS PostgreSQL, database, account | `sensitive` variables and outputs, secrets in state, `TF_VAR_*` |
| 9. Operate | SLS, alarms, modules refactor, drift check, tests, rebuild | `module`, `moved`, `import`, `terraform state` commands, `plan -refresh-only`, `check` blocks, `terraform test`, destroy and recreate |

Every phase has a **Terraform You Will Learn** list, and most phases end with
a **Break It on Purpose** exercise. Understanding how Terraform reacts to
mistakes is the most valuable part of the project.

---

## Target Architecture

The architecture is described in three views: runtime traffic (data plane),
outbound egress, and delivery (control plane). CIDRs are examples.

### 1. Runtime Traffic — Data Plane

```text
                  Users / Browser
                    |         |
   (1) HTTPS :443   |         |  (4) HTTPS GET with short-lived signed URL
       page / API   |         v
                    |   +-------------------------------------+
                    |   | OSS bucket: <app>-images            |
                    |   | private, SSE, block public access   |
                    |   +------------------^------------------+
                    |                      |
+-------------------|----------------------|-----------------------+
| VPC 10.0.0.0/16   |                      | (3) internal endpoint |
|                   v                      |     ECS instance role |
|  +--------------------------------+      |     (no NAT needed)   |
|  | ALB (internet-facing)          |      |                       |
|  | default ALB DNS name           |      |                       |
|  | :80 -> redirect to HTTPS       |      |                       |
|  | :443 TLS self-signed -> group  |      |                       |
|  | health check GET /health       |      |                       |
|  | vsw-alb-a      |  vsw-alb-b    |      |                       |
|  +-------+---------------+--------+      |                       |
|          |               |               |                       |
|          | (2) :8000     | (2) :8000     |                       |
|          | sg-app allows | sg-alb only   |                       |
|  Zone A  v               v  Zone B       |                       |
|  +-----------------+  +------------------v-+                     |
|  | vsw-app-a       |  | vsw-app-b          |                     |
|  | ECS A           |  | ECS B              |                     |
|  | no public IP    |  | no public IP       |                     |
|  | Gunicorn+Flask  |  | Gunicorn+Flask     |                     |
|  +--------+--------+  +---------+----------+                     |
|           |                     |                                |
|           +------(5) :5432------+                                |
|                      |                                           |
|                      v                                           |
|  +---------------------------------------------+                 |
|  | vsw-db-a / vsw-db-b                         |                 |
|  | RDS PostgreSQL, private endpoint only       |                 |
|  | whitelist: app VSwitch CIDRs                |                 |
|  | primary (+ optional HA standby in zone B)   |                 |
|  | table: notes                                |                 |
|  +---------------------------------------------+                 |
+------------------------------------------------------------------+
```

1. Browsers reach only the ALB, over HTTPS on its default DNS name.
   TLS terminates at ALB. ECS and RDS have no public addresses.
2. ALB forwards to the app port; `sg-app` allows it only from `sg-alb`.
3. The app uses the ECS instance RAM role to read the image bucket and to
   sign URLs. Calls to OSS use the internal (VPC) endpoint.
4. The browser downloads images directly from OSS using the public endpoint
   in the signed URL. Signed URLs expire after a few minutes.
5. The app connects to RDS through its private endpoint. RDS accepts only
   the app VSwitch CIDRs.

### 2. Outbound Egress — NAT Gateway

```text
  ECS A (vsw-app-a)      ECS B (vsw-app-b)
          |                      |
          +----------+-----------+
                     |  VPC route table: 0.0.0.0/0 -> NAT Gateway
                     v
        +---------------------------------+
        | vsw-nat-a 10.0.30.0/24          |
        | Enhanced NAT Gateway            |
        | SNAT: vsw-app-a, vsw-app-b      |
        |   -> EIP (fixed egress IP)      |
        | No DNAT entries (outbound only) |
        +----------------+----------------+
                         v
        Internet: Docker Hub, OS packages, Python packages
```

- ECS can start outbound connections; nothing on the internet can start
  connections to ECS.
- The fixed egress EIP can be allow-listed by third parties.
- One NAT Gateway serves both zones. If Zone A fails, ECS B loses outbound
  internet access but keeps serving traffic through ALB. For full zone
  independence, add a NAT Gateway per zone with per-zone route tables.

### 3. Delivery — Control Plane

```text
                          GitHub: <owner>/<repo>
                                    |
             +----------------------+-----------------------+
             |                                              |
   infra.yml                                      deploy.yml
   concurrency: terraform-sandbox                 concurrency: application-sandbox
             |                                              |
   plan: sub = repo + ref/PR                      build: no cloud credentials
   apply: environment sandbox (approval)          deploy: environment sandbox (approval)
             |                                              |
   OIDC token (aud, sub)                          OIDC token (aud, sub = environment)
             v                                              v
   RAM AssumeRoleWithOIDC                         RAM AssumeRoleWithOIDC
   role: tf-plan (read) / tf-apply                role: app-deploy
             |  temporary STS credentials                   |  temporary STS credentials
             v                                              v
   Terraform                                      1. Build image
     1. Acquire lock --> TableStore lock table    2. Push docker.io/<user>/<app>:<sha>
     2. Read state   --> OSS state bucket         3. Upload assets to OSS (ossutil)
     3. Plan / apply --> VPC, NAT, ALB, ECS,      4. Cloud Assistant RunCommand
                         RDS, OSS, RAM               ECS A -> healthy -> ECS B
     4. Write state  --> OSS (versioned, SSE)     5. Verify through ALB /health
     5. Release lock

   Terraform owns infrastructure.              Actions owns builds and releases.
```

### Identity Matrix

| Identity | Used by | Allowed | Not allowed |
| --- | --- | --- | --- |
| Administrator | Bootstrap only (local) | Create OIDC, RAM roles, state bucket, lock table | Routine sandbox changes |
| `tf-plan` role | PR / plan jobs | Read resources, read state, write lock rows | Modify resources |
| `tf-apply` role | Apply job in environment `sandbox` (approved) | Manage sandbox resources, state, lock | Modify its own CI roles |
| `app-deploy` role | Application deploy job | Cloud Assistant commands, ALB backend weight, put objects in image bucket | Change infrastructure, access state |
| ECS instance role | Application runtime | Read image bucket | Access state bucket |
| DB account `notes_app` | Init script and application runtime | Own and use the `notes` database | Other databases, admin actions |

### Design Principles

- Deploy two ECS instances across supported availability zones.
- Use small instance sizes appropriate for the application.
- Place ECS in private VSwitches with no public IP or EIP.
- Use a NAT Gateway with SNAT for outbound-only internet access.
- Separate VSwitches by tier: ALB, application, database, and NAT.
- Public application traffic enters only through ALB.
- Restrict ECS application ports to traffic from the ALB security group.
- Use Cloud Assistant for administration and deployment; no SSH from the internet.
- Keep PostgreSQL accessible through its private endpoint only.
- Use two separate private OSS buckets: one for state and one for images.
- Grant the application access only to the image bucket.
- Lock Terraform state with TableStore; also serialize runs through
  GitHub Actions concurrency.
- Keep secrets out of Git, images, and `tfvars`; pass them as sensitive variables.

Multi-AZ initially applies to ECS and ALB. RDS availability depends on
the selected edition and deployment configuration.

Each ECS instance must be able to handle expected traffic independently.
Two ECS instances do not eliminate database, NAT, or regional failure risks.

### Known Single Points of Failure

| Component | Risk | Production mitigation |
| --- | --- | --- |
| RDS Basic Edition | Database outage stops writes and reads | High-availability edition with standby in second zone |
| Single NAT Gateway | Zone A outage blocks outbound access | NAT Gateway per zone |
| Docker Hub | Registry outage or rate limit blocks deploys | Mirror images to Alibaba Cloud ACR |
| Single region | Regional outage | Out of scope |

---

## Repository Structure

Final layout. During Phases 2–8, write the sandbox code as flat files
(`network.tf`, `compute.tf`, `alb.tf`, `rds.tf`). Moving it into `modules/`
is part of Phase 9, so you practice refactoring working code safely.

```text
project/
├── terraform/
│   ├── bootstrap/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── provider.tf
│   │   ├── versions.tf
│   │   ├── bootstrap.tfvars.example
│   │   └── backend.bootstrap.hcl.example
│   ├── modules/                # created in Phase 9
│   │   ├── network/        # VPC, VSwitches, NAT Gateway, SNAT, security groups
│   │   ├── compute/        # ECS, instance RAM role, initialization
│   │   ├── alb/            # ALB, certificate, listeners, server group
│   │   ├── database/       # RDS PostgreSQL, account, whitelist
│   │   └── observability/  # SLS project/logstore, CloudMonitor alarms
│   └── sandbox/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       ├── provider.tf
│       ├── versions.tf
│       ├── backend.tf
│       ├── checks.tf
│       ├── templates/
│       │   └── user-data.sh.tftpl
│       ├── tests/
│       │   └── network.tftest.hcl
│       ├── sandbox.tfvars.example
│       └── backend.sandbox.hcl.example
├── app/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── tests/
│   └── templates/
│       └── index.html
├── assets/
│   └── images/
├── database/
│   └── init.sql
├── compose.yml
├── scripts/
│   └── deploy.sh
├── .tflint.hcl
└── .github/
    └── workflows/
        ├── infra.yml
        ├── destroy.yml
        ├── drift.yml
        └── deploy.yml
```

Bootstrap and sandbox are two separate Terraform folders ("root modules"),
each with its own state key in the same state bucket. They share the same
TableStore lock table.

Pin Terraform (`>= 1.7`) and provider versions in `versions.tf`.
Commit Terraform dependency lock files.
Do not commit credentials, private keys, state files, saved plans,
or secret variable files.

The dependency lock file, `.terraform.lock.hcl`, records provider dependencies.
It is not a state lock. State locking is provided by TableStore.

---

## Phase 1 - Bootstrap Authentication and Remote State

### Goal

Prepare authentication, remote state, and state locking before deploying
sandbox resources.

Create through Terraform:

- GitHub OIDC Provider in Alibaba Cloud RAM
- CI RAM Roles and permission policies
- Private OSS bucket for Terraform state
- TableStore instance and lock table for Terraform state locking
- ActionTrail trail for API audit logs

### First-Time Setup

```text
Authorized Administrator Identity
    ↓
Run Bootstrap Terraform Locally
    ↓
Create OIDC, RAM Roles, OSS State Bucket, and TableStore Lock Table
    ↓
Migrate Bootstrap State to OSS (with locking enabled)
    ↓
Configure GitHub Actions
    ↓
Deploy Sandbox Resources through OIDC
```

The first bootstrap run uses local state because the backend does not exist yet.
After creating it, configure the OSS backend with TableStore locking and run
`terraform init -migrate-state` to move the bootstrap state.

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

- Restrict trust by OIDC subject (`sub`):

| RAM role | Trusted `sub` |
| --- | --- |
| `tf-plan` | `repo:<owner>/<repo>:pull_request` and `repo:<owner>/<repo>:ref:refs/heads/main` |
| `tf-apply` | `repo:<owner>/<repo>:environment:sandbox` |
| `app-deploy` | `repo:<owner>/<repo>:environment:sandbox` |

- Keep audience and subject conditions consistent with the workflow.
- Grant `id-token: write` only to jobs that need OIDC.
- Use least-privilege permissions.
- Prefer separate plan, apply, and application deployment roles.
- Avoid long-lived Alibaba Cloud AccessKeys in GitHub.
- Do not let routine sandbox deployment modify its own CI permissions.
- Expose the STS credentials as environment variables so both the provider
  and the OSS backend (state and lock) use the same temporary identity.

Because `tf-apply` trusts only `environment:sandbox`, a job can receive
apply credentials only after the environment's approval and branch rules pass.

### GitHub Environment, Secrets, and Variables

The repository is public. GitHub Environments are used for approval, and
configuration is split across three levels so each one is practiced:

```text
Repository variables   → non-secret, every workflow
Repository secrets     → secret, every workflow (not forks)
Environment `sandbox`  → variables + secrets only for jobs with
                          `environment: sandbox`, after approval, on `main`
```

If the same name exists at both levels, the **environment value wins**.

Environment `sandbox` settings:

- Required reviewer: yourself.
- Deployment branches: `main` only.
- Used by: Terraform apply job and application deploy job.

| Level | Type | Name | Used by | Purpose |
| --- | --- | --- | --- | --- |
| Repository | Variable | `ALICLOUD_REGION` | All workflows | Target region |
| Repository | Variable | `OIDC_PROVIDER_ARN` | All workflows | RAM OIDC provider |
| Repository | Variable | `TF_PLAN_ROLE_ARN` | Plan job | Read-only Terraform role |
| Repository | Variable | `DOCKERHUB_USERNAME` | Build job | Image repository owner |
| Repository | Secret | `DOCKERHUB_TOKEN` | Build job | Push images to Docker Hub |
| `sandbox` | Variable | `TF_APPLY_ROLE_ARN` | Apply job | Terraform apply role |
| `sandbox` | Variable | `APP_DEPLOY_ROLE_ARN` | Deploy job | Application deploy role |
| `sandbox` | Secret | `DB_PASSWORD` | Apply job, deploy job | `TF_VAR_db_password`; root-only `.env` on ECS |
| `sandbox` | Secret | `DOCKERHUB_PULL_TOKEN` | Deploy job | Read-only `docker login` on ECS |

How to decide where a value goes:

- Not sensitive → **variable**. Sensitive → **secret**.
- Needed before approval (build, plan) → **repository** level.
- Only needed after approval (apply, deploy) → **environment** level.

There are no Alibaba Cloud AccessKeys in GitHub. Role ARNs are identifiers,
not credentials; OIDC trust conditions decide who can use them.

### Public Repository Safety

- Require approval for workflow runs from external contributors' fork PRs.
- Never use `pull_request_target` or self-hosted runners. `pull_request_target`
  runs with your secrets and is not covered by the fork approval setting.
- Protect `main` with branch protection.
- Logs and artifacts are public: never `echo` secrets, mark Terraform values
  `sensitive`, and never upload plan or state files as artifacts.
- Pass a secret only to the step that needs it (`env:` on the step).

A fork cannot touch the Alibaba Cloud account: its OIDC `sub` names a
different repository, fork PRs receive no secrets, and the apply role
requires the `sandbox` environment.

### Remote State

- Enable OSS server-side encryption and versioning.
- Block public access and restrict the bucket policy to the CI roles and administrators.
- Use separate state keys for bootstrap and sandbox.
- Keep backend resources outside routine sandbox teardown.
- Retain previous state versions for recovery (lifecycle rule for old versions).

### State Locking — TableStore

The OSS backend locks state through a TableStore table. Every operation that
writes state (and `plan`, which reads it) first writes a lock row. A second
operation against the same state fails until the lock is released.

Bootstrap creates:

- A TableStore instance in the same region as the state bucket.
- A table, for example `terraform_state_lock`, with a single primary key
  column `LockID` of type `String`.

Example `backend.sandbox.hcl`:

```hcl
bucket              = "<state-bucket>"
prefix              = "sandbox"
key                 = "terraform.tfstate"
region              = "cn-shanghai"
encrypt             = true
tablestore_endpoint = "https://<instance-name>.cn-shanghai.ots.aliyuncs.com"
tablestore_table    = "terraform_state_lock"
```

Lock permissions:

- Plan and apply roles need `ots:GetRow`, `ots:PutRow`, `ots:UpdateRow`,
  and `ots:DeleteRow` on the lock table only.
- Application deployment and runtime roles have no access to the lock table.

Lock recovery:

- A cancelled or crashed run can leave a stale lock.
- Confirm no workflow or local run is active before removing it.
- Remove it with `terraform force-unlock <LOCK_ID>`; never disable locking
  with `-lock=false`.

### Concurrency — Defense in Depth

TableStore locking protects state from any client. GitHub Actions concurrency
additionally queues runs so they wait instead of failing on a held lock:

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
- Use `-lock-timeout=5m` so short overlaps wait instead of failing immediately.

| Mechanism | Protects against | Does not protect against |
| --- | --- | --- |
| TableStore lock | Concurrent writes from any machine or repository | Bad changes, accidental deletes |
| Actions concurrency | Overlapping runs in this repository | Local or external runs |
| OSS versioning | State corruption or bad writes | Concurrent writes |

### Terraform You Will Learn

- `terraform { required_version, required_providers }` and the lock file
- Local state vs remote state, and `terraform init -migrate-state`
- How locking works, `-lock-timeout`, and `terraform force-unlock`
- `output` values used to configure the next step (role ARNs → GitHub variables)

### Break It on Purpose

1. Start two `terraform plan` runs at the same time. The second must fail
   with a lock error. Read the lock ID in the message.
2. Cancel an apply halfway, then clear the stale lock with
   `terraform force-unlock <LOCK_ID>`.
3. Try to assume `tf-apply` from a feature branch. It must be rejected.

### Expected Output

```text
OIDC authentication working
Remote state ready with encryption and versioning
TableStore state locking verified (second concurrent run is blocked)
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
region       = "cn-shanghai"

# One entry per zone. Resources use for_each over this map.
zones = {
  a = { zone_id = "cn-shanghai-m", alb_cidr = "10.0.0.0/24", app_cidr = "10.0.10.0/24", db_cidr = "10.0.20.0/24" }
  b = { zone_id = "cn-shanghai-n", alb_cidr = "10.0.1.0/24", app_cidr = "10.0.11.0/24", db_cidr = "10.0.21.0/24" }
}

ecs_instance_type = "<supported-instance-type>"
```

Validate instance availability in both zones before choosing a type.

Use a separate backend configuration file for:

- OSS bucket and region
- State prefix and key
- TableStore endpoint and lock table

Backend configuration does not read values from `tfvars`.

Example commands from the sandbox directory:

```bash
terraform init -backend-config=backend.sandbox.hcl
terraform plan -var-file=sandbox.tfvars -lock-timeout=5m -out=tfplan
terraform apply -lock-timeout=5m tfplan
```

Do not pass `-var-file` again when applying a saved plan.

Non-secret environment configuration may be committed.
Keep secrets in protected secret storage, not in committed `tfvars`
or backend configuration files.

### Network Resources

- VPC
- Tiered VSwitches across two availability zones:

| VSwitch | Zone A | Zone B | Purpose |
| --- | --- | --- | --- |
| `vsw-alb` | 10.0.0.0/24 | 10.0.1.0/24 | ALB nodes |
| `vsw-app` | 10.0.10.0/24 | 10.0.11.0/24 | ECS (private) |
| `vsw-db` | 10.0.20.0/24 | 10.0.21.0/24 | RDS |
| `vsw-nat` | 10.0.30.0/24 | — | NAT Gateway |

- Enhanced NAT Gateway in `vsw-nat-a`
- One EIP bound to the NAT Gateway
- SNAT entries for `vsw-app-a` and `vsw-app-b` only
- Default route `0.0.0.0/0` to the NAT Gateway
- Security Groups:

| Security group | Inbound | Outbound |
| --- | --- | --- |
| `sg-alb` | 80, 443 from trusted source IPs | App port to `sg-app` |
| `sg-app` | App port from `sg-alb` only | 443 (via NAT), 5432 to DB VSwitches |
| RDS whitelist | App VSwitch CIDRs only | — |

No DNAT entries and no inbound SSH. Administration uses Cloud Assistant.

Infrastructure CI/CD begins in this phase (`infra.yml`). It follows the
common GitHub Actions pattern: **plan on the pull request, apply on merge
behind a protected environment**.

```text
Pull Request
    ↓
fmt -check → validate → tflint → trivy config (IaC scan)
    ↓
terraform plan with tf-plan role → plan posted as a PR comment
    ↓
Code review of the change and its plan → merge
    ↓
Merge to Main
    ↓
apply job  (environment: sandbox)
    → ⏸ waits for your approval in GitHub
    → assume tf-apply through OIDC
    → terraform plan -out=tfplan   (shown in the job summary)
    → terraform apply tfplan       (state locked)
```

- The PR review is the main review of the change; environment approval is
  the final gate before cloud credentials are issued.
- Plan and apply run in the same job, so no plan file is uploaded as an artifact.
- If the apply-time plan differs from the PR plan (for example, drift),
  stop and investigate before re-running.
- Do not expose cloud credentials to untrusted pull request code.
- Fail the pipeline on high-severity IaC scan findings.
- Serialize operations against the same state (`terraform-sandbox` concurrency group).
- Run a scheduled `terraform plan -detailed-exitcode` to detect drift.

Dedicated tools such as HCP Terraform or Atlantis implement the same
plan-on-PR / apply-after-approval model.

What the four checks do (all run inside GitHub Actions, no extra setup):

| Check | Catches | Example |
| --- | --- | --- |
| `terraform fmt -check` | Formatting | Wrong indentation |
| `terraform validate` | Syntax and broken references | `alicloud_vpc.mian.id` (typo) |
| `tflint` | Valid code that is still wrong | Unused variable, invalid instance type |
| `trivy config` | Security problems | Security group open to `0.0.0.0/0` on port 22 |

Cheapest checks run first; `plan` (which calls Alibaba Cloud) runs last.

### Terraform You Will Learn

- `variable` types (`map(object(...))`), defaults, and `validation` blocks
- `locals` for common tags and name prefixes
- `for_each` over a map and referencing instances (`alicloud_vswitch.app["a"].id`)
- `data` sources (for example, available zones)
- Saved plans: `plan -out` then `apply tfplan`

### Break It on Purpose

1. Pass an invalid CIDR and read the `validation` error.
2. Add a third zone to `zones`, read the plan, then remove it.
3. Rename a zone key (`a` → `zone_a`) and see Terraform plan
   destroy + create. You will fix this properly with `moved` in Phase 9.
4. Open port 22 to `0.0.0.0/0` in a PR and watch `trivy` fail the pipeline.

### Expected Output

```text
Repeatable environment configuration and tiered multi-AZ network ready
Private VSwitches reach the internet only through the NAT Gateway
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
- Write bucket and RAM policies with `jsonencode()`.
- Set `force_destroy = true` so the daily destroy also removes the images.
- Practice `lifecycle { prevent_destroy = true }` in Break It on Purpose,
  then remove it so the daily destroy keeps working.

### Image Deployment — GitHub Actions (not Terraform)

- Store a few small project-owned images in `assets/images`.
- Upload them with `ossutil` in `deploy.yml`, using the `app-deploy` role through OIDC.
- The `app-deploy` role can only put objects in the image bucket.
- Verify that the uploaded objects exist.

When the application is ready, it will generate short-lived signed HTTPS URLs
using credentials supplied by the ECS instance RAM Role.

The browser loads images directly from OSS using these URLs.
Generate browser-facing URLs using the public OSS endpoint, not an internal endpoint.

Never send permanent cloud credentials to the browser.

User uploads, image processing, and CDN configuration are outside scope.

### Terraform You Will Learn

- `jsonencode()` instead of hand-written JSON policy strings
- Using one resource's attributes (bucket name) inside another resource's policy
- `lifecycle { prevent_destroy }`

### Break It on Purpose

1. Add `prevent_destroy`, try to destroy the bucket, and see it stop you.
   Remove it afterwards.
2. Upload a file by hand, then run `plan`. Terraform shows no change,
   because it only tracks resources it manages, not the files inside.

### Expected Output

```text
Private application image bucket ready with sample images
```

---

## Phase 4 - Deploy ECS and Install Docker

### Goal

Provision two private ECS instances and prepare them for container deployment.

Resources and configuration:

- Two ECS instances in `vsw-app-a` and `vsw-app-b`
- No public IP and no EIP on ECS; outbound access through the NAT Gateway
- Encrypted system disks
- Instance RAM Roles
- Docker Engine and Docker Compose
- SLS Logtail agent for container logs
- Inbound access only from `sg-alb`

Use ECS initialization configuration to install Docker automatically:
Terraform renders `templates/user-data.sh.tftpl` with `templatefile()` and
passes it as user data. ECS runs it once at first boot.

Tag both instances with `role = app`. The deploy workflow finds instances
by this tag.

Validate:

- Initialization completes successfully.
- Cloud Assistant can execute administrative commands.
- `curl ifconfig.me` from both instances returns the NAT Gateway EIP.
- Both instances can pull images from Docker Hub through the NAT Gateway.
- Both instances are unreachable directly from the internet.
- A test container runs on each instance.

Remove test containers before deploying the application.

### Terraform You Will Learn

- `templatefile()` and passing variables into a script
- `count` vs `for_each`, and why `for_each` keyed by zone is safer
- Implicit dependencies (references) vs explicit `depends_on`
- `lifecycle { ignore_changes = [image_id] }` so a newer OS image does not
  recreate running servers
- `terraform apply -replace=<address>` to rebuild one instance on purpose

### Break It on Purpose

1. Remove `ignore_changes` and let the image lookup return a newer image.
   Read the plan: both servers would be replaced.
2. Change the user-data script and check whether the plan updates in place
   or replaces the instance.
3. Replace only ECS A with `-replace` and confirm ECS B is untouched and
   the site stays up.

### Expected Output

```text
Two private ECS instances ready for application deployment
```

---

## Phase 5 - Configure ALB

### Goal

Route public traffic to both ECS instances.

Resources:

- Public ALB in `vsw-alb-a` and `vsw-alb-b`
- Server Group
- ECS backend registrations
- Self-signed certificate generated by Terraform (`tls` provider) and
  uploaded to Alibaba Cloud Certificate Management Service
- HTTPS listener on 443 using that certificate
- HTTP listener on 80 that redirects to HTTPS
- Health Check on `/health` (ALB → ECS stays HTTP inside the VPC)
- ALB access logs to SLS
- Output: the ALB default DNS name

Validate routing using test containers first.

No custom domain is used. Browsers show a certificate warning because the
certificate is self-signed, but traffic between the browser and ALB is
encrypted. TLS terminates at ALB; ECS only accepts traffic from `sg-alb`.

The app has no login, so restrict the listeners to trusted source IPs.

### Terraform You Will Learn

- Using two providers in one configuration: `tls` creates the certificate,
  `alicloud` uploads it and uses it
- `dynamic` blocks to register both ECS instances in the server group
- Passing one `for_each` resource into another
- `create_before_destroy` for resources that must not have a gap
- `output` the ALB DNS name so you and CI can find the site

### Break It on Purpose

1. Stop the test container on ECS A. ALB marks it unhealthy and ECS B
   keeps serving.
2. Change a server group setting that forces replacement and compare the
   plan with and without `create_before_destroy`.

### Expected Output

```text
ALB serves HTTPS on its default DNS name and routes to healthy ECS backends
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
- Run the container as a non-root user with a pinned base image.
- Add a Docker `HEALTHCHECK` and a restart policy in `compose.yml`.
- Handle `SIGTERM` gracefully so draining connections finish.

### Docker Hub

```text
docker.io/<username>/<application>:<git-commit-sha>
```

- Tag images with the Git commit SHA.
- Deploy by image digest.
- Push with `DOCKERHUB_TOKEN` (repository secret).
- ECS pulls with a read-only `DOCKERHUB_PULL_TOKEN` (environment secret).
  Logging in avoids the low anonymous pull rate limit, because both ECS
  share one NAT IP.
- Keep the previous image digest for rollback.

### Terraform You Will Learn

- Terraform's job ends when the servers exist. The application is not a
  Terraform resource.
- Tags (`role = app`) are the contract between Terraform and the deploy
  workflow. CI finds servers by tag, never by reading Terraform state.

### Expected Output

```text
The application runs on both ECS instances and displays OSS images
```

---

## Phase 7 - Complete Application CI/CD

### Goal

Automate application delivery separately from infrastructure changes.

```text
Git Push (app/ changed)
    ↓
build job (no cloud credentials)
    → Lint and Test Application
    → Build Image → Scan Image (trivy, fail on HIGH/CRITICAL)
    → Push to Docker Hub (tag: commit SHA)
    ↓
deploy job (environment: sandbox → ⏸ approval)
    → assume app-deploy through OIDC
    → Upload assets/images to OSS (ossutil)
    → Find ECS by tag role = app
    → Deploy by Digest through Cloud Assistant (rolling, one ECS at a time)
    → Health Checks through ALB
```

Serialize application releases using a separate concurrency group:

```yaml
concurrency:
  group: application-sandbox
  cancel-in-progress: false
```

For updates, deploy one ECS instance at a time:

1. Verify the other instance is healthy.
2. Set the target's ALB weight to 0 and wait for connections to drain.
3. Pull and start the new image.
4. Verify local readiness.
5. Restore the target's ALB weight and wait until healthy.
6. Repeat for the second instance.

The first deployment uses a bootstrap path because no previous
healthy application version exists.

Check command completion and application health before reporting success.
Avoid running infrastructure changes affecting ECS or ALB during an application rollout.

If an update fails, stop the rollout, restore the previous image
where needed, and report the deployment as failed.

Application-only changes do not require an infrastructure apply.

### Terraform You Will Learn

- Application releases never run `terraform apply`.
- The deploy workflow changes ALB weights at runtime. Terraform must not
  fight these changes: use `ignore_changes` on the backend weight, or the next
  `plan` will show drift.

### Break It on Purpose

1. Deploy an image whose `/health` fails. The rollout must stop on ECS A,
   leave ECS B untouched, and roll ECS A back.
2. Run `terraform plan` during a rollout and see whether it reports
   the weight change as drift.

### Expected Output

```text
Git push updates the application without recreating ECS
```

---

## Phase 8 - Add PostgreSQL and Shared Notes

### Goal

Extend the application into a simple shared notes board.

### Infrastructure — Terraform

- Provision an RDS PostgreSQL instance in the DB VSwitches.
- Create the `notes` database and the `notes_app` account.
- Allow access only from the app VSwitch CIDRs (RDS whitelist).
- Configure backups. Control deletion protection with a variable
  (`false` in sandbox so the daily destroy works).
- Use pay-as-you-go billing.

Start with an affordable edition. Review database multi-AZ options
and their cost separately from the ECS design.

Keep credentials out of Git and container images.
The database password is the `DB_PASSWORD` secret of the `sandbox` environment:

```text
Environment secret DB_PASSWORD  (only after approval)
    ├── infra.yml apply job → TF_VAR_db_password → variable "db_password" { sensitive = true }
    └── deploy.yml → Cloud Assistant writes /opt/app/.env (root-only, mode 600)
                     → compose.yml loads it into the container
```

Terraform stores the password in state, so the state bucket must stay
restricted.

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
2. Execute the script from one ECS instance through the deployment workflow,
   using the `notes_app` account.
3. Use `CREATE TABLE IF NOT EXISTS` so the script can be rerun safely.
4. Verify the table before deploying the database-backed application.

One database account is used for simplicity. In larger teams, schema changes
and the running application usually use separate accounts.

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

### Terraform You Will Learn

- `variable "db_password" { sensitive = true }` and what it does
  (hides the value in plan output) and does **not** do (it is still in state)
- `TF_VAR_<name>` environment variables to pass secrets from CI
- `sensitive = true` on outputs
- Why the state bucket must be locked down

### Break It on Purpose

1. Run `terraform state pull` and find the password in plain text.
   This is why state is treated as a secret.
2. Add an output for the password without `sensitive = true` and read the error.
3. Add `prevent_destroy` to RDS, try to destroy it, see it stop you,
   then remove it again.

### Expected Output

```text
Shared notes application with OSS images
Two ECS instances sharing persistent data in PostgreSQL
```

---

## Phase 9 - Operations, Refactoring, and Drift

### Goal

Make the platform observable and operable, then prove the code is the single
source of truth.

### Logging — SLS (Terraform)

- Collect container stdout/stderr from both ECS instances into an SLS Logstore.
- Collect ALB access logs into SLS.
- Include request ID, instance ID, and application version in log lines.
- Set log retention explicitly (for example 30 days).

### Alerting — CloudMonitor (Terraform)

| Alarm | Signal |
| --- | --- |
| Backend unhealthy | ALB unhealthy host count > 0 |
| Error rate | ALB 5xx rate above threshold |
| ECS saturation | CPU or memory above threshold |
| RDS saturation | CPU, connections, or storage above threshold |
| NAT egress | SNAT connection drops |
| Cost | Budget threshold reached |

Send alerts to an email or DingTalk/webhook contact group.

### Audit

- ActionTrail records all API calls, including OIDC role sessions.
- Review which role performed each infrastructure change.

### Runbook

Document short procedures for:

- Rolling back the application to the previous image digest.
- Removing a stale Terraform state lock.
- Restoring a previous state version from OSS.
- Restoring RDS from backup.
- Replacing a failed ECS instance.

### Refactor into Modules

Move `network.tf`, `compute.tf`, `alb.tf`, `rds.tf`, and the monitoring code
into `modules/`, without recreating anything.

- Add `moved` blocks so every resource keeps its existing state.
- The refactor PR must show **0 to add, 0 to change, 0 to destroy**.

### Drift Detection and Tests

- `drift.yml`: scheduled `terraform plan -refresh-only -detailed-exitcode`
  with the read-only `tf-plan` role. Exit code 2 means drift: report it,
  never auto-apply.
- `checks.tf`: a `check` block that calls the ALB `/health` URL after apply.
- `tests/network.tftest.hcl`: `terraform test` with `command = plan` to
  assert CIDRs, tags, and that no ECS has a public IP. Runs in the PR checks.

### Destroy and Rebuild

Destroy the sandbox and rebuild it from scratch with one approved apply and
one deploy run. Bootstrap (state bucket, lock table, OIDC, roles) must survive.

### Terraform You Will Learn

- `module` blocks, module inputs and outputs
- `moved` blocks for renames and moves
- `import` blocks to adopt a resource created outside Terraform
- `terraform state list`, `state show`, `state mv`, `state rm`
- `plan -refresh-only` and `-detailed-exitcode`
- `check` blocks vs `validation` vs `precondition` / `postcondition`
- `terraform test`

### Break It on Purpose

1. Move a resource into a module **without** a `moved` block and read the
   destroy/create plan. Add the `moved` block and see it become a no-op.
2. Fix the zone rename from Phase 2 with a `moved` block.
3. Create a security group rule by hand in the console, then adopt it with
   an `import` block.
4. `terraform state rm` a resource, see the plan want to create it again,
   then import it back.
5. Open port 22 on `sg-app` in the console and confirm `drift.yml` reports it.

### Expected Output

```text
Logs searchable in SLS, alarms tested, runbook documented
Code organized into modules with a zero-change plan
Drift detected automatically; terraform test passes
Sandbox destroyed and rebuilt from code only
```

---

## Cost and Cleanup

ECS, NAT Gateway, EIPs, ALB, RDS, OSS, TableStore, SLS, and network traffic
may incur charges. NAT Gateway, ALB, and RDS bill hourly even when idle,
so destroy the sandbox at the end of every study session.

### Destroy-Friendly Sandbox

The sandbox is designed to be destroyed and rebuilt often:

- Use **pay-as-you-go (PostPaid)** billing for every resource. Subscription
  resources are not refunded on destroy and may block deletion.
- Set `force_destroy = true` on the image bucket so destroy also removes
  the uploaded images (the deploy workflow uploads them again).
- Control RDS deletion protection with a variable
  (`deletion_protection = var.rds_deletion_protection`, `false` in sandbox).
- `lifecycle { prevent_destroy = true }` **blocks `terraform destroy`** and
  cannot be switched by a variable. Add it only during the Break It on
  Purpose exercises in Phases 3 and 8, then remove it.
- Each rebuild gets a new ALB DNS name, NAT EIP, self-signed certificate,
  and an empty database. Read the new ALB address from `terraform output`.
- A full rebuild can take a while (RDS and ALB are the slowest).
  Add resources phase by phase so early phases stay cheap and fast.

### `destroy.yml`

- Manual trigger only (`workflow_dispatch`), never on a schedule.
- Runs in environment `sandbox`, so it waits for your approval.
- Runs `terraform destroy` in `terraform/sandbox` only. Bootstrap is never touched.

### Checklist

- Review regional prices before provisioning.
- Verify Docker Hub connectivity in the selected region.
- Choose small but sufficient instance sizes.
- Use a pay-as-you-go TableStore instance; lock rows cost almost nothing.
- Review destructive Terraform plans carefully.
- Destroy sandbox resources separately from bootstrap resources.
- Retain the state bucket and lock table until the project is finished.
- When the project is finished: destroy sandbox, then destroy bootstrap.

---

## Resume Statement

Use after completing and verifying the project:

Built a production-pattern, highly available web platform on Alibaba Cloud
entirely with Terraform and GitHub Actions: keyless OIDC authentication with
least-privilege RAM roles, OSS remote state with TableStore locking,
a tiered multi-AZ VPC with private ECS behind an HTTPS ALB and NAT Gateway
egress, and private RDS PostgreSQL. Implemented PR-based plan and
approval-gated apply with IaC and image security scanning, zero-downtime
rolling deployments with rollback, SLS/CloudMonitor observability,
module refactoring with `moved`/`import` blocks, automated drift detection,
`terraform test`, and full destroy-and-rebuild from code.

---

## Success Criteria

Terraform:

- [ ] Bootstrap state migrated from local to OSS.
- [ ] TableStore locking blocks a second concurrent Terraform run (tested).
- [ ] A stale lock was cleared with `force-unlock`.
- [ ] Inputs use typed variables with validation; no hard-coded IDs.
- [ ] Zone resources use `for_each`.
- [ ] ECS user data comes from `templatefile`.
- [ ] `prevent_destroy` was shown to block destroy, then removed for daily teardown.
- [ ] The sandbox can be destroyed with `destroy.yml` without touching bootstrap.
- [ ] The DB password is a sensitive variable and never appears in Git or logs.
- [ ] Code refactored into modules with a zero-change plan using `moved`.
- [ ] A console-created resource adopted with an `import` block.
- [ ] `terraform test` passes in CI.
- [ ] Scheduled drift detection reports manual changes.
- [ ] Sandbox destroyed and rebuilt from code only.

Platform and CI/CD:

- [ ] OIDC, remote state, and state locking are configured before sandbox deployment.
- [ ] Infrastructure is managed through Terraform and GitHub Actions.
- [ ] Environment inputs and backend configuration are clearly separated.
- [ ] OSS state encryption and versioning are enabled.
- [ ] Terraform workflows also use concurrency to queue runs against the same state.
- [ ] PRs run fmt, validate, tflint, and IaC security scanning.
- [ ] Application images and Terraform state use separate OSS buckets.
- [ ] Static images are uploaded through the deployment workflow.
- [ ] Two private ECS instances run across availability zones with no public IPs.
- [ ] ECS outbound traffic leaves only through the NAT Gateway EIP.
- [ ] ECS accepts application traffic only from the ALB security group.
- [ ] Versioned container images are scanned and stored in Docker Hub.
- [ ] Application traffic is served over HTTPS on the ALB default DNS name.
- [ ] The application displays images from OSS.
- [ ] Application updates deploy one instance at a time without downtime.
- [ ] Failed deployments are detected and rollback is tested.
- [ ] RDS PostgreSQL is accessible privately from both ECS instances only.
- [ ] Database credentials come only from a `sandbox` environment secret and never appear in Git, images, or logs.
- [ ] Apply and deploy jobs wait for Environment approval; a fork cannot assume any RAM role.
- [ ] Database initialization creates the notes table automatically.
- [ ] Users can list, add, and edit shared notes.
- [ ] Notes persist after application updates.
- [ ] Logs are centralized in SLS and alarms are tested.
- [ ] No routine manual infrastructure changes are required after bootstrap.
