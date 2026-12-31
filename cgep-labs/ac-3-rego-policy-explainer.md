# Understanding `ac3_no_public_aws.rego`

This policy enforces **NIST 800-53 AC-3 (Access Enforcement)** for AWS S3 buckets by ensuring every `aws_s3_bucket` has a matching `aws_s3_bucket_public_access_block` with all four public-access flags set to `true`.

The key design idea is how it uses **two different halves of the Terraform plan JSON** (`terraform show -json`):

* **`configuration`** holds the **graph wiring** (which resources reference which).
* **`planned_values`** holds the **resolved resource attributes** (what the final values will be).

In Rego, you often need both because neither half alone answers the full compliance question cleanly.

---

## How the Two Halves Work in This Policy

| Plan JSON Section | What It Represents | Where This Rego Uses It | What It Tells You |
| :--- | :--- | :--- | :--- |
| **`configuration`** | The parsed HCL structure (expressions, variables, reference lists). | `bucket_addresses`, `pab_for` | *Which* `aws_s3_bucket_public_access_block` references *which* `aws_s3_bucket` via `expressions.bucket.references`. |
| **`planned_values`** | The evaluated state of resources after applying inputs/defaults. | `pab_planned_values`, `has_complete_pab` | Whether all four `block_*` / `ignore_*` / `restrict_*` flags are actually `true`. |

---

## Rule Execution Flow

Tracing `has_complete_pab(bucket)` end to end:

1. **`pab_for(bucket_addr)`** walks `input.configuration.root_module.resources` to find a public-access-block whose `expressions.bucket.references` includes either `bucket_addr` or `bucket_addr.id`.
2. It returns that block's logical address (for example, `aws_s3_bucket_public_access_block.example`).
3. **`pab_planned_values(addr)`** looks up that same address in `input.planned_values.root_module.resources` and extracts `r.values`.
4. **`has_complete_pab`** verifies that all four flags equal `true`:
   * `block_public_acls`
   * `block_public_policy`
   * `ignore_public_acls`
   * `restrict_public_buckets`
5. If no matching block is found, or if any flag is `false`, `null`, missing, or absent from `planned_values`, `deny` emits the `[AC-3]` violation message.

---

## Why This Split Matters

* **Why `planned_values` alone isn't enough:** It gives you the resulting attribute values, not the authored reference wiring that links a separate `aws_s3_bucket_public_access_block` resource back to a specific bucket.
* **Why `configuration` alone isn't enough:** Flag values may come from input variables, locals, defaults, or be omitted—so inspecting raw `expressions` is much more brittle than reading evaluated `values`.
* **What "known after apply" means here:** In Terraform plans, computed fields are unknown until apply time and are not populated as concrete values in `planned_values`. This policy assumes the four booleans are set directly and therefore known at plan time.

---

## Practical Edge Cases to Keep in Mind

* **Child modules:** Both helpers only inspect `root_module.resources`, so buckets or public access blocks defined inside `module` blocks won't be evaluated unless you recurse through `child_modules` / `module_calls`.
* **`count` and `for_each` resources:** Constructing addresses with `sprintf("aws_s3_bucket.%s", [r.name])` assumes single-instance resources without numeric indexes or map keys.
* **Diffs vs. full state:** `planned_values` represents the planned state. If you need to evaluate only changed resources or explicitly distinguish `false` from "known after apply," `resource_changes` (using `change.after` and `change.after_unknown`) is commonly used instead.