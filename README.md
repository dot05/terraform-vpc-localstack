# AWS VPC Infrastructure with Terraform (LocalStack)

A declarative, version-controlled AWS network topology — a VPC with a genuinely public subnet and a genuinely private subnet — built entirely with Terraform and tested locally against LocalStack (a local AWS API emulator, so this runs with zero cloud cost and no AWS account required).

## Why this project

Most infrastructure tutorials stop at "create a VPC." This project focuses on what actually makes a subnet *public* versus *private* in AWS — it's not a label, it's the presence or absence of a route to an Internet Gateway — and demonstrates the full Terraform lifecycle: plan, apply, and recovering from state drift.

## Architecture
VPC (10.0.0.0/16)
                      │
          ┌───────────┴───────────┐
          ▼                       ▼
  Public Subnet              Private Subnet
  (10.0.1.0/24)               (10.0.2.0/24)
          │
          ▼
  Route Table ──────► Internet Gateway ──────► Internet
  (0.0.0.0/0)
- The **private subnet** has no route table association pointing to the Internet Gateway — this, not any special flag, is what makes it private
- The **public subnet** is associated with a route table containing a `0.0.0.0/0 → Internet Gateway` rule

## Stack

- **Terraform** — declarative infrastructure provisioning
- **LocalStack** — local AWS API emulator (VPC, EC2, subnet APIs), run via Docker
- **AWS provider** (`hashicorp/aws`), pointed at LocalStack's local endpoint instead of real AWS

## Files
main.tf         # VPC, subnets, Internet Gateway, route table, association
providers.tf    # AWS provider configured against LocalStack's local endpoint
variables.tf    # CIDR blocks and region, easily adjustable
outputs.tf      # Exposes resource IDs after apply

## Running it

```bash
docker run -d --name localstack -p 4566:4566 -e LOCALSTACK_AUTH_TOKEN="<your-token>" localstack/localstack
terraform init
terraform plan
terraform apply
```

## A real state-drift scenario encountered while building this

LocalStack doesn't persist data across container restarts by default. After restarting the container, `terraform plan` correctly detected that all three original resources had disappeared ("Objects have changed outside of Terraform") and proposed recreating them — a genuine, unscripted demonstration of Terraform's core value: the `.tf` files are the source of truth; `terraform plan` always shows the exact diff between that truth and current reality before changing anything.

## Note on state file handling

This repo commits `terraform.tfstate` for demonstration/review purposes. In a real team setting, state should live in a remote backend (S3 + DynamoDB locking, or Terraform Cloud) instead of being committed to git. This is a deliberate simplification for a solo local-demo project, not the recommended production pattern.

## Possible extensions

- Add an EC2 instance in the public subnet with a security group
- Add a NAT Gateway so the private subnet can reach the internet outbound-only
- Migrate state to a remote backend
- Add `terraform fmt` / `terraform validate` as a CI check
