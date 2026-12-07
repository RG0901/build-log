# Terraform notes

Structured notes on Terraform, HCL, providers, state, AWS resources, workspaces and modules. Corrections to earlier shorthand are recorded here.

## Notes

| # | Note | Focus |
| --- | --- | --- |
| 01 | [Infrastructure as Code and HCL basics](01-iac-and-hcl-basics.md) | Declarative model, HCL blocks, providers, resources |
| 02 | [Terraform workflow and state](02-workflow-and-state.md) | init, plan, apply, state, destroy |
| 03 | [Multiple resources and outputs](03-multiple-resources-and-outputs.md) | References, random_string, outputs, splat |
| 04 | [Managing Docker with the Terraform Docker provider](04-docker-provider-example.md) | Provider setup, image/container resources, versions |
| 05 | [Variables, data types and environment inputs](05-variables-and-data-types.md) | variables.tf, types, TF_VAR, precedence |
| 06 | [AWS provider, EC2 and S3 basics](06-aws-provider-ec2-and-s3.md) | Provider setup, credentials, count, buckets |
| 07 | [Meta-arguments, conditionals and lifecycle](07-meta-arguments-and-conditionals.md) | count, for_each, depends_on, lifecycle, ternary |
| 08 | [State operations and remote state](08-state-operations-and-remote-state.md) | refresh, list, rm, import, S3 backend, locking |
| 09 | [A complete EC2 stack](09-complete-ec2-stack.md) | Key pair, default VPC, security group, user_data |
| 10 | [Workspaces and modules](10-workspaces-and-modules.md) | State isolation, module inputs and outputs |

## Corrections applied

| Shorthand to avoid | Correction | Where |
| --- | --- | --- |
| "local is provider, pet is name" | Provider is `local`, resource type is `local_file`, local name is `pet` | [01](01-iac-and-hcl-basics.md) |
| `terraform state show` | Requires a resource address, e.g. `terraform state show local_file.pet` | [02](02-workflow-and-state.md), [03](03-multiple-resources-and-outputs.md) |
| `random_string.rand-str[*].result` for one resource | Direct attribute `.result` is correct; splat is for `count`/`for_each` | [03](03-multiple-resources-and-outputs.md) |
| `chown $USER /var/run/docker.sock` | Needs `sudo`; group membership (`usermod -aG docker`) is the persistent fix | [04](04-docker-provider-example.md) |
| `image = docker_image.nginx.latest` | Valid for provider 2.x as pinned; provider 3.x uses `.image_id` | [04](04-docker-provider-example.md) |
| `apt-get install docker.io` | Needs `sudo`, and the distro package is often older than Docker's official repo | [04](04-docker-provider-example.md) |
| `<block> <parameters> { ... }` template | HCL blocks are a block type plus labels, then arguments | [01](01-iac-and-hcl-basics.md) |
| `type = map` / `type = list` | Current Terraform needs an element type, e.g. `map(string)` / `list(number)` | [05](05-variables-and-data-types.md) |
| `export TF_VAR_devops-trainer` | Shell names cannot contain hyphens; use `TF_VAR_devops_trainer` | [05](05-variables-and-data-types.md) |
| `resource aws_default_vpc default` | Block labels need quotes: `resource "aws_default_vpc" "default" {}` | [09](09-complete-ec2-stack.md) |
| `resource aws_key_pair my_key` / unquoted blocks | Add quotes around resource type and local name | [09](09-complete-ec2-stack.md) |
| `tags { ... }` | Current AWS provider syntax is `tags = { ... }` | [09](09-complete-ec2-stack.md) |
| `security_groups = [...]` | Use `vpc_security_group_ids = [aws_security_group.NAME.id]` for VPC instances | [09](09-complete-ec2-stack.md) |
| `terraform state rm []` | Requires an address: `terraform state rm ADDRESS` | [08](08-state-operations-and-remote-state.md) |
| `terraform refresh` | Prefer `terraform plan -refresh-only` / `apply -refresh-only` so drift is reviewable | [08](08-state-operations-and-remote-state.md) |
| SSH and HTTP open to `0.0.0.0/0` | Call out the exposure; scope SSH or use Session Manager | [09](09-complete-ec2-stack.md) |
| `aws configure` + access keys | Fine for a lab; prefer IAM Identity Center or roles and never commit keys | [06](06-aws-provider-ec2-and-s3.md) |

## Status

All ten notes are `polished`, stand-alone and cross-linked. They were reviewed against the current note standard on 2026-12-07. Blog drafts, LinkedIn variants and cover prompts are kept local in `content/` and are not part of this repository.

Draft content exists for:

- `terraform-iac-and-hcl`
- `terraform-workflow-and-state`
- `terraform-resources-and-outputs`
- `terraform-docker-provider`
- `terraform-variables-and-types`
- `terraform-aws-ec2-s3`
- `terraform-meta-arguments`
- `terraform-state-and-remote-backend`
- `terraform-ec2-stack`
- `terraform-workspaces-and-modules`

Back to [repository index](../../../README.md).
