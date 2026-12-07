# Multiple Resources and Outputs

## TL;DR

- You can declare many resources in one file, or split them across `.tf` files in the same directory.
- References between resources create an implicit dependency graph; Terraform orders operations for you.
- Outputs expose values after apply and can feed other tooling.
- `random_string` generates a value without creating infrastructure.
- Use `random_string.rand_str.result` for a single resource; the `[*]` splat is for `count` and `for_each`.

## Why it matters

Real configurations are graphs, not lists: a container needs an image, a DNS record needs a load balancer, an app needs a database endpoint. References express those dependencies once, and Terraform handles ordering, retries and replacements. Outputs make the result usable by humans and automation.

Getting the graph right is what makes Terraform safe to change. A missing reference means Terraform may try to create a consumer before its dependency exists; an extra reference means unrelated resources churn together.

## Core concepts

### Multiple resources, multiple files

```text
project/
├─ main.tf
├─ random.tf
└─ outputs.tf
```

Terraform loads every `.tf` file in the working directory as one module. File names are for humans; the graph is built from references. You can move a resource between files without changing its address, as long as the type and local name stay the same.

### Implicit dependencies

```hcl
resource "random_string" "suffix" {
  length  = 6
  special = false
}

resource "local_file" "name" {
  filename = "/tmp/${random_string.suffix.result}.txt"
  content  = "generated"
}
```

The `local_file` references `random_string.suffix.result`, so Terraform creates the random value first. No explicit ordering is required. The dependency is recorded in the graph and in state.

### Explicit dependencies

When two resources are related but no attribute is shared, use `depends_on`:

```hcl
resource "local_file" "after" {
  filename   = "/tmp/after.txt"
  content    = "written second"
  depends_on = [local_file.name]
}
```

Use it sparingly. A missing reference is usually the real bug; `depends_on` hides it.

### The `random_string` example

```hcl
resource "random_string" "rand-str" {
  length           = 16
  special          = true
  override_special = "+={}"
}

output "rand-str" {
  value = random_string.rand-str[*].result
}
```

That works, but the splat is unnecessary here. With a single resource, read the attribute directly.

### Outputs

```hcl
output "file_path" {
  description = "Where the file was written"
  value       = local_file.pet.filename
}

output "random_value" {
  value     = random_string.rand-str.result
  sensitive = true
}
```

```bash
terraform output
terraform output -json
terraform output random_value
```

Outputs are stored in state. They are how one module exposes a value to its caller and how one stack hands a value to a script or another stack.

### Referencing and expressions

| Pattern | Example | When |
| --- | --- | --- |
| Direct attribute | `local_file.pet.filename` | One resource |
| Splat | `aws_instance.web[*].public_ip` | `count` |
| Map lookup | `aws_instance.web["web-1"].id` | `for_each` |
| `for` expression | `[for i in aws_instance.web : i.id]` | Transform a collection |
| `one()` | `one(aws_instance.web[*].id)` | Assert exactly one element |

The splat is convenient for `count`. For `for_each`, the result is a map keyed by the instance key, so a `for` expression or map lookup is usually clearer than a splat.

## Commands and examples

```bash
# Regenerate the plan after adding resources
terraform init
terraform validate
terraform plan
terraform apply

# Inspect a single object in state
terraform state show random_string.rand_str

# Read outputs
terraform output
terraform output -json
terraform output -raw file_path
```

### Recommended form

```hcl
resource "random_string" "rand_str" {
  length           = 16
  special          = true
  override_special = "+={}"
}

output "rand_str" {
  value = random_string.rand_str.result
}
```

### Splat only when there are many instances

```hcl
resource "random_string" "suffix" {
  count   = 3
  length  = 6
  special = false
}

output "suffixes" {
  value = random_string.suffix[*].result
}
```

For `for_each`, the equivalent is a map lookup or a `for` expression rather than a splat. See [Meta-arguments, conditionals and lifecycle](07-meta-arguments-and-conditionals.md).

### Renaming without destroying

If you change a resource's local name, Terraform sees a different address and plans a destroy/create. Use a `moved` block to tell it the object is the same:

```hcl
moved {
  from = local_file.old_name
  to   = local_file.new_name
}
```

`terraform state mv` does the same thing imperatively. Prefer `moved` in version control because it is reviewable and travels with the config.

## Gotchas

- **`[*]` is not required for a single resource.** It produces a one-element list and makes the output harder to consume. Use the direct attribute unless you use `count` or `for_each`.
- **`state show` needs an address.** Use `terraform state show random_string.rand-str`.
- **Hyphens are legal in Terraform identifiers but confusing.** `rand-str` works; prefer `rand_str` to avoid ambiguity with subtraction.
- **Outputs are stored in state.** Do not put secrets in outputs unless you mark them `sensitive` and protect the state.
- **`sensitive = true` hides CLI output, not state.** The value is still in the state file.
- **Changing a resource address renames it in state.** Terraform may plan a destroy/create unless you use `moved` blocks or `terraform state mv`.
- **Outputs do not create anything.** They only expose values that already exist.
- **A reference to a whole resource creates a dependency on all its attributes.** Reference the specific attribute you need to keep the graph tight.
- **`for` expressions are eager.** They evaluate the whole collection; use `for_each` for creating many resources instead.

## Cheat sheet

| Task | Syntax / command |
| --- | --- |
| Declare a resource | `resource "type" "name" { ... }` |
| Reference an attribute | `type.name.attribute` |
| Declare an output | `output "name" { value = ... }` |
| Read outputs | `terraform output` |
| JSON outputs | `terraform output -json` |
| Raw output | `terraform output -raw NAME` |
| Mark sensitive | `sensitive = true` |
| List resources | `terraform state list` |
| Show a resource | `terraform state show ADDRESS` |
| Splat many instances | `type.name[*].attribute` |
| Rename safely | `moved { from = ... to = ... }` |

## Practice

1. Add a `random_string` and a `local_file` whose filename uses the random value. Confirm the ordering in `plan`.
2. Expose the filename as an output and read it with `terraform output`.
3. Convert the single random resource into `count = 3` and update the output to a splat expression.
4. Rename a resource and use a `moved` block so the plan shows no destroy/create.

## Further reading

- [Resources](https://developer.hashicorp.com/terraform/language/resources)
- [Output values](https://developer.hashicorp.com/terraform/language/values/outputs)
- [Splat expressions](https://developer.hashicorp.com/terraform/language/expressions/splat)
- [`moved` blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [`random_string` provider docs](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string)
