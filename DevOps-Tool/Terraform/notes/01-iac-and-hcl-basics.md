# Infrastructure as Code and HCL Basics

## TL;DR

- Terraform is a declarative infrastructure tool: you describe the end state, not the steps.
- Configuration is written in **HCL** (HashiCorp Configuration Language).
- A **provider** is a plugin that talks to an API (AWS, Docker, local files, and so on).
- A **resource** is one object Terraform manages, addressed as `<type>.<local-name>`.
- Terraform records what it created in a **state file**; that file is how it maps config to real objects.

## Why it matters

Clicking through a console is fast once and impossible to repeat, review or roll back. Terraform turns infrastructure into text: versioned in git, reviewed in pull requests, and reproducible across environments. The state file is what lets Terraform know what already exists instead of duplicating it.

The practical case for Terraform is not only repeatability. It shortens deployments, reduces manual error, keeps environments consistent, and avoids paying for resources nobody remembers creating. It is also provider-agnostic: the same workflow can manage AWS, Azure, GCP, Docker or a local file.

## Core concepts

### Infrastructure as Code

Infrastructure as Code (IaC) means the desired state of your infrastructure lives in files under version control, not in a console or someone's memory. That gives you:

- **Review** - a plan is a diff you can read before applying.
- **Repeatability** - the same code produces the same environment.
- **Recoverability** - a lost environment can be rebuilt from code.
- **Auditability** - git history records who changed what and why.

### Terraform vs CloudFormation

| Tool | Cloud scope | Configuration language | Best fit |
| --- | --- | --- | --- |
| Terraform | Any provider with a Terraform plugin | HCL | Multi-cloud, mixed providers, one workflow |
| CloudFormation | AWS only | JSON or YAML | AWS-native stacks with no outside providers |

CloudFormation is a reasonable choice when everything lives in AWS and the team already uses AWS-native tooling. Terraform is the better fit when the stack crosses providers, or when you want the same commands and state model for every environment.

### Declarative vs imperative

- **Imperative:** run these steps in this order.
- **Declarative:** here is the desired end state; work out the steps.

Terraform is declarative. You describe resources; Terraform builds a dependency graph and decides the order. If a resource already exists and matches, Terraform does nothing. If a property changed, Terraform computes the smallest change it can make.

### HCL block syntax

```hcl
<block_type> "<label>" "<label>" {
  argument = value
}
```

Most blocks have labels. A resource block has two:

```hcl
resource "local_file" "pet" {
  filename = "/tmp/pets.txt"
  content  = "we love pets"
}
```

| Part | Value | Meaning |
| --- | --- | --- |
| Block type | `resource` | What kind of block this is |
| First label | `local_file` | Resource type, prefixed by the provider name (`local`) |
| Second label | `pet` | Local name used inside this configuration |
| Address | `local_file.pet` | How other parts of the config refer to it |

A common confusion is to read `local_file.pet` as "provider `local`, name `pet`". More precisely: the resource **type** is `local_file`, the **provider** is `local`, and `pet` is the **local name**. Terraform usually infers the provider from the resource type prefix, unless you declare a provider alias.

### Other block types

Beyond `resource`, you will meet:

| Block | Purpose |
| --- | --- |
| `terraform` | Terraform and provider version requirements, backend |
| `provider` | Provider configuration (region, credentials, endpoint) |
| `variable` | Input value |
| `output` | Value exposed after apply |
| `locals` | Named expressions reused inside the module |
| `data` | Read existing objects without managing them |
| `module` | Call a reusable group of resources |

### Providers

Providers are distributed separately from Terraform and downloaded by `terraform init`.

Common examples:

| Provider | Use |
| --- | --- |
| `hashicorp/local` | Local files |
| `hashicorp/random` | Random values |
| `hashicorp/aws` | AWS resources |
| `hashicorp/null` | No-op resources for orchestration |
| `kreuzwerker/docker` | Docker images and containers |

Provider source addresses live in the public registry, for example `registry.terraform.io/hashicorp/local`.

### State, briefly

Terraform keeps a **state file** that maps each resource address to a real object ID and remembers its last-known attributes. That is how it knows the difference between "create this" and "this already exists". The workflow and state model are covered in [Workflow and state](02-workflow-and-state.md), and remote state in [State operations and remote state](08-state-operations-and-remote-state.md).

### The core workflow

```text
write HCL -> terraform init -> terraform plan -> terraform apply
```

`init` downloads providers and modules. `plan` compares configuration, state and real infrastructure. `apply` executes the plan after confirmation. `destroy` reverses it.

## Commands and examples

### Install and verify

```bash
# Install Terraform from the official page, then:
terraform --version
```

Official install guide: <https://developer.hashicorp.com/terraform/install>

### First configuration

Create `main.tf`:

```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
    }
  }
}

resource "local_file" "pet" {
  filename = "/tmp/pets.txt"
  content  = "we love pets"
}
```

```bash
terraform init      # download the local provider
terraform validate  # check syntax and references
terraform plan      # show what would change
terraform apply     # create the file

cat /tmp/pets.txt   # "we love pets"
```

On Windows, use a path such as `C:/temp/pets.txt` or a relative path. `local_file` accepts both.

### What `terraform init` creates

```text
.terraform/                  # downloaded providers and modules
.terraform.lock.hcl          # provider version lock file (commit this)
```

`terraform init` is safe to re-run. It is required after adding a provider, changing a provider version, or adding a module.

### Read the plan

```text
Terraform will perform the following actions:

  # local_file.pet will be created
  + resource "local_file" "pet" {
      + content  = "we love pets"
      + filename = "/tmp/pets.txt"
      + id       = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

The `+`, `~`, `-`, `-/+` and `<=` symbols tell you create, update, destroy, replace and read. Read them before every apply.

## Gotchas

- **A provider is not a resource.** `local` is the provider; `local_file` is the resource type; `pet` is the local name.
- **`terraform init` is required** after adding or changing a provider, and on a fresh clone.
- **Paths are platform-specific.** `/tmp/pets.txt` assumes a Linux or macOS host. Use a relative path or the correct absolute path for your OS.
- **HCL strings need quotes.** Numbers and booleans do not (`length = 16`, `special = true`).
- **All `.tf` files in a directory are one module.** You do not need to import files explicitly, and duplicate resource addresses across files are an error.
- **Do not edit the state file by hand.** Use Terraform commands.
- **The provider version matters.** Behaviour and attributes can differ between major versions; pin them.
- **`terraform apply` is not reversible for all resources.** Some changes destroy data; read the plan.
- **HCL is not JSON.** It looks similar, but blocks, comments and expressions are different.

## Cheat sheet

| Task | Command / syntax |
| --- | --- |
| Check version | `terraform --version` |
| Download providers | `terraform init` |
| Format files | `terraform fmt` |
| Validate config | `terraform validate` |
| Preview changes | `terraform plan` |
| Apply changes | `terraform apply` |
| Destroy | `terraform destroy` |
| Resource block | `resource "type" "name" { ... }` |
| Resource address | `type.name` |
| Provider registry | `registry.terraform.io/<namespace>/<provider>` |

## Practice

1. Write a `local_file` resource that writes your name into a temporary file, then apply it.
2. Add a second file resource in a separate `.tf` file and confirm `terraform plan` sees both.
3. Break the syntax on purpose and read the `terraform validate` error.
4. Add `terraform fmt` to your loop and note how it rewrites alignment.

## Further reading

- [Terraform introduction](https://developer.hashicorp.com/terraform/intro)
- [HCL configuration syntax](https://developer.hashicorp.com/terraform/language/syntax/configuration)
- [Providers](https://developer.hashicorp.com/terraform/language/providers)
- [Resources](https://developer.hashicorp.com/terraform/language/resources)
- [Terraform registry](https://registry.terraform.io/)
- [Install Terraform](https://developer.hashicorp.com/terraform/install)
