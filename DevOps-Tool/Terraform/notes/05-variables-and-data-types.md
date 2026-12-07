# Variables, Data Types and Environment Inputs

## TL;DR

- Put reusable values in `variables.tf` and reference them as `var.<name>`.
- A variable can have a `default`, a `type` and a `description`; only `type` is required.
- Terraform type constraints include primitives (`string`, `number`, `bool`), collections (`list`, `set`, `map`) and structural types (`object`, `tuple`).
- Collection types need an element type in current Terraform: `map(string)`, not bare `map`.
- Values can come from defaults, `terraform.tfvars`, `-var`, `-var-file` or `TF_VAR_<name>`.

## Why it matters

Hard-coded values turn one reusable configuration into a pile of copies. Variables keep the resource definition stable while the environment changes: file names, regions, instance sizes, bucket names and feature flags. They also make a plan readable, because the values that differ between dev and prod are visible in one place.

Variables are also a contract. A typed variable with validation fails fast on a bad input instead of creating a half-configured resource.

## Core concepts

### Declaring and using a variable

```hcl
# variables.tf
variable "filename" {
  description = "Absolute or relative path for the generated file"
  type        = string
  default     = "pets.txt"
}

variable "content" {
  description = "Text written into the file"
  type        = string
  default     = "we love pets"
}
```

```hcl
# main.tf
resource "local_file" "pets" {
  filename = var.filename
  content  = var.content
}
```

The resource stays the same. Only the variable values change.

### Variable blocks

| Argument | Purpose | Notes |
| --- | --- | --- |
| `type` | Restricts the value shape | Recommended in every variable |
| `default` | Value used when nothing is supplied | Makes the variable optional |
| `description` | Human-readable purpose | Shows in `terraform plan` and docs |
| `sensitive` | Hides the value in CLI output | The value is still stored in state |
| `validation` | Custom rule for accepted values | Useful for regions, sizes and names |
| `nullable` | Whether `null` is allowed | Defaults to `true` |
| `ephemeral` | Value not stored in state (newer Terraform) | For short-lived secrets; check your version |

A variable without a default is required. Terraform prompts for it during `plan` or `apply` if no other value is supplied.

### Type constraints

| Type | Example value | Shape |
| --- | --- | --- |
| `string` | `"us-east-1"` | Text |
| `number` | `2` | Numeric |
| `bool` | `true` | Boolean |
| `list(string)` | `["a", "b"]` | Ordered collection |
| `set(string)` | `toset(["a", "b"])` | Unordered, unique collection |
| `map(string)` | `{ dev = "t3.micro" }` | Key/value pairs |
| `object({...})` | `{ name = "web", ports = [80, 443] }` | Fixed keys, typed values |
| `tuple([...])` | `["web", 80]` | Fixed length and types |

Bare `type = map` and `type = list` are not valid in current Terraform. Use an element type:

```hcl
variable "content_map" {
  type = map(string)
  default = {
    key1 = "value1"
    key2 = "value2"
  }
}

variable "ports" {
  type    = list(number)
  default = [80, 443]
}
```

`any` is the escape hatch when the type is genuinely unknown, but it gives up validation. Prefer a concrete type.

### Using a map

```hcl
resource "local_file" "map_test" {
  filename = var.content_map["key1"]
  content  = var.content_map["key2"]
}
```

For an object, use attribute access instead: `var.server.name`.

### Environment variables

Terraform reads variables from environment variables named `TF_VAR_<variable_name>`:

```bash
# Correct: underscores match the Terraform variable name
export TF_VAR_filename="pets.txt"
export TF_VAR_content="we love pets"

terraform plan
```

Use `TF_VAR_devops_trainer`, not `TF_VAR_devops-trainer`. A hyphen is not valid in a shell variable name, so the latter will not be read as a Terraform input.

On PowerShell:

```powershell
$env:TF_VAR_filename = "pets.txt"
$env:TF_VAR_content  = "we love pets"
```

### Value precedence

Terraform uses the first value it finds, in this order:

1. `-var` or `-var-file` on the command line.
2. `*.auto.tfvars` and `*.auto.tfvars.json` (lexical order).
3. `terraform.tfvars` and `terraform.tfvars.json`.
4. `TF_VAR_*` environment variables.
5. The variable's `default`.

The exact ordering matters most when the same value is set in two places. Keep one source of truth per environment.

### Validation

```hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging or prod."
  }
}
```

Validation runs during `plan` and `apply`, before any resource changes. It is the cheapest place to catch a typo.

## Commands and examples

```bash
# See the values Terraform will use
terraform plan

# Override one value for a single run
terraform plan -var="filename=prod.txt"

# Load an environment-specific file
terraform plan -var-file="prod.tfvars"

# Outputs can expose variables too
terraform output devops_trainer
```

```hcl
# outputs.tf
output "devops_trainer" {
  value = var.devops_trainer
}
```

Example `prod.tfvars`:

```hcl
filename = "prod.txt"
content  = "production content"
```

### Marking secrets as sensitive

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

`sensitive = true` hides the value in CLI output, but the value is still present in state. Protect the state backend and avoid printing secrets in outputs.

For secrets that should not live in state at all, use a secret manager data source or the newer ephemeral values, and check the Terraform version before relying on them.

## Gotchas

- **Bare `map` and `list` are not valid element types.** Use `map(string)`, `map(any)`, `list(string)`, `list(number)` and so on.
- **A variable with no default is required.** If it is missing, Terraform prompts or fails in automation.
- **Hyphens in environment variable names break the mapping.** Use underscores: `TF_VAR_devops_trainer`.
- **TF_VAR values are not a secret store.** Environment variables can leak through process listings, CI logs and shell history.
- **`terraform.tfvars` is loaded automatically**, which can surprise you when an old file still exists.
- **Changing a variable type can break references.** Plan type changes deliberately.
- **Sensitive values are still in state.** `sensitive` hides output, not storage.
- **Do not commit real `.tfvars` files** if they contain account IDs, passwords or private hostnames.
- **Precedence is not intuitive.** A leftover `TF_VAR_*` can silently override a default.
- **Validation only runs on known values.** A value derived from a resource attribute may not be checkable at plan time.

## Cheat sheet

| Task | Syntax / command |
| --- | --- |
| Declare a variable | `variable "name" { type = string }` |
| Reference a value | `var.name` |
| Map lookup | `var.map["key"]` |
| List type | `list(string)` |
| Map type | `map(string)` |
| Object type | `object({ name = string })` |
| Environment input | `TF_VAR_name=value` |
| Override at runtime | `terraform plan -var="name=value"` |
| Variable file | `terraform plan -var-file="prod.tfvars"` |
| Sensitive input | `sensitive = true` |
| Validate input | `validation { condition = ... }` |

## Practice

1. Move the `local_file` filename and content into `variables.tf`, then override both with `-var`.
2. Create a `map(string)` of environment names and write one file per entry with `for_each`.
3. Add a `validation` block that rejects an empty filename and confirm `terraform plan` fails.
4. Set the same variable with `TF_VAR_*`, `terraform.tfvars` and `-var`, and confirm which value wins.

## Further reading

- [Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
- [Type constraints](https://developer.hashicorp.com/terraform/language/expressions/type-constraints)
- [Variable validation](https://developer.hashicorp.com/terraform/language/values/variables#custom-validation-rules)
- [Environment variables](https://developer.hashicorp.com/terraform/cli/config/environment-variables)
- [Sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
