# Workspaces and Modules

## TL;DR

- A workspace is a separate state file for the same configuration, not a separate configuration.
- Use workspaces for short-lived environments or simple isolation; use separate directories or repositories when environments differ materially.
- A module is a reusable folder of Terraform configuration with inputs and outputs.
- Call a local module with `module "name" { source = "./path" }`.
- Modules hide complexity, but they also hide the plan. Keep interfaces small and explicit.

## Why it matters

Copying a Terraform folder for every environment works until you have to fix the same bug in five places. Workspaces give you separate state without copying files. Modules give you one definition of a resource group, reused by many stacks. Together they are the usual way to stop duplicating infrastructure code.

They solve different problems, though. A workspace is about **state isolation**; a module is about **code reuse**. Confusing the two leads to a prod workspace that still uses dev defaults, or a module that quietly creates resources in the wrong account.

## Core concepts

### Workspaces

A workspace is a named state instance attached to one configuration:

```bash
terraform workspace list
terraform workspace new dev
terraform workspace select dev
terraform workspace show
```

The current workspace is available as `terraform.workspace`:

```hcl
locals {
  environment   = terraform.workspace
  instance_type = terraform.workspace == "prod" ? "t3.small" : "t2.micro"
}
```

With the S3 backend, each workspace gets its own state object under the configured key prefix. The configuration is identical; only the state and any workspace-aware values differ.

The default workspace always exists. `terraform workspace list` starts with `default`, not with an empty list.

### When workspaces fit

| Situation | Workspaces? | Better option |
| --- | --- | --- |
| Temporary preview environment | Yes | Workspace per PR |
| Dev and prod with the same shape | Sometimes | Separate state keys or directories |
| Dev and prod with different modules or accounts | No | Separate directories or repositories |
| One stack, one state | No | Default workspace |

Workspaces share the same backend and provider configuration. If prod needs a different account, region or approval path, a workspace is the wrong boundary. Use a separate directory with its own backend and credentials.

### Module structure

A module is just a directory of `.tf` files:

```text
modules/web-server/
├─ main.tf
├─ variables.tf
└─ outputs.tf
```

```hcl
# modules/web-server/variables.tf
variable "name" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "ami" {
  type = string
}
```

```hcl
# modules/web-server/main.tf
resource "aws_instance" "this" {
  ami           = var.ami
  instance_type = var.instance_type

  tags = {
    Name = var.name
  }
}
```

```hcl
# modules/web-server/outputs.tf
output "instance_id" {
  value = aws_instance.this.id
}

output "public_ip" {
  value = aws_instance.this.public_ip
}
```

A module has no special syntax. It is a folder with a clear interface: variables in, outputs out, resources hidden.

### Calling the module

```hcl
module "web" {
  source = "./modules/web-server"

  name          = "web-1"
  ami           = "<ami-id>"
  instance_type = "t2.micro"
}

output "web_public_ip" {
  value = module.web.public_ip
}
```

The caller supplies inputs and reads outputs. It does not need to know how the module creates the instance. The module call is a node in the graph, and `module.web` is the address prefix.

### Module sources

| Source | Example | Use |
| --- | --- | --- |
| Local path | `./modules/web-server` | Same repository |
| Git | `git::https://example.com/modules.git//web-server?ref=v1.0.0` | Shared internal module |
| Registry | `terraform-aws-modules/vpc/aws` | Public or private registry |
| S3 / GCS | `s3::https://...` | Artifact-based distribution |

Pin a version or Git ref for anything remote. A module that changes under you makes plans non-reproducible.

### Providers inside modules

A module should declare the providers it needs but usually should not configure them. The root module configures providers and passes them down:

```hcl
# modules/web-server/versions.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 4.0"
    }
  }
}
```

If you need a specific provider configuration, use `providers = { aws = aws.us_east_1 }` in the module call. Do not hard-code credentials or regions inside a reusable module.

### Module versioning

For a registry module, pin the version:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.2"
}
```

For a Git module, pin the ref:

```hcl
module "vpc" {
  source = "git::https://example.com/modules.git//vpc?ref=v1.4.0"
}
```

An unpinned module is a supply-chain risk and a reproducibility problem.

## Commands and examples

```bash
# Workspaces
terraform workspace list
terraform workspace new staging
terraform workspace select staging
terraform workspace show

# Module workflow
terraform init
terraform validate
terraform plan
terraform apply

# See resources created by the module
terraform state list
```

`terraform init` is required after adding a module or changing its source. For a local module, it re-reads the folder; for a remote module, it downloads the pinned version.

### Environment pattern with workspaces

```bash
terraform workspace new dev
terraform apply -var="environment=dev"

terraform workspace new prod
terraform apply -var="environment=prod"
```

Keep the variable values and the workspace name aligned. A `prod` workspace with dev defaults is worse than no workspace at all.

A safer pattern derives the environment from the workspace and validates it:

```hcl
locals {
  environment = terraform.workspace == "default" ? "dev" : terraform.workspace
}

variable "allowed_environments" {
  type    = list(string)
  default = ["dev", "staging", "prod"]
}

resource "terraform_data" "guard" {
  lifecycle {
    precondition {
      condition     = contains(var.allowed_environments, local.environment)
      error_message = "Unknown workspace. Use dev, staging or prod."
    }
  }
}
```

That turns a typo in a workspace name into a clear failure instead of a stray environment.

### Refactoring a module call

Moving a resource into a module changes its address. Use `moved` blocks to keep the object:

```hcl
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.this
}
```

Without it, Terraform plans a destroy/create even though nothing about the object changed.

## Gotchas

- **Workspaces are not environments by themselves.** They separate state, not accounts, variables or approval flows.
- **The default workspace always exists.** Do not assume `terraform workspace list` starts empty.
- **Deleting a workspace does not destroy its resources.** Destroy the resources first, then delete the workspace.
- **A workspace can point at the wrong backend.** Confirm the backend before applying.
- **Modules can hide dangerous defaults.** Read the module's variables and resources before using it.
- **Remote modules need a pinned version.** An unpinned Git ref can change between runs.
- **Module outputs can expose secrets.** Mark sensitive outputs and protect state.
- **Changing a module source can replace resources.** Read the plan for `-/+` actions.
- **Do not nest modules for the sake of it.** A module with one resource and no clear interface adds indirection.
- **A module should not configure providers.** Let the root module own providers and credentials.
- **Workspaces share one backend.** A mistake in the backend affects every workspace.

## Cheat sheet

| Task | Command / syntax |
| --- | --- |
| List workspaces | `terraform workspace list` |
| Create workspace | `terraform workspace new NAME` |
| Select workspace | `terraform workspace select NAME` |
| Current workspace | `terraform workspace show` |
| Delete workspace | `terraform workspace delete NAME` |
| Workspace value | `terraform.workspace` |
| Module folder | `main.tf`, `variables.tf`, `outputs.tf` |
| Call local module | `module "name" { source = "./path" }` |
| Pin a registry module | `version = "x.y.z"` |
| Pin a Git module | `?ref=vX.Y.Z` |
| Module input | `variable` in the module |
| Module output | `output` in the module |
| Read module output | `module.name.output_name` |
| Pass a provider | `providers = { aws = aws.alias }` |

## Practice

1. Create `dev` and `staging` workspaces, apply the same configuration to both, and compare `terraform state list`.
2. Move the EC2 instance from note 09 into a local module with `name`, `ami` and `instance_type` inputs.
3. Consume the module twice with different names and confirm both instances appear in the plan.
4. Add a `moved` block when extracting a resource into the module so the plan shows no replacement.

## Further reading

- [Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces)
- [Modules](https://developer.hashicorp.com/terraform/language/modules)
- [Module sources](https://developer.hashicorp.com/terraform/language/modules/sources)
- [Module composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition)
- [Providers within modules](https://developer.hashicorp.com/terraform/language/modules/develop/providers)
- [Refactoring modules](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
