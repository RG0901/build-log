# A Complete EC2 Stack with Key Pairs and User Data

## TL;DR

- A usable EC2 instance needs a key pair, a network, a security group and an AMI.
- `aws_key_pair` registers a public key; generate the key pair with `ssh-keygen`.
- `aws_default_vpc` adopts the account's default VPC; it does not create a new one.
- Reference the security group by ID with `vpc_security_group_ids`, not the legacy `security_groups`.
- `user_data` bootstraps the instance, but it is not a substitute for configuration management.

## Why it matters

This is the smallest stack that looks like real infrastructure: a server you can log into, a firewall, storage and a startup script. It also exposes the parts that are easy to get wrong in a console: the security group, the key pair name, the VPC, the root volume and the AMI.

The stack is a good template. Once it works, the same shape extends to a load balancer, an autoscaling group or an IAM role that removes SSH entirely.

## Core concepts

### File layout

Terraform loads every `.tf` file in a directory as one module. A readable split is:

```text
project/
├─ terraform.tf   # Terraform and provider requirements
├─ providers.tf   # provider configuration
└─ ec2.tf         # key pair, VPC, security group, instance
```

File names are for humans. The dependency graph comes from references, not from file order.

### Generate a key pair

```bash
ssh-keygen -t ed25519 -f terra-key-ec2 -C "terraform-lab"
```

This creates `terra-key-ec2` (private) and `terra-key-ec2.pub` (public). The public key is safe to reference in Terraform. The private key is not. Keep it out of the repository and restrict its permissions.

```bash
chmod 400 terra-key-ec2
```

### Register the public key

```hcl
resource "aws_key_pair" "my_key" {
  key_name   = "terra_key_ec2"
  public_key = file("terra-key-ec2.pub")
}
```

`file()` reads the public key from the working directory. Use an absolute path or a path relative to the module if the key lives elsewhere. Terraform stores the public key in state, which is fine; it never needs the private key.

### Default VPC

```hcl
resource "aws_default_vpc" "default" {}
```

`aws_default_vpc` adopts the existing default VPC in the region. It does not create a VPC. If the account has no default VPC, this resource fails. In that case, create a VPC and subnets explicitly, or use a `data` source to look up an existing VPC.

Adopting the default VPC is convenient for a lab, but it is rarely the right choice for production. It has public subnets and settings you did not choose.

### Security group

```hcl
resource "aws_security_group" "my_security_group" {
  name        = "automate-sg"
  description = "Terraform-generated security group"
  vpc_id      = aws_default_vpc.default.id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "All outbound"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

`vpc_id = aws_default_vpc.default.id` is an interpolation and creates an implicit dependency. Terraform creates or adopts the VPC before the security group.

Opening SSH and HTTP to `0.0.0.0/0` is convenient and dangerous. Restrict SSH to a known address, or use Systems Manager Session Manager instead of a public port.

A safer ingress rule uses your own address:

```hcl
ingress {
  description = "SSH from my address"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["203.0.113.10/32"]
}
```

### EC2 instance

```hcl
resource "aws_instance" "my_instance" {
  key_name               = aws_key_pair.my_key.key_name
  vpc_security_group_ids = [aws_security_group.my_security_group.id]
  instance_type          = "t2.micro"
  ami                    = "<ami-id>"

  root_block_device {
    volume_size = 15
    volume_type = "gp3"
  }

  tags = {
    Name = "test-vm"
  }

  user_data = file("script/bootstrap.sh")
}
```

| Argument | Why it matters |
| --- | --- |
| `key_name` | Must match the registered key pair name |
| `vpc_security_group_ids` | The current way to attach a VPC security group |
| `ami` | Region-specific; must exist in the account |
| `root_block_device` | Controls root volume size and type |
| `tags` | Makes the instance findable and auditable |
| `user_data` | Runs a script on first boot |
| `iam_instance_profile` | Optional; gives the instance a role instead of keys |

`user_data` runs once on the first boot of an instance by default. It is useful for a small bootstrap, not for long-running configuration management. A failed script does not automatically fail `terraform apply`.

### An example bootstrap script

```bash
#!/bin/bash
set -euo pipefail

apt-get update -y
apt-get install -y nginx
systemctl enable --now nginx
```

The script assumes a Debian or Ubuntu AMI. On Amazon Linux, use `dnf` or `yum` instead. The AMI and the package manager must match.

### Prefer a role over SSH

For anything beyond a lab, attach an IAM instance profile and use Session Manager instead of port 22:

```hcl
resource "aws_iam_role" "ssm" {
  name = "ec2-ssm"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.ssm.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "ssm" {
  name = "ec2-ssm"
  role = aws_iam_role.ssm.name
}
```

Then set `iam_instance_profile = aws_iam_instance_profile.ssm.name` on the instance and remove the SSH ingress rule. That is the same pattern used in the Docker-on-EC2 note.

## Commands and examples

```bash
# Generate the key pair once
ssh-keygen -t ed25519 -f terra-key-ec2 -C "terraform-lab"

# Initialise and review
terraform init
terraform validate
terraform plan

# Create the stack after reading the plan
terraform apply

# Find the public address
terraform output
aws ec2 describe-instances --filters "Name=tag:Name,Values=test-vm"

# Connect only if SSH is intentionally open and scoped to your address
ssh -i terra-key-ec2 ubuntu@<public-ip>

# Remove the stack
terraform destroy
```

```hcl
output "instance_public_ip" {
  value = aws_instance.my_instance.public_ip
}

output "instance_id" {
  value = aws_instance.my_instance.id
}
```

## Gotchas

- **`security_groups` is the legacy argument.** Use `vpc_security_group_ids = [aws_security_group.NAME.id]` for VPC instances.
- **`tags { ... }` is not valid with current AWS provider syntax.** Use `tags = { ... }`.
- **`aws_default_vpc` is not a new VPC.** It adopts the account default. Check that one exists.
- **The AMI must match the region and the bootstrap script.** A Debian script on an Amazon Linux AMI fails.
- **`user_data` runs at first boot.** Changing it later may replace the instance or have no effect, depending on the provider version and `user_data_replace_on_change`.
- **A public key is safe; a private key is not.** Never commit `terra-key-ec2` or `.pem` files.
- **Open SSH is a real risk.** Scope it to your address or use Session Manager.
- **The default VPC may have public subnets.** Do not assume the instance is private just because you did not create a subnet.
- **Root volume settings can force replacement.** Changing the AMI or root device settings may destroy and recreate the instance.
- **Destroy the stack when the lab is done.** Instances, volumes and Elastic IPs keep billing.
- **Key pair names are region-scoped.** Reusing a name in another region needs the resource there too.
- **A failed `user_data` script does not fail the apply.** Check the instance console log or `cloud-init` output.

## Cheat sheet

| Task | Command / syntax |
| --- | --- |
| Generate a key | `ssh-keygen -t ed25519 -f keyname` |
| Register a key | `resource "aws_key_pair" "name" { ... }` |
| Adopt default VPC | `resource "aws_default_vpc" "default" {}` |
| Security group | `resource "aws_security_group" "name" { ... }` |
| Attach security group | `vpc_security_group_ids = [...]` |
| Root volume | `root_block_device { volume_size = 15 }` |
| Bootstrap | `user_data = file("script.sh")` |
| Instance role | `iam_instance_profile = ...` |
| Tags | `tags = { Name = "..." }` |
| Connect | `ssh -i key user@public-ip` |
| Remove | `terraform destroy` |

## Practice

1. Generate a key pair and create an instance with only port 22 open to your own address.
2. Add a `user_data` script that installs nginx, then confirm the page loads on port 80.
3. Change the root volume size and observe whether the plan updates or replaces the instance.
4. Replace the SSH ingress rule with an instance profile and confirm Session Manager works without port 22.

## Further reading

- [`aws_key_pair`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/key_pair)
- [`aws_default_vpc`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/default_vpc)
- [`aws_security_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group)
- [`aws_instance`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)
- [`user_data` and cloud-init](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
