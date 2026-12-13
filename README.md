# TenantHub on AWS

**A multi-tenant Node.js API deployed to AWS: ECS Fargate behind an Application Load Balancer and API Gateway, DynamoDB for data, SSM Parameter Store for secrets, CloudWatch for logs, and a GitHub Actions pipeline that builds the image, pushes it to ECR and rolls the ECS service.**

TenantHub is a small project management SaaS with Paystack payments. I deployed and ran it on AWS during the AWS DevOps Bootcamp by Spice Technologies (2026).

## What I built

The application code in `api/` and `frontend/` was the bootcamp's starting point. My work was getting it running on AWS and proving it works:

- **Containers and registry:** built the API image and stored it in Amazon ECR.
- **Compute:** an ECS Fargate cluster and service running two tasks of the API, registered with an ALB target group and health-checked.
- **API front door:** API Gateway with an HTTP proxy integration to the ALB.
- **Data:** four DynamoDB tables (tenants, projects, tasks, payments).
- **Secrets:** the Paystack secret key in SSM Parameter Store as a SecureString, injected into the ECS task by the task definition, with IAM permission for the task execution role to read it.
- **Networking:** VPC interface endpoints so the tasks reach AWS services such as SSM privately.
- **CI/CD:** a GitHub Actions workflow ([`deploy.yml`](.github/workflows/deploy.yml)) that builds the image, pushes it to ECR and forces a new ECS deployment.
- **Monitoring:** CloudWatch logs and a dashboard for the service.
- **Validation:** health, tenant and payment calls through API Gateway, with the results in [`docs/evidence/`](docs/evidence/) and screenshots in [`docs/screenshots/`](docs/screenshots/).

The full write-up, with each step and the commands to check it, is in **[docs/AWS-DEPLOYMENT.md](docs/AWS-DEPLOYMENT.md)**.

## Architecture (as deployed)

```mermaid
flowchart LR
  dev([git push]) --> gha[GitHub Actions]
  gha -->|docker push| ecr[(Amazon ECR)]
  gha -->|update-service| ecs
  client([Client]) --> apigw[API Gateway]
  apigw -->|HTTP proxy| alb[Application Load Balancer]
  alb --> ecs["ECS Fargate<br/>tenanthub-api x2"]
  ecr --> ecs
  ecs --> ddb[(DynamoDB<br/>4 tables)]
  ssm[SSM Parameter Store] -->|secret at task start| ecs
  ecs -->|via VPC endpoints| ddb
  ecs --> cw[CloudWatch Logs]
  ecs <--> paystack[Paystack API]
  s3[(S3<br/>frontend assets)]
```

The bootcamp's larger target design (CloudFront, Route 53, SQS workers, Lambda, CodePipeline and more) is shown in [docs/AWS-DEPLOYMENT.md](docs/AWS-DEPLOYMENT.md#bootcamp-target-architecture). The diagram above is what I actually ran.

## What I'd do next

- Authenticate GitHub Actions to AWS with OIDC and a deploy role, instead of the access keys stored as repository secrets today.
- Tag images with the commit SHA as well as `latest`, and run the API tests (`npm test`) in the pipeline before deploying.
- Define the infrastructure as code (Terraform or CDK) so it can be rebuilt from the repository.
- Put CloudFront in front of the S3 frontend, which the account's verification limits blocked during the bootcamp.

## Repository layout

```
TenantHub-App/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── api/          # Node.js backend  →  ECS Fargate (production)
├── frontend/     # Static HTML/JS   →  S3
│
├── docs/
│   ├── evidence/
│   ├── screenshots/
│   └── AWS-DEPLOYMENT.md
│
├── infrastructure/
│   ├── iam/
│   ├── codebuild/
│   └── README.md
│
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## Prerequisites

| Tool | Download |
|------|----------|
| Docker Desktop | https://www.docker.com/products/docker-desktop |
| Git | https://git-scm.com |

Verify:

```bash
docker --version
docker compose version
```

---

## Run Locally

### 1. Clone

```bash
git clone https://github.com/charlmex/TenantHub-App.git
cd TenantHub-App
```

### 2. Configure environment

```bash
cp .env.example .env
```

Open `.env` and fill in your values:

```env
AWS_ACCESS_KEY_ID=your_key_here
AWS_SECRET_ACCESS_KEY=your_secret_here
AWS_REGION=us-east-1
PAYSTACK_SECRET_KEY=sk_test_your_key_here
```

> The API reads and writes the DynamoDB tables in your AWS account, so the keys need DynamoDB access to the four `tenanthub-*` tables.

### 3. Start

```bash
docker compose up --build
```

![Running locally](image.png)

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| API | http://localhost:8080 |
| Health check | http://localhost:8080/health |

### Useful commands

```bash
docker compose up --build -d   # run in background
docker compose logs -f         # stream logs
docker compose logs -f api     # api logs only
docker compose down            # stop everything
```

### Paystack test card

```
Card   : 4084 0840 8408 4081
Expiry : any future date
CVV    : 408
```

---

## Deploying to AWS

A complete AWS deployment guide is available in the `docs` folder.

See the [AWS Deployment Guide](docs/AWS-DEPLOYMENT.md).

The deployment process covers:

- AWS CLI configuration and authentication
- IAM roles and permissions
- DynamoDB table creation
- SSM Parameter Store secret management
- Docker image build and push to Amazon ECR
- ECS Fargate deployment
- Application Load Balancer configuration
- API Gateway proxy integration
- CloudWatch monitoring
- Production validation tests


---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /health | Health check |
| POST | /api/tenants | Create tenant |
| GET | /api/tenants | List tenants |
| GET | /api/tenants/:id | Get tenant |
| POST | /api/projects | Create project |
| GET | /api/projects/tenant/:id | List tenant projects |
| DELETE | /api/projects/:tid/:pid | Delete project |
| POST | /api/tasks | Create task |
| GET | /api/tasks/project/:id | List project tasks |
| PATCH | /api/tasks/:pid/:tid | Update task status |
| DELETE | /api/tasks/:pid/:tid | Delete task |
| POST | /api/payments/initialize | Start Paystack payment |
| GET | /api/payments/verify/:ref | Verify transaction |
| POST | /api/payments/webhook | Paystack webhook |
| GET | /api/payments/tenant/:id | List tenant payments |
