# How Rego Works

Rego is a **declarative query language** built for Open Policy Agent (OPA). Instead of writing step-by-step instructions for *how* to loop through data and check conditions (like in Python or Bash), you describe *what* must be true about a piece of JSON data—and Rego figures out how to evaluate it.

Here is the core mental model for how it works:

## 1. Everything is a JSON query (`input`)

When OPA runs a policy, it loads the data we're checking (like a Terraform plan converted to JSON) into a global variable called `input`. Our Rego rules inspect paths inside `input` using dot notation—for example, `input.resource_changes`.

## 2. Rules return values when *every line* is true

Inside a rule body `{ ... }`, every statement is implicitly joined by a logical **AND**. If all lines evaluate to true (or successfully match data), the rule succeeds and produces its result. If any single line fails, that rule evaluation quietly stops and returns nothing.

```rego
deny contains msg if {
    # 1. Grab any resource in the plan
    resource := input.resource_changes[_]
    # 2. Check its type
    resource.type == "aws_s3_bucket"
    # 3. Check if encryption is missing
    not resource.change.after.server_side_encryption_configuration

    # If all 3 above are true, print this message:
    # Because in a deny rule, "true" means violation detected, not compliant
    msg := sprintf("S3 bucket '%s' is missing encryption", [resource.name])
}
```

## 3. Implicit looping with `[_]`

Notice `input.resource_changes[_]` above—that is the biggest "aha" moment in Rego. The underscore `_` acts as a wildcard that tells Rego: *"Run this rule against every item in the list, and return a match for each one that passes all the conditions."* You never write a `for` loop.

## 4. Built-in set collection (`deny contains msg`)

Instead of returning early on the first error, rules like `deny contains msg` collect *every* failing message into a set. If the set is empty after checking the whole `input` document, the plan passes. If it has one or more messages, tools like Conftest or OPA fail the check and print all violations at once.

## Key Takeaways:

- **Every line in the block is an AND.** The rule only fires when all conditions hold. If any line is false, this rule produces nothing.  
- **`input` is the Terraform plan**, parsed into JSON. `input.planned_values.root_module.resources` is the list of resources Terraform intends to create. You're querying that structure.  
- **An empty `deny` set means "compliant."** No messages, no violations. The whole game is writing rules that stay quiet on good infrastructure and speak up on bad.  

---
## Putting the Pieces Together  

**Rego is the language**, **OPA (Open Policy Agent) is the engine**, and **Conftest is a CLI wrapper** built on top of OPA for testing structured configuration files (like Terraform JSON plans, Kubernetes manifests, or Dockerfiles).  

| **Layer**	| **Role** | **Mental Model** |  
| ---- | --- | --- |  
| **Rego**	| Language	| The rules you write (deny contains msg if ...) |
| **OPA** |	Policy engine | The runtime/evaluator that loads input + Rego and computes results |
| **Conftest** | Runner / CLI wrapper | Opinionated front-end that reads config files, invokes OPA, formats failures, and sets CI exit codes |  

#### How they fit together in practice:  
- Using OPA directly (opa eval / opa test): Great for raw JSON queries, unit tests, embedding as a library, or custom API/admission-control workflows.  
- Using Conftest (conftest test): Great in GitHub Actions or local pre-commit checks when you just want to point at tfplan.json and get pass/fail output without wiring up OPA flags yourself.  
