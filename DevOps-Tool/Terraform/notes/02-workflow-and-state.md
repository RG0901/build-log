# Terraform Workflow and State

## TL;DR

- The core loop is `init -> validate -> plan -> apply`.
- `plan` is a dry run; read it before every `apply`.
- `terraform.tfstate` maps configuration to real resources and stores metadata.
- State can contain sensitive values. Do not commit local state for real projects.
- `destroy` is the reverse of `apply` and deletes real infrastructure.

## Why it matters

Terraform's safety comes from the plan step: you see creates, updates and destroys before anything happens. State is what makes that possible. Losing state does not delete resources, but Terraform forgets it owns them, which leads to duplicates or manual cleanup.

The workflow also enforces discipline. A plan reviewed by a second person catches the accidental replacement, the wrong region and the forgotten `count` change that would otherwise reach production.

## Core concepts

### The workflow

| Step | Command | What it does |
| --- | --- | --- |
| Initialise | `terraform init` | Downloads providers/modules, creates `.terraform/` and the lock file |
| Format | `terraform fmt` | Rewrites files to canonical HCL style (optional, safe) |
| Validate | `terraform validate` | Checks syntax and internal references; no API calls |
| Plan | `terraform plan` | Compares config, state and real infrastructure |
| Apply | `terraform apply` | Executes the plan after confirmation |
| Destroy | `terraform destroy` | Plans and deletes managed resources |

`init` is safe to re-run. `fmt` and `validate` are local and do not touch infrastructure. `plan` reads real resources (a refresh) unless you pass `-refresh=false`.

### Reading a plan

| Symbol | Meaning |
| --- | --- |
| `+` | Create |
| `~` | Update in place |
| `-` | Destroy |
| `-/+` | Replace (destroy then create) |
| `<=` | Read (data source) |

The summary line is the fastest check: `Plan: X to add, Y to change, Z to destroy`. If the numbers do not match your intent, stop. A `-/+` on a database or bucket deserves extra attention because it destroys data.

Newer Terraform versions also show a `-/-` symbol for a "destroy and recreate" where the replacement is deferred, and `(known after apply)` for values that do not exist until the object is created.

### State

`terraform.tfstate` is a JSON file that records:

- which resources Terraform manages,
- the mapping between config addresses and real object IDs,
- attribute values and dependency metadata,
- outputs.

For a solo lab, local state is fine. For teams, use a remote backend (S3 + DynamoDB, Terraform Cloud, and so on) with locking. The full setup, including state commands and migration, is in [State operations and remote state](08-state-operations-and-remote-state.md).

```bash
# List resources in state
terraform state list

# Show one resource; an address is required
terraform state show local_file.pet
```

### Refresh and drift

Terraform refreshes state during `plan` and `apply` by default. If someone changed a resource in the console, the refresh notices it:

- if the change is outside the configuration, Terraform plans to revert it,
- if the change is harmless, you can accept it with `-refresh-only`,
- if you want to keep it, update the configuration to match.

`terraform plan -refresh-only` shows drift without changing infrastructure. `terraform apply -refresh-only` writes the refreshed values into state.

### Target and replace

Two flags are useful and easy to misuse:

```bash
# Apply only one resource and its dependencies (surgical, but easy to leave drift)
terraform apply -target=local_file.pet

# Force replacement of one resource without changing its config
terraform apply -replace=local_file.pet
```

`-target` is a repair tool, not a normal workflow. Use it to unblock a specific resource, then run a full plan again.

## Commands and examples

```bash
# Start a project
terraform init

# Optional formatting
terraform fmt

# Static checks
terraform validate

# Preview. Read this output carefully.
terraform plan

# Save a plan file and apply exactly that plan
terraform plan -out=tfplan
terraform apply tfplan

# Apply. Add -auto-approve only in automation you trust.
terraform apply

# Inspect state
terraform state list
terraform state show local_file.pet

# Show outputs
terraform output

# Review drift only
terraform plan -refresh-only

# Destroy everything managed by this configuration (destructive)
terraform destroy
```

Typical `plan` output:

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

Saving a plan with `-out` makes the apply deterministic. The plan file is binary and should not be committed.

### The apply prompt

`terraform apply` prints the plan again and asks for confirmation. In automation, `-auto-approve` skips the prompt. Only use it after a plan has been reviewed elsewhere, for example in a CI job that posts the plan to a pull request.

## Gotchas

- **`state show` needs an address.** `terraform state show local_file.pet` is the usable form; without an address it errors.
- **State is not a backup.** Back it up or use a remote backend with versioning.
- **State can contain secrets.** Plaintext local state may include passwords and keys. Restrict access and never commit it for real projects.
- **Do not commit `.terraform/`.** It contains downloaded binaries.
- **Do commit `.terraform.lock.hcl`.** It pins provider versions for reproducibility.
- **A lost state file does not delete resources.** Terraform simply no longer knows about them; use `terraform import` to reattach.
- **`plan` can still surprise you.** Read replacements (`-/+`); they destroy and recreate.
- **`-auto-approve` skips the human check.** Use it only in CI with a reviewed plan.
- **Remote state needs locking.** Without it, concurrent applies can corrupt state.
- **Provider changes require `init -upgrade` or a fresh `init`.**
- **`-target` leaves drift.** It applies part of the configuration; a later full plan will catch the rest.
- **`terraform destroy` uses the same plan logic.** Read its plan too; it can remove more than you expect.

## Cheat sheet

| Task | Command |
| --- | --- |
| Initialise | `terraform init` |
| Format | `terraform fmt` |
| Validate | `terraform validate` |
| Preview | `terraform plan` |
| Save a plan | `terraform plan -out=tfplan` |
| Apply a saved plan | `terraform apply tfplan` |
| Apply | `terraform apply` |
| Destroy | `terraform destroy` |
| List state | `terraform state list` |
| Show resource | `terraform state show ADDRESS` |
| Outputs | `terraform output` |
| Review drift | `terraform plan -refresh-only` |
| Upgrade providers | `terraform init -upgrade` |

## Practice

1. Apply the `local_file` example, then change the content and read the `~ update` plan before applying.
2. Run `terraform state list` and `terraform state show local_file.pet`.
3. Back up the state file, delete it, run `plan`, and observe that Terraform wants to recreate the resource. Restore the backup afterwards.
4. Save a plan with `-out`, then apply it and confirm the output matches the saved plan.

## Further reading

- [Terraform CLI: init](https://developer.hashicorp.com/terraform/cli/commands/init)
- [Terraform CLI: plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [Terraform CLI: apply](https://developer.hashicorp.com/terraform/cli/commands/apply)
- [State](https://developer.hashicorp.com/terraform/language/state)
- [Remote state and backends](https://developer.hashicorp.com/terraform/language/backend)
- [Install Terraform](https://developer.hashicorp.com/terraform/install)
