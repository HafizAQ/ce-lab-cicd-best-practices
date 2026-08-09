# Lab M5.10 — CI/CD Best Practices Implementation

## Solution

**Repository:** `https://github.com/HafizAQ/ce-lab-cicd-best-practices`
**Lab:** M5.10 — CI/CD Best Practices Implementation
**Activity:** Individual
**Goal:** Build a production-grade Terraform repository with automated CI/CD, conventional commit checks, semantic versioning, security scanning, manual deployment approval, and complete project documentation.

---

## 1. Create the Production-Grade Repository Structure

The project was created with separate directories for GitHub Actions workflows, Terraform code, and documentation.

```text
m5-10-cicd-best-practices/
├── .github/
│   └── workflows/
│       ├── cd.yml
│       ├── ci.yml
│       ├── commit-lint.yml
│       └── release.yml
├── docs/
│   └── POSTMORTEM_TEMPLATE.md
├── terraform/
│   ├── main.tf
│   ├── outputs.tf
│   └── variables.tf
├── .gitignore
├── CONTRIBUTING.md
├── README.md
└── version.txt
```

The `.gitignore` prevents Terraform state, local provider files, variable files, crash logs, and Node dependencies from being committed.

```gitignore
*.tfstate
*.tfstate.*
.terraform/
.terraform.lock.hcl
crash.log
*.tfvars
!terraform.tfvars.example
node_modules/
```

### Evidence

![Step 1 - Create project structure](images/01-create-project-structure.png)

---

## 2. Write the Terraform Configuration

The Terraform configuration provisions the shared infrastructure required by the lab:

- S3 bucket for artifacts
- S3 versioning
- Server-side encryption
- Public access blocking
- Lifecycle policy
- DynamoDB table for application state
- DynamoDB point-in-time recovery
- DynamoDB server-side encryption
- Random suffix for globally unique S3 bucket naming

### `terraform/main.tf`

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }

    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

resource "random_id" "suffix" {
  byte_length = 4
}

resource "aws_s3_bucket" "artifacts" {
  bucket = "${var.project_name}-artifacts-${random_id.suffix.hex}"

  tags = {
    Name        = "${var.project_name}-artifacts"
    Environment = var.environment
    ManagedBy   = "Terraform"
    Team        = var.team_name
  }
}

resource "aws_s3_bucket_versioning" "artifacts" {
  bucket = aws_s3_bucket.artifacts.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "artifacts" {
  bucket = aws_s3_bucket.artifacts.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "artifacts" {
  bucket                  = aws_s3_bucket.artifacts.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "artifacts" {
  bucket = aws_s3_bucket.artifacts.id

  rule {
    id     = "archive-old-artifacts"
    status = "Enabled"

    # Applies the lifecycle rule to all objects and avoids the
    # AWS provider warning requiring either filter or prefix.
    filter {}

    transition {
      days          = 90
      storage_class = "STANDARD_IA"
    }

    noncurrent_version_expiration {
      noncurrent_days = 180
    }
  }
}

resource "aws_dynamodb_table" "app_state" {
  name         = "${var.project_name}-app-state"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "PK"
  range_key    = "SK"

  attribute {
    name = "PK"
    type = "S"
  }

  attribute {
    name = "SK"
    type = "S"
  }

  point_in_time_recovery {
    enabled = true
  }

  server_side_encryption {
    enabled = true
  }

  tags = {
    Name        = "${var.project_name}-app-state"
    Environment = var.environment
    ManagedBy   = "Terraform"
    Team        = var.team_name
  }
}
```

### `terraform/variables.tf`

```hcl
variable "aws_region" {
  description = "AWS region for all resources"
  type        = string
  default     = "us-east-1"
}

variable "project_name" {
  description = "Project name used in resource naming"
  type        = string
  default     = "cicd-best-practices"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "team_name" {
  description = "Team that owns these resources"
  type        = string
  default     = "platform"
}
```

### `terraform/outputs.tf`

```hcl
output "s3_bucket_name" {
  description = "Artifacts S3 bucket name"
  value       = aws_s3_bucket.artifacts.id
}

output "s3_bucket_arn" {
  description = "Artifacts S3 bucket ARN"
  value       = aws_s3_bucket.artifacts.arn
}

output "dynamodb_table_name" {
  description = "Application state DynamoDB table name"
  value       = aws_dynamodb_table.app_state.name
}

output "dynamodb_table_arn" {
  description = "Application state DynamoDB table ARN"
  value       = aws_dynamodb_table.app_state.arn
}
```

### Evidence

![Step 2 - Terraform configuration](images/02-write-terraform-configuration-s3-dynamodb.png)

---

## 3. Add Conventional Commit Linting

A GitHub Actions workflow was created to validate pull request titles using Conventional Commits.

### `.github/workflows/commit-lint.yml`

```yaml
name: Commit Lint

on:
  pull_request:
    types: [opened, edited, synchronize]

permissions:
  contents: read
  pull-requests: read

jobs:
  commitlint:
    name: Validate PR Title
    runs-on: ubuntu-latest

    steps:
      - name: Check PR title follows conventional commits
        uses: amannn/action-semantic-pull-request@v5
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          types: |
            feat
            fix
            docs
            chore
            refactor
            test
            ci
            perf
          requireScope: false
          subjectPattern: ^.+$
          subjectPatternError: "PR title must not be empty after the type prefix."
```

Accepted examples include:

```text
feat: enable TTL on DynamoDB table
fix: correct S3 lifecycle configuration
docs: update deployment documentation
ci: authenticate tfsec GitHub API requests
```

### Evidence

![Step 3 - Conventional commit linting](images/03-add-conventional-commit-linting.png)

---

## 4. Configure Automated Semantic Versioning

`release-please` was added to automate release pull requests, changelog generation, version bumps, and GitHub release tags.

### `.github/workflows/release.yml`

```yaml
name: Release Please

on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    name: Create Release
    runs-on: ubuntu-latest

    steps:
      - name: Run release-please
        uses: googleapis/release-please-action@v4
        with:
          release-type: simple
          token: ${{ secrets.GITHUB_TOKEN }}
```

The project also contains:

```text
version.txt
```

with the initial version:

```text
0.1.0
```

### GitHub repository setting required

Under:

**Settings → Actions → General → Workflow permissions**

the repository must allow:

- **Read and write permissions**
- **Allow GitHub Actions to create and approve pull requests**

This is required so Release Please can create its automated release PR.

### Evidence

![Step 4 - Release Please](images/04-setup-automated-semantic-versioning.png)

---

## 5. Build the CI Workflow

The CI pipeline is the main quality gate for pull requests to `main`.

It performs:

1. Terraform format validation
2. Terraform initialization and validation
3. Security scanning with tfsec
4. Terraform plan
5. Plan status/comment on the pull request

The jobs are parallelized where possible, while `plan` waits for the quality checks.

### Terraform CLI version

The lab example used Terraform `1.6.0`. During implementation, the workflow was updated to a newer Terraform CLI version because the older CLI encountered provider signature validation errors (`openpgp: key expired`) while downloading current providers.

The implementation uses:

```yaml
terraform_version: 1.15.8
```

### tfsec authentication improvement

The tfsec action initially hit GitHub's unauthenticated API rate limit while trying to download tfsec. The action was therefore configured with the workflow's automatically generated GitHub token:

```yaml
github_token: ${{ github.token }}
```

### `.github/workflows/ci.yml`

```yaml
name: CI Pipeline

on:
  pull_request:
    branches: [main]
    paths:
      - "terraform/**"
      - ".github/workflows/ci.yml"

permissions:
  contents: read
  pull-requests: write

concurrency:
  group: ci-${{ github.head_ref }}
  cancel-in-progress: true

jobs:
  format:
    name: Terraform Format
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: terraform

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.15.8

      - name: Check formatting
        run: terraform fmt -check -recursive -diff

  validate:
    name: Terraform Validate
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: terraform

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.15.8

      - uses: actions/cache@v4
        with:
          path: |
            terraform/.terraform
            terraform/.terraform.lock.hcl
          key: tf-validate-${{ hashFiles('terraform/.terraform.lock.hcl') }}
          restore-keys: tf-validate-

      - run: terraform init -backend=false
      - run: terraform validate

  security-scan:
    name: Security Scan (tfsec)
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Run tfsec
        uses: aquasecurity/tfsec-action@v1.0.3
        with:
          working_directory: terraform
          soft_fail: true
          github_token: ${{ github.token }}

  plan:
    name: Terraform Plan
    needs: [format, validate, security-scan]
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: terraform

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.15.8

      - uses: actions/cache@v4
        with:
          path: |
            terraform/.terraform
            terraform/.terraform.lock.hcl
          key: tf-plan-${{ hashFiles('terraform/.terraform.lock.hcl') }}
          restore-keys: tf-plan-

      - run: terraform init -backend=false

      - name: Terraform Plan
        id: plan
        run: terraform plan -no-color -input=false
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Post Plan to PR
        if: always()
        uses: actions/github-script@v7
        with:
          script: |
            const output = `### CI Pipeline Results

            | Check | Status |
            |-------|--------|
            | Format | \`${{ needs.format.result }}\` |
            | Validate | \`${{ needs.validate.result }}\` |
            | Security Scan | \`${{ needs.security-scan.result }}\` |
            | Plan | \`${{ steps.plan.outcome }}\` |

            *Triggered by: @${{ github.actor }} on \`${{ github.head_ref }}\`*`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: output
            })
```

### AWS repository secrets

The Terraform plan requires the following repository secrets:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

These are configured under:

**Repository → Settings → Secrets and variables → Actions → Repository secrets**

### Evidence

![Step 5 - CI workflow](images/05-build-the-ci-workflow.png)

---

## 6. Create the CD Workflow with Manual Approval

The CD workflow runs after Terraform changes are pushed to `main`.

It contains two jobs:

- **Plan (Pre-Deploy)** — automatically creates a Terraform plan
- **Deploy to Production** — waits for approval through the GitHub `production` environment before applying infrastructure

### `.github/workflows/cd.yml`

```yaml
name: CD Pipeline

on:
  push:
    branches: [main]
    paths:
      - "terraform/**"

permissions:
  contents: read

jobs:
  plan:
    name: Plan (Pre-Deploy)
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: terraform

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.15.8

      - uses: actions/cache@v4
        with:
          path: |
            terraform/.terraform
            terraform/.terraform.lock.hcl
          key: tf-cd-${{ hashFiles('terraform/.terraform.lock.hcl') }}
          restore-keys: tf-cd-

      - run: terraform init -backend=false

      - name: Terraform Plan
        run: terraform plan -no-color -input=false -out=tfplan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

  deploy:
    name: Deploy to Production
    needs: [plan]
    runs-on: ubuntu-latest
    environment: production
    defaults:
      run:
        working-directory: terraform

    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.15.8

      - uses: actions/cache@v4
        with:
          path: |
            terraform/.terraform
            terraform/.terraform.lock.hcl
          key: tf-cd-${{ hashFiles('terraform/.terraform.lock.hcl') }}
          restore-keys: tf-cd-

      - run: terraform init -backend=false

      - name: Terraform Apply
        run: terraform apply -auto-approve -input=false
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### Production environment

The manual approval gate is configured in GitHub:

1. Open **Settings**
2. Select **Environments**
3. Create an environment named `production`
4. Configure **Required reviewers**
5. Add the required reviewer
6. Optionally configure a wait timer

The `environment: production` declaration causes the deployment job to pause until the environment protection rules are satisfied.

### Evidence

![Step 6 - CD workflow](images/06-create-the-cd-workflow-with-manual-approval.png)

---

## 7. Add Workflow Status Badges to README

The README documents the architecture and CI/CD workflows and provides status badges for quick visibility.

The badges cover:

- CI Pipeline
- CD Pipeline
- Commit Lint
- Release Please

Example:

```markdown
# CI/CD Best Practices — Terraform Infrastructure

![CI Pipeline](https://github.com/HafizAQ/ce-lab-cicd-best-practices/actions/workflows/ci.yml/badge.svg)
![CD Pipeline](https://github.com/HafizAQ/ce-lab-cicd-best-practices/actions/workflows/cd.yml/badge.svg)
![Commit Lint](https://github.com/HafizAQ/ce-lab-cicd-best-practices/actions/workflows/commit-lint.yml/badge.svg)
![Release](https://github.com/HafizAQ/ce-lab-cicd-best-practices/actions/workflows/release.yml/badge.svg)
```

The README also describes the S3 bucket, DynamoDB table, workflow triggers, and quick-start Terraform commands.

### Evidence

![Step 7 - README badges](images/07-add-workflow-status-badges-to-readme.png)

---

## 8. Create `CONTRIBUTING.md`

A contribution guide was added so that all team members use the same commit, pull-request, testing, deployment, and security conventions.

The documented conventional commit types include:

| Type         | Purpose                               |
| ------------ | ------------------------------------- |
| `feat`     | New infrastructure/resource           |
| `fix`      | Bug fix or misconfiguration           |
| `docs`     | Documentation change                  |
| `chore`    | Maintenance/dependencies              |
| `refactor` | Restructuring without behavior change |
| `ci`       | CI/CD workflow change                 |
| `test`     | Test changes                          |

The guide also documents the pull-request lifecycle and the checks that must pass before merge.

### Evidence

![Step 8 - CONTRIBUTING.md](images/08-create-contributing-md.png)

---

## 9. Create the Deployment Postmortem Template

A reusable deployment failure postmortem template was added at:

```text
docs/POSTMORTEM_TEMPLATE.md
```

The template contains:

- Incident summary
- Date and duration
- Severity
- Affected resources
- Detection source
- Timeline
- Root cause
- Impact
- Resolution
- Rollback example
- Lessons learned
- Action items

This ensures that deployment failures can be documented consistently and converted into future improvements.

### Evidence

![Step 9 - Postmortem template](images/09-create-postmortem-template.png)

---

## 10. Initialize the Repository and Push to GitHub

The local project was initialized as a Git repository and committed with a Conventional Commit message.

```bash
git init
git add .

git commit -m "feat: production-grade Terraform repo with full CI/CD

- S3 bucket with versioning, encryption, lifecycle policies
- DynamoDB table with PITR and encryption
- CI pipeline: format, validate, tfsec, plan
- CD pipeline with manual approval gate
- Conventional commit linting on PR titles
- Automated semantic versioning with release-please
- CONTRIBUTING.md with team conventions
- Deployment postmortem template"
```

The repository was connected to GitHub and pushed:

```bash
git remote add origin https://github.com/HafizAQ/ce-lab-cicd-best-practices.git
git branch -M main
git push -u origin main
```

The successful push confirms that the local `main` branch tracks `origin/main`.

### Evidence

![Step 10 - Initialize and push](images/10-initialize-repository-and-push.png)

---

## 11. Test the Full Workflow

A feature branch was created to test the complete pull-request workflow:

```bash
git checkout -b feat/add-ttl-to-dynamodb
```

TTL was added to the DynamoDB resource:

```hcl
ttl {
  attribute_name = "ExpiresAt"
  enabled        = true
}
```

The change was committed and pushed:

```bash
git add .
git commit -m "feat: enable TTL on DynamoDB table for automatic item expiration"
git push -u origin feat/add-ttl-to-dynamodb
```

A pull request was then opened with a Conventional Commit title:

```bash
gh pr create \
  --title "feat: enable TTL on DynamoDB table" \
  --body "## Changes
- Enable TTL with ExpiresAt attribute on app-state DynamoDB table
- Items can now be automatically expired

## Checklist
- [x] Conventional commit title
- [x] Terraform fmt passes
- [x] No secrets in code
- [x] Documentation reviewed"
```

The pull request exercises the complete workflow:

1. Commit Lint validates the PR title.
2. CI runs Terraform format, validate, tfsec, and plan.
3. The plan job runs only after the required CI jobs finish.
4. After merge to `main`, CD runs.
5. The production deployment pauses at the GitHub environment approval gate.
6. Release Please processes the Conventional Commit history and prepares release automation.

### Evidence

![Step 11 - Test full workflow](images/11-test-the-full-workflow.png)

---

# Troubleshooting and Fixes Applied During the Lab

During the implementation, several real CI/CD issues were identified and corrected.

## A. Terraform provider signature error

### Error

```text
Error while installing hashicorp/random:
error checking signature: openpgp: key expired
```

and:

```text
Error while installing hashicorp/aws:
error checking signature: openpgp: key expired
```

### Resolution

The GitHub Actions Terraform version was updated from the older lab-pinned version to:

```yaml
terraform_version: 1.15.8
```

The Terraform configuration itself remains compatible because it declares:

```hcl
required_version = ">= 1.6.0"
```

---

## B. Terraform formatting failure

### Error

```text
Terraform exited with code 3
```

### Resolution

The Terraform files were formatted locally:

```bash
terraform fmt -recursive terraform/
terraform fmt -check -recursive terraform/
```

---

## C. CD pipeline could not find AWS credentials

### Error

```text
Error: No valid credential sources found
failed to refresh cached credentials
no EC2 IMDS role found
```

### Resolution

The required repository secrets were configured in GitHub:

```text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
```

The CI/CD Terraform steps consume them through environment variables.

---

## D. S3 lifecycle provider warning

### Warning

```text
No attribute specified when one (and only one) of
[rule[0].filter, rule[0].prefix] is required
```

### Resolution

The lifecycle rule was updated with:

```hcl
filter {}
```

This applies the rule to all S3 objects.

---

## E. Release Please could not create a pull request

### Error

```text
GitHub Actions is not permitted to create or approve pull requests.
```

### Resolution

Under **Settings → Actions → General → Workflow permissions**:

- **Read and write permissions** was enabled.
- **Allow GitHub Actions to create and approve pull requests** was enabled.

---

## F. tfsec failed before scanning because of GitHub API rate limiting

### Error

```text
API rate limit exceeded
The request to the GitHub API was likely rate-limited.
Set a GITHUB_TOKEN to prevent this.
```

### Resolution

The tfsec workflow step was authenticated with the workflow token:

```yaml
- name: Run tfsec
  uses: aquasecurity/tfsec-action@v1.0.3
  with:
    working_directory: terraform
    soft_fail: true
    github_token: ${{ github.token }}
```

This allows tfsec to query the GitHub API using the authenticated workflow token instead of the lower unauthenticated API rate limit.

---

# Final Validation Checklist

| Requirement                             | Implementation                           |
| --------------------------------------- | ---------------------------------------- |
| Terraform S3 configuration              | ✅ Completed                             |
| Terraform DynamoDB configuration        | ✅ Completed                             |
| Terraform formatting                    | ✅ Configured in CI                      |
| Terraform validation                    | ✅ Configured in CI                      |
| tfsec security scan                     | ✅ Configured in CI                      |
| Terraform plan                          | ✅ Configured in CI                      |
| Parallel CI jobs                        | ✅ Implemented                           |
| Conventional PR title enforcement       | ✅ Implemented                           |
| Semantic versioning with Release Please | ✅ Implemented                           |
| CD workflow                             | ✅ Implemented                           |
| Production approval gate                | ✅ Configured through GitHub Environment |
| AWS credentials via GitHub Secrets      | ✅ Configured                            |
| README workflow badges                  | ✅ Added                                 |
| CONTRIBUTING.md                         | ✅ Added                                 |
| Postmortem template                     | ✅ Added                                 |
| Feature branch / PR workflow test       | ✅ Performed                             |

---

# Conclusion

Lab M5.10 demonstrates a complete Infrastructure-as-Code delivery workflow rather than only a Terraform configuration. The repository combines code quality checks, Terraform validation, security scanning, deployment planning, Conventional Commit enforcement, release automation, protected production deployment, and operational documentation.

The resulting repository follows a production-oriented workflow:

```text
Feature Branch
      ↓
Pull Request
      ↓
Commit Lint
      ↓
Format + Validate + tfsec
      ↓
Terraform Plan
      ↓
Merge to main
      ↓
CD Pre-Deploy Plan
      ↓
Production Approval
      ↓
Terraform Apply
      ↓
Release Please
```

This satisfies the core requirements of Lab M5.10 and provides a reusable CI/CD structure for future Terraform projects.
