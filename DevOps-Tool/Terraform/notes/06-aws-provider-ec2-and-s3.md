# AWS Provider, EC2 and S3 Basics

## TL;DR

- Terraform talks to AWS through the `hashicorp/aws` provider.
- Pin the provider version and Terraform version so plans stay predictable.
- The AWS CLI is useful for checking credentials, but Terraform uses the provider configuration.
- Start with one EC2 instance and one S3 bucket; read the plan before every apply.
- `terraform destroy` removes everything Terraform created, so confirm the workspace first.

## Why it matters

This is the first step from local files to real cloud resources. The pattern does not change: declare a provider, declare resources, reference them, plan, apply. What changes is the blast radius. A wrong local path creates a file in the wrong directory; a wrong AWS plan can create billable instances or delete a bucket. Slowing down at the plan step is the whole skill.

AWS is also where credentials matter. A local file needs no identity; AWS needs a role or key, a region and an account. Getting that wrong is how people create resources in the wrong account.

## Core concepts

### AWS prerequisites

Before Terraform can create anything, it needs credentials that can call the AWS API. A typical lab workflow uses an IAM user and access keys:

1. Install the AWS CLI.
2. Create an IAM user with the permissions the stack needs.
3. Create an access key for that user and attach the required policy.
4. Configure the CLI with `aws configure`.
5. Confirm the identity with `aws sts get-caller-identity`.

Access keys are long-lived credentials. For anything beyond a short lab, prefer IAM Identity Center, an assumed role or an instance role. Never commit an access key, secret key, account ID or private hostname.

### The credential chain

The AWS provider uses the standard AWS credential chain, in roughly this order:

1. Provider block values (`access_key`, `secret_key`, `profile`, `region`).
2. Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_PROFILE`, `AWS_REGION`).
3. Shared credentials and config files (`~/.aws/credentials`, `~/.aws/config`).
4. Instance or container role (IMDS / ECS task role / EKS IRSA).

That means the same configuration can run on a laptop with a profile and on EC2 with an instance role, with no code change. Check the identity, not the assumption.

### Provider configuration

```hcl
terraform {
  required_version = ">= 1.2.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

`required_providers` tells `terraform init` which plugin to download. `required_version` stops the configuration from running on an older CLI. Pin both; an unpinned provider can change resource behaviour between plans. The registry lists current provider versions; pick one you have tested and pin it.

### Region and credentials

In a lab, credentials might come from a profile:

```bash
# Local shell only; never commit these values
export AWS_PROFILE="lab"
export AWS_DEFAULT_REGION="us-east-1"
```

Or configure the CLI once:

```bash
aws configure
aws sts get-caller-identity
```

If the identity is wrong, stop. Terraform will happily create resources in the wrong account.

### EC2 resource

```hcl
resource "aws_instance" "aws_ec2_test" {
  count         = 2
  ami           = "<ami-id>"
  instance_type = "t2.micro"

  tags = {
    Name = "TerraformTestServerInstance"
  }
}
```

- `count = 2` creates two instances.
- `ami` must be a valid AMI for the selected region.
- `instance_type` must be available in that region and account.
- Tags make the resource findable and make cost review possible.

### Looking up an AMI

Hard-coded AMI IDs break across regions. A data source is more portable:

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"
}
```

The owner ID and filter patterns are examples; confirm them against the AMI publisher before relying on them.

### Outputs from multiple instances

```hcl
output "ec2_public_ips" {
  value = aws_instance.aws_ec2_test[*].public_ip
}
```

The splat expression returns a list because `count` created a list of instances. Without `count`, reference the attribute directly.

### S3 bucket

```hcl
resource "aws_s3_bucket" "b" {
  bucket = "<globally-unique-bucket-name>"

  tags = {
    Name        = "trainwithme"
    Environment = "Dev"
  }
}
```

S3 bucket names are globally unique across AWS. A name that works in your account can still fail because another account already owns it. Bucket naming rules are strict: lowercase letters, numbers, dots and hyphens, with length limits.

Modern AWS provider versions separate bucket settings into their own resources, for example `aws_s3_bucket_versioning` and `aws_s3_bucket_server_side_encryption_configuration`. The exact set depends on the provider version; check the provider docs for the version you pin.

## Commands and examples

```bash
# Download and lock the AWS provider
terraform init

# Check syntax and references without calling AWS
terraform validate

# Show what would be created, changed or destroyed
terraform plan

# Create the resources after reading the plan
terraform apply

# Remove everything managed by this configuration
terraform destroy

# Inspect what Terraform currently tracks
terraform state list
```

A small plan should show only the resources you expect. If it shows a replacement (`-/+`) for a bucket or instance you did not mean to change, stop and read the reason before approving.

### Minimal end-to-end example

```hcl
terraform {
  required_version = ">= 1.2.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  count         = 2
  ami           = "<ami-id>"
  instance_type = "t2.micro"

  tags = {
    Name = "web-${count.index}"
  }
}

resource "aws_s3_bucket" "assets" {
  bucket = "<globally-unique-bucket-name>"

  tags = {
    Environment = "Dev"
  }
}

output "public_ips" {
  value = aws_instance.web[*].public_ip
}
```

## Gotchas

- **The plan is the safety check.** Never approve a plan you have not read, especially the first AWS apply.
- **AMI IDs are region-specific.** An AMI that works in `us-east-1` may not exist in another region. Prefer a data source.
- **`t2.micro` may not be free-tier eligible everywhere.** Check the account and region before assuming zero cost.
- **S3 bucket names are global.** Use a unique prefix and avoid personal or account identifiers.
- **Access keys are long-lived.** Prefer roles or SSO, rotate keys, and never commit them.
- **`terraform destroy` is destructive.** Confirm the workspace and the resource list before running it.
- **Provider upgrades can change behaviour.** Read the upgrade guide and pin a version you have tested.
- **Some resources cost money even when idle.** Instances, Elastic IPs, NAT gateways and storage all add up.
- **Do not commit `.terraform/` or state files.** Keep them out of git.
- **The region is not the account.** A correct region with the wrong profile still creates resources in the wrong account.
- **S3 has no "rename".** Changing the bucket name plans a destroy/create, which deletes the bucket.

## Cheat sheet

| Task | Command / syntax |
| --- | --- |
| Provider source | `hashicorp/aws` |
| Pin provider | `version = "~> 4.16"` |
| Set region | `provider "aws" { region = "us-east-1" }` |
| Check identity | `aws sts get-caller-identity` |
| Create EC2 | `resource "aws_instance" "name" { ... }` |
| Multiple instances | `count = 2` |
| Look up an AMI | `data "aws_ami" ...` |
| Public IP output | `aws_instance.name[*].public_ip` |
| Create bucket | `resource "aws_s3_bucket" "name" { ... }` |
| Preview | `terraform plan` |
| Apply | `terraform apply` |
| Remove | `terraform destroy` |

## Practice

1. Create two `t2.micro` instances in a lab account, expose their public IPs as an output, then destroy them.
2. Add an S3 bucket with environment tags and confirm the plan shows only the bucket.
3. Change `count` from 2 to 1 and read the destroy plan before applying.
4. Replace the hard-coded AMI with a `data "aws_ami"` lookup and confirm the plan still targets the same instance type.

## Further reading

- [AWS provider documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform AWS tutorial](https://developer.hashicorp.com/terraform/tutorials/aws-get-started)
- [AWS provider authentication](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#authentication-and-configuration)
- [S3 bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [Terraform install](https://developer.hashicorp.com/terraform/install)
