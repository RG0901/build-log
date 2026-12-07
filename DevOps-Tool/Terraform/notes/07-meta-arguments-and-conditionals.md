# Meta-arguments, Conditionals and Lifecycle

## TL;DR

- `count` creates a numbered list of instances; `for_each` creates a map keyed by stable names.
- Use `for_each` when the identity of each instance matters, and `count` for identical clones.
- `depends_on` adds an explicit dependency when no attribute reference exists.
- `lifecycle` controls replacement behaviour: create first, protect, or ignore selected changes.
- The ternary operator (`condition ? true_value : false_value`) is the usual way to branch by environment.

## Why it matters

A single resource is easy. Twenty near-identical resources are where configurations become fragile. Meta-arguments let one block describe many objects, and `lifecycle` stops Terraform from doing something technically correct but operationally wrong, such as destroying a database before creating its replacement.

The choice between `count` and `for_each` is the difference between "change one server" and "replace three servers because an index shifted". That single decision prevents a lot of incidents.

## Core concepts

### `count`

```hcl
resource "aws_instance" "web" {
  count         = 2
  ami           = "<ami-id>"
  instance_type = "t2.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

`count.index` is zero-based. The instances are addressed as `aws_instance.web[0]` and `aws_instance.web[1]`.

```hcl
output "public_ips" {
  value = aws_instance.web[*].public_ip
}
```

The splat returns a list in index order.

### `for_each` with a set

```hcl
locals {
  instance_names = toset(["web-1", "web-2"])
}

resource "aws_instance" "web" {
  for_each      = local.instance_names
  ami           = "<ami-id>"
  instance_type = "t2.micro"

  tags = {
    Name = each.key
  }
}
```

With a set, `each.key` and `each.value` are the same value. Instances are addressed as `aws_instance.web["web-1"]`.

### `for_each` with a map

```hcl
locals {
  instances = {
    web-1 = "<ami-1>"
    web-2 = "<ami-2>"
  }
}

resource "aws_instance" "web" {
  for_each      = local.instances
  ami           = each.value
  instance_type = "t2.micro"

  tags = {
    Name = each.key
  }
}
```

This is the useful form when each instance differs. Removing `web-2` from the map destroys only that instance; the others keep their identities.

### `count` vs `for_each`

| | `count` | `for_each` |
| --- | --- | --- |
| Best for | Identical clones | Named, stable instances |
| Address | `resource.name[0]` | `resource.name["key"]` |
| Removing an item | Shifts indices and can replace others | Removes only the matching key |
| Output shape | List | Map |
| Input type | Number | Map or set |

Changing a list passed to `count` can renumber instances and cause unnecessary replacements. Prefer `for_each` when the instances have meaningful names.

### `depends_on`

Terraform usually infers dependencies from references:

```hcl
resource "aws_instance" "web" {
  # The security group reference creates the dependency automatically
  vpc_security_group_ids = [aws_security_group.web.id]
}
```

When there is no attribute reference, use `depends_on`:

```hcl
resource "aws_instance" "web" {
  ami           = "<ami-id>"
  instance_type = "t2.micro"

  depends_on = [aws_security_group.web]
}
```

Use it sparingly. Explicit dependencies make the graph harder to understand and can hide a missing reference.

### `lifecycle`

```hcl
resource "aws_instance" "web" {
  ami           = "<ami-id>"
  instance_type = "t2.micro"

  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
    ignore_changes        = [tags["LastReviewed"]]
  }
}
```

| Setting | Effect | Use when |
| --- | --- | --- |
| `create_before_destroy` | Creates the replacement before destroying the old object | Downtime matters and the provider supports it |
| `prevent_destroy` | Refuses a plan that would destroy the resource | The resource is critical or stateful |
| `ignore_changes` | Ignores selected attribute changes | An external system manages a field |
| `replace_triggered_by` | Replaces when another resource changes | A dependent object must be rebuilt |
| `precondition` / `postcondition` | Custom checks around the resource | You need a guardrail the type system cannot express |

`prevent_destroy` is a guardrail, not a backup. It stops Terraform from deleting the resource but does not protect against manual deletion in the console.

### Conditional expressions

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  instance_type = var.environment == "prod" ? "t3.small" : "t2.micro"
  bucket_prefix = var.environment == "prod" ? "prod-assets" : "dev-assets"
}
```

A ternary is an expression, not a block. Keep it short; if the logic needs comments, move it into locals or separate environment files.

### `dynamic` blocks

When a resource needs a repeated nested block, `dynamic` builds it from a collection:

```hcl
variable "ingress_ports" {
  type    = list(number)
  default = [22, 80, 443]
}

resource "aws_security_group" "web" {
  name = "web"

  dynamic "ingress" {
    for_each = var.ingress_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

`dynamic` is powerful but hard to read. Prefer a `for_each` over resources when the repeated thing is a whole resource, not a nested block.

## Commands and examples

```bash
# See how count/for_each change the addresses
terraform plan

# List the resulting addresses in state
terraform state list

# Show one keyed instance
terraform state show 'aws_instance.web["web-1"]'
```

For a conditional environment:

```bash
terraform plan -var="environment=prod"
terraform apply -var="environment=prod"
```

### Converting `count` to `for_each` safely

Changing the meta-argument changes every address, so Terraform plans to destroy and recreate. Use `moved` blocks to preserve the objects:

```hcl
moved {
  from = aws_instance.web[0]
  to   = aws_instance.web["web-1"]
}

moved {
  from = aws_instance.web[1]
  to   = aws_instance.web["web-2"]
}
```

Write one `moved` block per instance, then confirm the plan shows moves rather than destroys.

## Gotchas

- **`count` indices are not identities.** Removing an item from the middle of a list can replace later instances.
- **`for_each` needs a map or set, not a list.** Use `toset(...)` or a map.
- **Keys must be known at plan time.** A `for_each` key derived from an unknown value fails.
- **`depends_on` is not a readiness check.** It orders creation, but it does not wait for an application to become healthy.
- **`create_before_destroy` can conflict with fixed names.** Two instances cannot share a unique name at the same time.
- **`prevent_destroy` blocks legitimate cleanup.** Remove it deliberately when you actually want to destroy the resource.
- **`ignore_changes` can hide real drift.** Document why the field is ignored.
- **Ternaries get unreadable quickly.** Use locals or environment files for anything beyond one decision.
- **Changing resource addressing can destroy and recreate.** Use `moved` blocks or `terraform state mv` when renaming.
- **`dynamic` can obscure the plan.** A nested block built from a variable is harder to review than explicit blocks.
- **Meta-arguments cannot be nested arbitrarily.** `count` and `for_each` are per resource or module, not per nested block.

## Cheat sheet

| Task | Syntax |
| --- | --- |
| Create N copies | `count = N` |
| Index value | `count.index` |
| Keyed copies | `for_each = map_or_set` |
| Key/value | `each.key`, `each.value` |
| Explicit dependency | `depends_on = [resource.name]` |
| Create first | `create_before_destroy = true` |
| Protect | `prevent_destroy = true` |
| Ignore drift | `ignore_changes = [attribute]` |
| Replace on change | `replace_triggered_by = [resource.name]` |
| Environment branch | `condition ? value_a : value_b` |
| Repeat a block | `dynamic "block" { for_each = ... }` |
| Output a list | `resource.name[*].attribute` |

## Practice

1. Create two instances with `count`, then convert them to `for_each` using named keys.
2. Remove one key from the `for_each` map and confirm the plan destroys only that instance.
3. Add a ternary that changes instance type between dev and prod, then plan both values.
4. Convert the `count` to `for_each` and add `moved` blocks so the plan shows no replacements.

## Further reading

- [`count` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/count)
- [`for_each` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)
- [`depends_on`](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)
- [`lifecycle`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Conditional expressions](https://developer.hashicorp.com/terraform/language/expressions/conditionals)
- [`dynamic` blocks](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks)
