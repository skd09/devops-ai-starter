# devops-ai-starter

> An AI-powered DevOps project generator — answer a few questions, get a complete, production-ready infrastructure project.

<p align="center">
  <img src="https://img.shields.io/badge/AI-Claude-6B7CFF?logo=anthropic" alt="Claude">
  <img src="https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform" alt="Terraform">
  <img src="https://img.shields.io/badge/Config-Ansible-EE0000?logo=ansible" alt="Ansible">
  <img src="https://img.shields.io/badge/CI%2FCD-Bitbucket%20OIDC-0052CC?logo=bitbucket" alt="Bitbucket">
  <img src="https://img.shields.io/badge/AWS-ca--central--1-FF9900?logo=amazonaws" alt="AWS">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT">
</p>

---

## What Is This?

This repo contains AI prompt files that generate complete DevOps projects from scratch. Instead of starting from zero or copy-pasting from old projects, you answer a few questions and get a fully structured, working infrastructure project — every file, every directory, following production best practices.

Built from real-world experience setting up AWS infrastructure for Laravel applications at scale.

---

## Two Project Types

### 1. Dev/Stag — `CLAUDE-devstag.md`

For teams running **multiple Laravel apps** across development and staging environments.

**Stack:**

```
git push → Bitbucket Pipelines → S3 → CodeDeploy → EC2 → Docker → Laravel
                                                               ↑
                                                    Apache (reverse proxy)
                                                               ↑
                                                    Cloudflare (DNS + CDN)
```

**What gets generated:**

- Terraform — `environments/dev/` + `environments/stag/` + reusable `modules/`
- Ansible — roles for Docker, Apache, PHP, CodeDeploy agent, SSM
- CodeDeploy lifecycle scripts — `before_install`, `after_install`, `application_start`, `validate_service`
- Bitbucket pipeline templates — single-app and multi-instance with OIDC auth
- Helper scripts — deploy, rollback, status check, SSM manager
- Full documentation — README, Deployment Guide, Runbook, Security, Technical Reference

---

### 2. Prod — `CLAUDE-prod.md`

For **single Laravel apps** running in production using ECS.

**Stack:**

```
git push → Bitbucket Pipelines → ECR → ECS (EC2) → Laravel Container
                                                            ↑
                                               SSM (.env at container startup)
                                                            ↓
                                                     RDS MySQL
```

**What gets generated:**

- Terraform — `environments/prod/` calling reusable `modules/`
- Dockerfile — multi-stage build (Composer + PHP-Apache + AWS CLI for SSM)
- docker-entrypoint.sh — fetches `.env` from SSM, runs optimizations
- Ansible — roles for Docker and ECS agent
- Bitbucket pipeline — OIDC auth, manual deploy approval for prod
- Helper scripts — deploy, rollback, status check, SSM manager
- Full documentation — README, Deployment Guide, Runbook

---

## How to Use

### Option A: Claude Project (Recommended — set it once, use forever)

1. Go to [claude.ai](https://claude.ai) → **Projects** → **New Project**
2. Name it "DevOps Generator"
3. Upload the prompt file you need (`CLAUDE-devstag.md` or `CLAUDE-prod.md`)
4. Start a conversation inside the project and tell Claude what you need

### Option B: Paste into any conversation

1. Open [claude.ai](https://claude.ai) → New conversation
2. Upload or paste the contents of the prompt file
3. Tell Claude what you need

### What to say

```
"Create a dev/stag devops project for a Laravel app called notifications"
"Create a prod devops project for my API called connect"
"I have 3 Laravel apps — lite, portal, and buildstrong. Generate a dev/stag project"
```

Claude will ask follow-up questions (app name, ports, repo URLs, AWS account, etc.), then generate the complete project.

---

## What You Need Ready

Before starting, have these on hand:

**For Dev/Stag:**

- App names + instance IDs + ports (e.g. `lite` on `8001`, `lite-bs` on `8002`)
- Laravel repo URLs (SSH format)
- PHP version per app
- Branch names for dev and stag
- AWS account ID + region
- Base domain (e.g. `mycompany.ca`)

**For Prod:**

- App/project name
- AWS account ID + region
- Desired EC2 + RDS instance sizes
- PHP version

---

## Best Practices Enforced

Every generated project follows these standards automatically:

| Practice                                             | Why                                             |
| ---------------------------------------------------- | ----------------------------------------------- |
| Apache as reverse proxy only — Docker owns ports     | Prevents PHP-FPM/Docker serving conflicts       |
| `APP_DIR` uses instance ID — no branch suffix        | Prevents code deploying to wrong directory      |
| OIDC in Bitbucket — no stored AWS credentials        | Security best practice                          |
| `terraform.auto.tfvars` non-sensitive only           | Prevents secrets being committed to Git         |
| S3 Terraform backend always active                   | Prevents state conflicts in teams               |
| Modular Terraform — `environments/` calls `modules/` | Reusability and clarity                         |
| ECS EC2 launch type — no Fargate conflicts           | Correct architecture for single-host ECS        |
| VPC endpoints in public subnets                      | Matches EC2 placement — endpoints are reachable |
| RDS deletion protection enabled                      | Prevents accidental data loss                   |
| Cloudflare IP restriction on HTTP/HTTPS              | Security — no direct access to EC2              |
| SSH restricted to specific IPv4                      | No `0.0.0.0/0` in security groups               |
| Known gotchas documented                             | Prevents common mistakes before they happen     |

---

## Post-Generation

After Claude generates your project, you'll get a checklist of manual steps — things like:

- Setting sensitive values via `TF_VAR_*` env vars before Terraform
- Creating your SSH key pair in AWS
- Enabling OIDC in Bitbucket
- Copying config templates and filling in values
- Adding DNS records in Cloudflare

Everything else is generated and ready to use.

---

## Repository Structure

```
devops-ai-starter/
├── README.md            ← You are here
├── CLAUDE-devstag.md    ← Prompt for Dev/Stag projects
└── CLAUDE-prod.md       ← Prompt for Prod projects
```

---

## Contributing

Found a better pattern? Hit a gotcha not covered? PRs welcome.

1. Fork the repo
2. Update the relevant prompt file
3. Test it — actually run the prompt and verify the output
4. Open a PR with what changed and why

---

## Author

Built by [Sharvari](https://sharvari.dev) — Lead Software Engineer.

---

## License

MIT — use it, modify it, share it.
