# terraform-aws-ecs

Terraform configuration that runs the Social Network application, a Spring Boot API, on AWS ECS Fargate. It creates the network, load balancer, container service, MySQL database, object storage, secrets and IAM roles, and GitHub Actions applies it.

## Architecture

![AWS architecture: users reach an Application Load Balancer, which forwards to ECS Fargate tasks in private subnets, backed by RDS MySQL](docs/architecture.png)

The editable source is [`docs/architecture.drawio`](docs/architecture.drawio). Open it in [draw.io](https://app.diagrams.net) and re-export the PNG after changing it.

1. Users reach the Application Load Balancer over HTTP on port 80.
2. The load balancer forwards to Fargate tasks on port 8080 and checks their health at `/actuator/health`.
3. Tasks run in private subnets and connect to RDS MySQL on port 3306 in separate database subnets.
4. Outbound traffic, including calls to AWS APIs, leaves through a single NAT gateway.

Security groups enforce that path: the tasks accept traffic only from the load balancer, and the database only from the tasks.

## What it creates

| File | Resources |
| --- | --- |
| `vpc.tf` | VPC `10.0.0.0/16` across two Availability Zones, with public, private and database subnets and one NAT gateway |
| `ecs.tf` | ECS cluster, service and task definition (1 vCPU, 2 GB), load balancer, security groups, log group |
| `rds.tf` | MySQL 8.0 on `db.t3.micro` with 20 GB of storage, subnet group, security group |
| `s3.tf` | Application bucket and the IAM policy that grants access to it |
| `secrets.tf` | Generated database password, stored in Secrets Manager |
| `iam.tf` | ECS execution role and task role |
| `identity-provider.tf` | GitHub OIDC provider and the role assumed by the application repository's workflows |
| `main.tf` | Provider and S3 remote state |

The service starts with one task and scales up to ten on CPU and memory use. These are the defaults of the ECS module.

## Prerequisites

- Terraform 1.10 or later, needed for S3 state locking
- AWS credentials that can manage the resources above

These must exist in `eu-central-1` before the first apply, because this configuration uses them but does not create them:

| Resource | Details |
| --- | --- |
| S3 bucket for state | The name is set in the `backend` block in `main.tf` |
| ECR repository `social-network` | Must contain an image tagged `latest` that listens on port 8080 |
| Secrets Manager secret `social-network-secrets` | JSON with the keys `OPENAIAPI_KEY`, `JWT_ISSUER_URI`, `AWS_CLIENT_ID` and `AWS_CLIENT_SECRET` |

To deploy to a different AWS account, also replace the account ID and secret ARNs hardcoded in `main.tf`, `ecs.tf` and `iam.tf`, and the GitHub repository name in `identity-provider.tf`.

## Usage

Set your account ID in `terraform.tfvars`:

```hcl
account_id = "<your-aws-account-id>"
```

Then deploy:

```bash
terraform init
terraform plan
terraform apply
```

Get the application's address:

```bash
aws elbv2 describe-load-balancers --names social-network-lb \
  --region eu-central-1 --query 'LoadBalancers[0].DNSName' --output text
```

Follow the application logs:

```bash
aws logs tail /ecs/social-network --region eu-central-1 --follow
```

To remove everything, run `terraform destroy`. The database is deleted **without a final snapshot**, so back up any data you need first.

## Container configuration

| Variable | Source |
| --- | --- |
| `DB_HOSTNAME` | RDS instance address |
| `DB_USERNAME`, `DB_PASSWORD` | Secret created by `secrets.tf` |
| `OPENAI_API_KEY`, `JWT_ISSUER_URI`, `AWS_CLIENT_ID`, `AWS_CLIENT_SECRET` | `social-network-secrets` |
| `AWS_ACCOUNT_ID` | `account_id` variable |
| `ENV` | Placeholder value in `ecs.tf` |

## CI/CD

[`terraform-plan-apply.yml`](.github/workflows/terraform-plan-apply.yml) runs `terraform plan` on pull requests to `main`, and plans and applies on every push to `main`. There is no approval step before the apply.

The workflow needs the repository secrets `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. The OIDC role is not used here. It is for the application repository: only workflows running on its `main` branch can assume it, and it can only push to the ECR repository, read `social-network-secrets` and deploy the ECS service.

## Limitations

This setup favours low cost and simplicity. Before using it in production, consider:

- **HTTPS:** the load balancer only serves HTTP. Add an ACM certificate and an HTTPS listener.
- **Availability:** the database runs in one Availability Zone, and all outbound traffic depends on one NAT gateway.
- **Database safety:** automated backups, storage encryption and deletion protection are not configured.
- **Image tags:** the task uses `latest`, so deployments are hard to trace and roll back.
- **Fargate Spot:** the cluster defines a Spot strategy, but the service uses the `FARGATE` launch type, so tasks run on demand.
