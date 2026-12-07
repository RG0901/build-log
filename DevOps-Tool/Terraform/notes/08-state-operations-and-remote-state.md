# State Operations and Remote State

## TL;DR

- State is Terraform's record of which real objects it manages and how they map to configuration.
- `state list`, `show`, `rm`, `import` and `pull` are inspection and repair tools, not everyday workflow.
- Local state is fine for a solo lab; teams need a remote backend with locking.
- The common pattern is an S3 bucket for state and a DynamoDB table for the lock. Terraform 1.10+ can lock with S3 alone.
- Do not commit state to git: it contains architecture details and often secrets.

## Why it matters

Losing state does not delete infrastructure, but it makes Terraform forget that it owns it. The next plan tries to create duplicates, and cleanup becomes manual. A shared backend solves two problems at once: everyone reads the same state, and a lock stops two engineers from applying at the same time.

State is also the most sensitive file in a Terraform project. It can contain passwords, keys, connection strings and a full map of your infrastructure. Treat it like a secret, not like source code.

## Core concepts

### What state contains

`terraform.tfstate` is a JSON document that records:

- resource addresses and real object IDs,
- attribute values,
- dependency metadata,
- outputs.

It is a map between configuration and reality, not a backup of the infrastructure. Treat it as sensitive.

### State operations

| Command | Purpose | Caution |
| --- | --- | --- |
| `terraform state list` | List addresses Terraform manages | Read-only |
| `terraform state show ADDRESS` | Print one resource's state | Read-only; an address is required |
| `terraform state pull` | Print the full state as JSON | Contains secrets |
| `terraform state rm ADDRESS` | Stop managing a resource without deleting it | The real object remains |
| `terraform state mv OLD NEW` | Move or rename an address | Writes state; back up first |
| `terraform import ADDRESS ID` | Attach an existing object to state | Writes state; review the plan afterwards |

`terraform state rm` is not a delete command. It removes the resource from state, so Terraform no longer tracks it. The cloud object keeps running and may keep costing money.

### Refreshing state

Terraform refreshes state during `plan` and `apply`. To refresh without changing infrastructure:

```bash
# Review drift only
terraform plan -refresh-only

# Accept the refreshed values
terraform apply -refresh-only
```

Older material often shows `terraform refresh`. It still exists, but `-refresh-only` is the reviewable form: you see the drift before accepting it.

### Importing an existing resource

```bash
# Example: import an existing S3 bucket into a resource block named "assets"
terraform import aws_s3_bucket.assets my-existing-bucket-name
```

The resource block must exist in configuration first. Import writes the object into state, then `terraform plan` shows the difference between the real object and your configuration. Import does not generate configuration for you.

Newer Terraform versions support an `import` block, which keeps the import in version control:

```hcl
import {
  to = aws_s3_bucket.assets
  id = "my-existing-bucket-name"
}
```

Then run `terraform plan` and `terraform apply`. The block is declarative and reviewable, unlike the one-off CLI command.

### Remote state with S3 and DynamoDB

Create the backend resources first, usually in a separate bootstrap folder:

```hcl
resource "aws_s3_bucket" "state" {
  bucket = "<globally-unique-state-bucket>"
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_dynamodb_table" "lock" {
  name         = "TerraweekTable"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

Then configure the backend in the project that uses it:

```hcl
terraform {
  backend "s3" {
    bucket         = "<globally-unique-state-bucket>"
    key            = "env/dev/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "TerraweekTable"
    encrypt        = true
  }
}
```

The `key` is the path inside the bucket. Use one key per environment or stack; do not let unrelated projects share the same state file.

Terraform 1.10 and later can lock with S3 alone, which removes the DynamoDB table:

```hcl
terraform {
  backend "s3" {
    bucket       = "<globally-unique-state-bucket>"
    key          = "env/dev/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Check your Terraform version before choosing. The DynamoDB pattern still works and is common in existing projects.

### How locking works

1. Terraform reads the state object from S3.
2. Before an operation, it writes a lock (a DynamoDB item or a `.tflock` object).
3. Other runs see the lock and wait or fail instead of writing concurrently.
4. The lock is released when the operation finishes.

If a run crashes and leaves a stale lock, Terraform reports it. Confirm that no other apply is running before forcing an unlock.

### Why not git

- State can contain secrets and private infrastructure details.
- Git is not a locking mechanism.
- Two engineers can overwrite each other's state on a merge.
- Every change creates noisy diffs in a file nobody should review by hand.

Remote state with versioning and locking is the practical default for teams.

## Commands and examples

```bash
# List addresses
terraform state list

# Inspect one resource
terraform state show aws_instance.web

# Print the full state as JSON
terraform state pull

# Save a local copy for inspection only
terraform state pull > state-backup.json

# Move an address without destroying the object
terraform state mv aws_instance.old aws_instance.new

# Stop managing one resource (does not delete it)
terraform state rm aws_instance.web

# Import an existing object
terraform import aws_instance.web i-0123456789abcdef0

# After changing the backend block
terraform init -migrate-state

# Review drift
terraform plan -refresh-only
```

### Backend migration

Changing from local state to S3, or changing the bucket or key, requires `terraform init`. Terraform detects the backend change and asks whether to migrate the existing state. Read the prompt and confirm before continuing.

Use `-reconfigure` when you intentionally want to ignore the old backend:

```bash
terraform init -reconfigure
```

Do not use `-reconfigure` to skip a migration you do not understand.

### Back up before surgery

```bash
# Local state
cp terraform.tfstate terraform.tfstate.backup

# Remote state
terraform state pull > "state-$(date +%Y%m%d-%H%M%S).json"
```

State operations are hard to undo. A backup turns a mistake into an inconvenience.

## Gotchas

- **`state rm` does not destroy anything.** The real resource keeps running and billing.
- **`state rm` needs an address.** Use `terraform state rm ADDRESS`; an empty bracket form is not valid.
- **`state pull` prints secrets.** Do not paste it into a ticket or chat.
- **`import` does not create configuration.** Write the resource block first and reconcile the plan.
- **A stale lock is not always safe to force-unlock.** Check that no apply is still running.
- **S3 state needs versioning.** Enable bucket versioning so an accidental overwrite can be recovered.
- **The backend bucket must already exist.** Terraform cannot create the bucket that stores its own state in the same configuration.
- **One state per environment or stack.** Sharing state couples unrelated changes.
- **DynamoDB locking is version-dependent.** Newer Terraform versions also support S3-native locking with `use_lockfile`; check your version before choosing.
- **Backend credentials are separate from provider credentials in some setups.** Confirm the backend can read and write the bucket and lock table.
- **State can grow large.** Use a remote backend and split stacks when a single state becomes slow or risky.
- **Encryption at rest is not access control.** Restrict IAM and bucket policy as well.

## Cheat sheet

| Task | Command |
| --- | --- |
| List resources | `terraform state list` |
| Show one resource | `terraform state show ADDRESS` |
| Print full state | `terraform state pull` |
| Move an address | `terraform state mv OLD NEW` |
| Stop managing | `terraform state rm ADDRESS` |
| Import | `terraform import ADDRESS ID` |
| Review drift | `terraform plan -refresh-only` |
| Accept refresh | `terraform apply -refresh-only` |
| Migrate backend | `terraform init -migrate-state` |
| Ignore old backend | `terraform init -reconfigure` |
| State bucket | `aws_s3_bucket` + versioning |
| Lock table | `aws_dynamodb_table` with `LockID` |
| S3-native lock | `use_lockfile = true` |

## Practice

1. Apply a small stack, run `state list`, then remove one resource from state and confirm the real object still exists.
2. Import that object back with `terraform import` and reconcile the plan.
3. Create a state bucket and lock table, migrate a local project to the S3 backend, and confirm a second run waits for the lock.
4. Rewrite the import as an `import` block and confirm the plan is the same.

## Further reading

- [State](https://developer.hashicorp.com/terraform/language/state)
- [Backends](https://developer.hashicorp.com/terraform/language/backend)
- [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [State commands](https://developer.hashicorp.com/terraform/cli/commands/state)
- [Import](https://developer.hashicorp.com/terraform/cli/commands/import)
- [Refreshing state](https://developer.hashicorp.com/terraform/cli/commands/plan#refresh-only-mode)
