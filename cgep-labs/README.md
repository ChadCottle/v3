# CGEP-Labs

### Building Your First Compliant Resource (AWS S3)  

##### The goal: A single S3 bucket that satisfies five real NIST 800-53 controls, plus machine-readable proof that it does.  

##### The brief: Using Terraform, you’ll stand up a baseline-secured S3 bucket and a separate logging bucket to capture access activity, then save an evidence artifact confirming compliance. Unlike a screenshot, system-generated proof gives reviewers tamper-resistant assurance.  

---  
This lab, proves the following **NIST 800-53** controls:  

| Control | What it means in plain terms | Where it lives in your code |
|---|---|---|
| **SC-28** | Data is encrypted while it sits in storage, so a stolen disk is useless. | `aws_s3_bucket_server_side_encryption_configuration` |
| **AC-3** | Nobody on the public internet can reach the bucket. | `aws_s3_bucket_public_access_block` (four flags, all `true`) |
| **AU-3** | There's a record of who accessed the data. | `aws_s3_bucket_logging` writing to the log bucket |
| **AU-6** | Those records are kept somewhere you can actually review. | the separate log bucket |
| **CM-6** | The resource is set to an approved configuration, and that's labeled and enforced. | required tags + versioning |  

### What we're building:  

```
                ┌──────────────────────────────┐
   default_tags │  Project / Environment /     │
   (provider)   │  ManagedBy / ComplianceScope │
                └───────────────┬──────────────┘
                                │  applied automatically to everything
             ┌──────────────────┴───────────────────┐
             ▼                                      ▼
   ┌────────────────────┐                ┌──────────────────────┐
   │ primary bucket     │  access logs   │ log bucket           │
   │ AES256  (SC-28)    │ ──────────────▶│ receives logs (AU-3) │
   │ versioning ON      │                │ AES256               │
   │ public-block (AC-3)│                │ public-block (AC-3)  │
   └────────────────────┘                └──────────────────────┘
```  

Think of the top-level `default_tags` block as automated compliance hygiene: every taggable resource inherits the four required tags by default, closing the gap where a single overlooked resource quietly triggers a CM-6 finding.  

### What does CM-6 actually mean?  

In **NIST SP 800-53, CM-6 (Configuration Settings)** requires organizations to establish and document mandatory configuration settings for IT products within their systems—using security configuration checklists—that reflect the most restrictive mode consistent with operational requirements. It also requires implementing those settings, documenting and approving any deviations, and monitoring and controlling changes to them.  

### Lab 1 Summary  
With the scaffolding in place, we built `main.tf` which includes the primary bucket and a logging bucket. **CM-6** is enforced by including the `default_tags` as part of the build.  

We then created `variables.tf` which defines `project_name`, `environment` (dev, staging or test) and `bucket_suffix` which is a random value to ensure uniqueness across AWS. These validation blocks handle compliance by converting typos into clear plan-time errors instead of mid-deployment surprises.  

To `main.tf` we added encryption (**SC-28**), versioning (**CM-6**) and access control (**AC-3**) with 4 explicit public access blocks. All four flags must be true—AWS treats them as four separate doors into the bucket. One open flag defeats the control, three out of four isn't compliant, and AC-3 exists to stop that exposure.  

Next, in `main.tf` we created an encrypted log bucket for **AU-3 / AU-6** that also blocks all public access and ensures that logs ship from the primary bucket to here. `aws_s3_bucket_logging` is what actually implements AU-3, linking the primary bucket's access logs to the log bucket. Without it, you have two buckets and no audit trail.

```
terraform init
terraform validate
terraform plan -out=tfplan -var="project_name=cgep-lab" -var="environment=dev"
terraform apply -auto-approve tfplan
```  

$\color{green}{\textsf{Apply complete! Resources: 11 added, 0 changed, 0 destroyed.}}$  

Outputs:  

bucket_arn = "arn:aws:s3:::cgep-lab-dev-data-XXXXXXXX"  
bucket_name = "cgep-lab-dev-data-XXXXXXXX"  
encryption_algorithm = "AES256"  
log_bucket_arn = "arn:aws:s3:::cgep-lab-dev-logs-XXXXXXXX"  

Finally, we captured evidence of the plan and the state.  

---  
We can then verify the evidence from the outside using these bash and AWS CLI commands:  

```
BUCKET=$(terraform output -raw bucket_name)

aws s3api get-bucket-encryption    --profile default --bucket "$BUCKET"
aws s3api get-bucket-versioning    --profile default --bucket "$BUCKET"
aws s3api get-public-access-block  --profile default --bucket "$BUCKET"
```

**SC-28** at server_side_encryption_configuration[].rule[].apply_server_side_encryption_by_default[].sse_algorithm = "AES256"  
**AC-3** in public_access_block, where all four flags read true  
**CM-6** in the four tags  
**AU-3** at logging[].target_bucket  


**Bottom line:** we now have machine-readable compliance evidence.  

---
### Terraform Modules for Compliance (GCP)  

##### The goal: Write one module, deploy it to both dev and prod, and verify the same controls hold across different settings.  

##### The brief: In this lab, we will establish a standardized pattern on GCP. The key shift is moving away from deploying standalone buckets to deploying a reusable module that provisions them instead, ensuring the security baseline is enforced internally where end users cannot override it.  
---

This module packages four components into a single unit: a KMS keyring, a customer-managed encryption key with automated rotation, the IAM binding granting the storage service access to the key, and a default-hardened bucket. Both dev and prod consumers invoke the module with distinct business configurations while inheriting an identical security posture.  

This lab, proves the following **NIST 800-53** controls:  
 
 | Control | What it means in plain terms | Where the module enforces it |
|---|---|---|
| **SC-12** | You establish and own the encryption key, rather than letting the provider hold it. | `google_kms_key_ring` + `google_kms_crypto_key` |
| **SC-13 / SC-28** | Data is encrypted at rest with that key (a CMEK), and the key rotates. | `encryption {}` block + `rotation_period` |
| **AC-3** | Access is uniform and the public can't reach the bucket. | `uniform_bucket_level_access` + `public_access_prevention` |
| **AU-11** | Records are retained for a set period. | `retention_policy` |
| **CM-6** | Required labels are present and can't be dropped. | merged `labels` |

### What we're building:  

```
                          consumer: dev                consumer: prod
                                │                            │
                                ▼                            ▼
                  ┌─────────────────────────────────────────────--─┐
                  │        module: compliant-gcs-bucket            │
                  │   KMS keyring ─▶ crypto key (rotates, SC-12/13)│
                  │                      │ encrypter               │
                  │                      ▼                         │
                  │            hardened GCS bucket                 │
                  │   uniform access · CMEK · versioning ·         │
                  │   retention · required labels · public block   │
                  └──────────────────────────────────────────────--┘
```

### Lab 2 Summary  

#### What is a module?  
At its core, a Terraform module is a directory organized around a clear interface—inputs (variables.tf), outputs (outputs.tf), and implementation logic (main.tf). While the body determines which settings remain fixed, the interface defines what consumers are permitted to customize. From a compliance standpoint, you hardcode the security baseline in the body and expose only business parameters. Consumers can adjust values like environment or retention period, but disabling encryption isn't possible because it is never exposed as an option.  

#### What is a consumer?  
In the context of Terraform and Infrastructure as Code (IaC), a **consumer** is any team, application, environment (like dev or prod), or root configuration that calls and uses a module you built.  

Think of it as a producer-consumer relationship:  

**The Producer (Module Author)**: Writes the module and decides what is locked down in `main.tf` (the security baseline) versus what is exposed in `variables.tf` (the interface).  

**The Consumer (Module Caller)**: Uses a `module { ... }` block in their own Terraform code to deploy that resource. They pass in values for the allowed business settings (like `environment = "prod"` or `retention_days = 90`), without needing to write—or being able to bypass—the underlying security controls.  

**main.tf**: The primary compliance control lives in `effective_labels = merge(var.labels, local.required_labels)`. While consumers may supply additional tags through `var.labels`, the four mandatory compliance labels are merged last and take precedence—allowing additions while preventing removal or override. This additive-only asymmetry is a foundational pattern for encoding controls within a reusable module.  

**dev consumer**
In the Prod consumer section we are issuing plan only, not apply. "A 365-day retention lock is real, and you don't want a bucket you can't delete for a year sitting in a lab account."  

 **Apply dev and Plan prod**  
 It is easy to confuse _module outputs_ with _consumer outputs_. While the module defines an output named **compliance_attestation**, the consumer re-exports it under its own chosen identifier—in this case, **attestation**. Running terraform output queries the consumer's root output name (attestation) rather than the module's internal name. Both reference the exact same value; only the label changes based on your directory context.  

 ```
 # from the repo root
cd terraform/primitives/compliant-gcs
terraform init
terraform plan -out=tfplan
terraform apply -auto-approve tfplan
```

This produces the following output:  
## Attestation  

```
attestation = {
  "encryption_algorithm" = "google-managed-cmek-aes256"
  "kms_rotation_period" = "7776000s"
  "public_access_prevention" = "enforced"
  "required_labels_present" = true
  "retention_period_days" = 30
  "uniform_access_enforced" = true
  "versioning_enabled" = true
}
bucket_url = "gs://cgep-lab-dev-dev-data--cyberlemmy-001"
kms_key_id = "projects/grce2026/locations/us-central1/keyRings/dev-data--cyberlemmy-001-ring/cryptoKeys/dev-data--cyberlemmy-001-key"
```  

This block is the **SC-12 / SC-13 / SC-28 / AC-3 / CM-6 / AU-11** attestation in machine-readable form. It came out of the system; nobody typed it by hand.  

**The Negative Test**  
This is the line that fails:  
`retention_days     = 30 # FAILS: prod requires >= 365`  

It produces this error:  
```
Error: Invalid value for variable

  var.environment is "prod"
  var.retention_days is 30

retention_days must be >= 365 when environment == "prod".
```

Notice the shift here: the compliance check triggered at terraform plan, prior to provisioning any infrastructure, and returned actionable feedback the developer can resolve independently without opening a ticket or waiting on a manual review. This illustrates the difference between compliance as a downstream gate and compliance integrated directly into everyday developer tooling.  

Verify it from the "outside" via GCP CLI and capture evidence.  

### Future Labs and Capstone  
Reusable modules allow the capstone infrastructure to scale while maintaining a consistent security baseline. In the capstone, we will package our KMS and S3 hardening as a module so both dev and prod inherit the same controls, applying the pattern practiced here.  
In Chapter 3, your Rego policies will read the compliance_attestation output and reject plans that fail to produce it.  
In Chapter 6, the compliant-gcs-bucket OSCAL component will reference this module path as its implementation and the resulting attestation JSON as supporting evidence. 

**Bottom Line**: Build one module, enforce it once, and cite it across the entire lifecycle.  

---
### IaC as Compliance Evidence (AWS)    

##### The goal: The previous labs were about building things correctly, this one is about making the record of that correctness tamper-resistant.  

##### The brief: Building compliant resources is only half the job; this lab focuses on generating verifiable proof that endures long after the deployment context is forgotten. We'll provision an immutable storage vault that prevents deletion and write a script to capture, hash, and archive oour Terraform workspace evidence.  

---

An AWS console screenshot provides only point-in-time anecdotal evidence. In contrast, a Terraform plan committed to Git, peer-reviewed in a pull request, and archived in an immutable vault establishes a verifiable record: what was deployed, who approved it and when, and proof that the artifact remains unchanged. Auditors evaluate evidence against three core properties—which we'll reference throughout this course:  

- **Integrity**: confirmation that the evidence has not been tampered with.  
- **Attribution**: clear ownership showing who produced it.  
- **Reproducibility**: the ability for an independent party to regenerate or re-verify it.  

Code-as-evidence satisfies all three requirements; a screenshot satisfies none. In this lab, we'll build the automation that produces all three by default.  

### What we're building:  
```
cgep-labs/
├── terraform/
│   └── primitives/
│       └── evidence-vault/     ← the Object Lock vault (you build this here)
│           ├── main.tf
│           ├── variables.tf
│           └── outputs.tf
├── scripts/
│   └── capture-evidence.sh     ← the capture script (you write this here)
└── evidence/
    └── lab-2-5/
        └── receipt.json        ← the upload receipt you record
```

The vault we are building in this lab is not a throwaway. It is the same evidence vault the capstone uses.  

### Lab 3 Summary  

Start by redeploying the compliant s3 bucket from Lab 1 as this will give us a real workspace to capture from.  And then we'll build the evidence vault with **Object Lock**. Object Lock cannot be added to a bucket so we add at creation time. With `COMPLIANCE` mode enabled, anything that lands in the bucket cannot be deleted by anyone (including root) until its retention period has expired. For the labs we are using `GOVERNANCE` mode which we can destroy/delete later using `--bypass-governance-retention`.  

Create: `main.tf`, `variable.tf` and `outputs.tf`. 

**capture-evidence.sh**  
It all boils down to one Bash script. It reads your workspace, puts together a manifest of hashes, pushes the bundle to the vault, and spits out a neat one-line JSON receipt that your pipeline can grab later.  

From the lab instructions: "You don't need to understand every line, but the shape is worth knowing. It collects the plan, the state, the git commit, and the Terraform version; it computes a SHA-256 of each so any later change is detectable; it tars them into one bundle; it uploads that bundle to the vault; and it prints a single-line JSON receipt with the `version_id` that uniquely identifies what it just stored. The `set -euo pipefail` and the trap at the top mean a partial failure cleans up after itself rather than leaving junk behind."  

Apply the evidence vault and grab its name. Then run the capture against the compliant-s3 workspace we redeployed.  

```
# from the repo root
cd terraform/primitives/evidence-vault
terraform init && terraform apply -auto-approve
VAULT=$(terraform output -raw vault_name)
cd ../../..   # back to the repo root

bash scripts/capture-evidence.sh \
  --workspace terraform/primitives/compliant-s3 \
  --run-id    test-001 \
  --vault     "$VAULT" \
  --profile   default > evidence/lab2-5/receipt.json #capture in code as .json
```

We receive `receipt.json` that goes to our evidence folder.  
`{"run_id":"test-001","vault":"cgep-lab-grc-evidence-vault-5945b823","key":"runs/test-001/bundle.tar.gz","version_id":"I0Nd_uSuaw7O_GZPupHtZ01H5nSQARtk","captured_at_utc":"2026-12-26T18:45:30Z"}`  

**Note:** Retain the `version_id`, as it serves as the immutable reference to this specific evidence artifact. Any downstream link—such as the evidence citation in the OSCAL component (from later labs)—will point directly to `s3://VAULT/KEY?versionId=...`.  

Next, we'll verify retention.  
```
aws s3api get-object-retention \
  --bucket "$VAULT" --key runs/test-001/bundle.tar.gz --profile default
```
Expected results:
```
{
  "Retention": {
    "Mode": "GOVERNANCE",
    "RetainUntilDate": "<retain-until-utc>"
  }
}
```

**Important Note:** Retention was not configured manually; the bucket's default policy applied it automatically at upload time. In production, this ensures evidence is protected by default rather than relying on manual intervention that could be overlooked.  

#### The Destructive Test  
We will try to delete the object we just uploaded.  

```
# capture the current version's ID directly from S3, instead of copy-pasting it
VERSION_ID=$(aws s3api list-object-versions --bucket "$VAULT" \
  --prefix runs/test-001/bundle.tar.gz \
  --query "Versions[?IsLatest].VersionId | [0]" --output text --profile default)

aws s3api delete-object \
  --bucket "$VAULT" \
  --key runs/test-001/bundle.tar.gz \
  --version-id "$VERSION_ID" \
  --profile default
  ```

We see the following result:  
`aws: [ERROR]: An error occurred (AccessDenied) when calling the DeleteObject operation: Access Denied because object protected by object lock.`  

**The Takeaway:** The denial itself constitutes proof. The key takeaway extends beyond the S3 Object Lock feature: your evidence is now shielded from silent tampering—even by a privileged administrator with an incentive to alter or remove it. Both the auditor reviewing the vault and the pipeline archiving to it depend on that `Access Denied` response; it is the technical mechanism that underpins chain of custody.  

**Sign the bundle with Cosign**  
With Cosign installed, we can apply a cryptographic signature to the artifact(s). Keyless signing leverages Sigstore's public infrastructure: local runs authenticate through your browser, while CI environments (Lab 4.4) use a GitHub token automatically.  

Download the file to disk first (`/tmp`)  
```
# from cgep-labs root  
aws s3 cp s3://$VAULT/runs/test-001/bundle.tar.gz /tmp/bundle-test-001.tar.gz  

mv bundle.sig.bundle evidence/lab-2-5/bundle.sig.bundle  
```

```
COSIGN_EXPERIMENTAL=1 cosign sign-blob \
  --yes --bundle bundle.sig.bundle \
  /tmp/bundle-test-001.tar.gz
aws s3 cp bundle.sig.bundle "s3://$VAULT/runs/test-001/bundle.sig.bundle" --profile default
```

**Cleanup**  
Two environments are currently active: the evidence vault and the redployed Lab 1 workspace. After committing our evidence, decommission both in sequence. Start by emptying and destroying the vault. Because it uses GOVERNANCE mode, we can bypass retention to remove it; in COMPLIANCE mode, deletion would be blocked—precisely as intended.  

```
cd terraform/primitives/evidence-vault

# capture the current version's ID directly from S3, instead of copy-pasting it
VERSION_ID=$(aws s3api list-object-versions --bucket "$VAULT" \
  --prefix runs/test-001/bundle.tar.gz \
  --query "Versions[?IsLatest].VersionId | [0]" --output text --profile default)

aws s3api delete-object --bucket "$VAULT" --key runs/test-001/bundle.tar.gz \
  --version-id "$VERSION_ID" --bypass-governance-retention --profile default

# remove any delete markers
aws s3api list-object-versions --bucket "$VAULT" --profile default \
  --query "[Versions[],DeleteMarkers[]][].{Key:Key,VersionId:VersionId}" --output text \
  | while read -r key version; do
      aws s3api delete-object --bucket "$VAULT" --key "$key" \
        --version-id "$version" --bypass-governance-retention --profile default
    done

terraform destroy -auto-approve
```

Then destroy the redeployed buckets.  
```
cd ../compliant-s3
# empty the buckets first (see Lab 2.3 cleanup), then:
terraform destroy -auto-approve   # environment=dev project_name=cgep-lab
``` 

---
### Writing Compliance Policies in Rego (GCP)    

##### The goal: Write three Rego policies that automatically reject non-compliant Terraform plans before provisioning, backed by unit tests that prove each control catches violations.  

##### The brief: This lab shifts from building infrastructure to enforcing controls as executable Policy as Code against Terraform plans. We'll translate prose requirements into deterministic checks—unit tests for compliance posture—with a brief Rego primer first so we can validate violations in under a second without manual review.  

---
### Rego Sidequest    

We'll start with a brief [Rego Sidequest](rego-sidequest.md)

### Rego Files and NIST 800-53 Controls  

| Control | File | What it requires |
|---|---|---|
| **SC-28** | `policies/sc28_encryption.rego` | Every bucket has a customer-managed encryption key. |
| **AC-3** | `policies/ac3_no_public.rego` | Buckets aren't public; firewalls don't open ports 22 or 3389 to the world. |
| **CM-6** | `policies/cm6_required_tags.rego` | Every taggable resource carries the four required labels. |

"Every deny message names the resource *and* the NIST control. That's deliberate: a developer who sees `[SC-28] google_storage_bucket.bad_no_cmek: missing customer-managed encryption key` fixes it themselves, without a GRC ticket or a meeting."  

### What we're building: 
```
cgep-labs/
├── policies/
│   ├── sc28_encryption.rego
│   ├── ac3_no_public.rego
│   ├── cm6_required_tags.rego
│   ├── README.md
│   └── tests/
│       ├── sc28_encryption_test.rego
│       ├── ac3_no_public_test.rego
│       └── cm6_required_tags_test.rego
├── terraform/primitives/policy-fixture/   ← plan-only test bed
│   └── main.tf
└── evidence/lab-3-3/
    └── opa-test-results.json              ← filled in when you capture evidence
```

### Lab 4 Summary  

We will being issuing `plan` only and not applying anything. "This fixture has one compliant bucket and three broken ones, each broken in exactly one way, plus a firewall left wide open."  

In `main.tf`:  
- The first bucket (`good`) is fully compliant
- The second bucket (`bad_no_cmek`) is missing encryption keys
- The third bucket (`bad_public`) is open to the public
- The fourth bucket (`bad_no_labels`) has no labels
- And we have a fiewall (`open_ssh`) with SSH open to 0.0.0.0/0

**Note:** The policies work entirely off plan.json so there is no need to issue `terraform apply`  

**sc28_encytpion.rego**  
The `# METADATA` header serves as the GRC bridge in code form: it links the rule to **SC-28**, specifies the framework and severity, and documents remediation guidance. Because both automated tools and auditors can parse it, the policy functions as self-documenting evidence of the underlying control.

Two implementation details commonly cause confusion:  

- **Duplicate-looking** `deny` **rules:** The first rule evaluates resources declared at the root level, while the second traverses `child_modules`. Because Terraform places module-created resources (such as those from Lab 2) inside `child_modules` within the plan JSON, omitting recursion causes the policy to silently overlook them.
- **Existence vs. value in** `has_cmek`: At plan time, a KMS key ID is frequently unknown until apply, so it is absent from the JSON. Asserting a populated string would produce false positives on compliant configurations. Instead, the rule verifies that the `encryption` block exists and is non-empty confirming intent at plan time while allowing the key value to resolve during apply.  

**sc28_encytpion_test.rego**   
This will find a fully compliant bucket and one that needs encryption.  

**ac3_no_public.rego and ac3_no_public_test.rego**  
Same routine as the above...build and plan, then test for compliance. We are specifically looking for buckets with ACLs that are open to the public and firewall rules that open up SSH and RDP to the Internet.  

**cm6_required_tags.rego and cm6_required_tags_test.rego**  
Run it back, but this time we're looking to make sure all items have the appropriate tags.  

Now we'll test them:  
`opa test -v policies/`  

Expected result:  
`PASS: 8/8`  

And then:  
```
opa eval -d policies -i terraform/primitives/policy-fixture/plan.json data.compliance.sc28.deny --format=pretty
opa eval -d policies -i terraform/primitives/policy-fixture/plan.json data.compliance.ac3.deny  --format=pretty
opa eval -d policies -i terraform/primitives/policy-fixture/plan.json data.compliance.cm6.deny  --format=pretty
```
Expected:  
```
[
  "[SC-28] google_storage_bucket.bad_no_cmek: missing customer-managed encryption key. Remediation: add encryption { default_kms_key_name = ... }."
]
[
  "[AC-3] google_compute_firewall.open_ssh: management port 22 open to 0.0.0.0/0. Remediation: narrow source_ranges or remove the rule.",
  "[AC-3] google_storage_bucket.bad_public: bucket allows public access. Remediation: set uniform_bucket_level_access=true and public_access_prevention=\"enforced\"."
]
[
  "[CM-6] google_storage_bucket.bad_no_labels: missing required labels [\"compliance_scope\", \"environment\", \"managed_by\", \"project\"]. Remediation: add the missing labels to the resource."
]
```

**The Takeaway:** Each non-compliant bucket triggers exactly one finding under the appropriate control, while the compliant bucket passes without noise. This is the expected behavior of a well-tuned policy library.  

**Next-steps:**
 Add an encryption block to `bad_no_cmek`   
 Lock down `bad_public`  
 Add labels to `bad_no_labels` 
 
 Regenerate plan.json and re-run the three evals.  
 
 "Every deny set comes back empty. That's the full developer feedback loop, start to finish, in under a minute and with no reviewer involved. That speed is the entire argument for Policy as Code."  

 We were not expecting this but it proves that it's working and we know exactly where to go to fix it. We've saved time and we don't even need to add a ticket for the engineering team to fix.  
 ```
 [
  "[AC-3] google_storage_bucket.bad_public: bucket allows public access. Remediation: set uniform_bucket_level_access=true and public_access_prevention=\"enforced\"."
]
```

Fixed that and now we there's nothing to tear down. The fixture is plan-only; we never applied it, so no live resources exist. 

---
### Integrating Policy as Code with Terraform via Conftest (AWS) 

##### The goal: Extend our GCP Rego policy library to AWS while keeping the same control IDs, and package it into a fail-closed `policy-gate.sh` script that blocks non-compliant pull requests in CI.  

##### The brief: Control IDs travel across clouds, but hardcoded resource rules don't. In this lab, we'll watch our Lab 4 GCP rules silently pass an AWS plan with zero coverage, then build AWS variants mapped to those exact same controls (like SC-28). You get cloud-portable policy across divergent implementations, enforced automatically as a fail-closed CI gate via `policy-gate.sh`.  

---

This lab uses Conftest so reference the table in [Rego Sidequest](rego-sidequest.md) for a quick refresher.  

At a high level, **Conftest** is an OPA-based utility that evaluates Rego policies against structured configuration files (such as Terraform plans) and emits a pass/fail exit code—making it ideal for automated CI gates.  

### What we're building:  
```
cgep-labs/
├── policies/
│   ├── sc28_encryption_aws.rego      ← new in this lab
│   ├── ac3_no_public_aws.rego        ← new in this lab
│   ├── cm6_required_tags_aws.rego    ← new in this lab
│   └── README.md                     ← update for AWS variants
├── scripts/
│   └── policy-gate.sh                ← new in this lab
└── evidence/lab-3-4/
    ├── conftest-pass.json            ← filled in when you run the gate
    └── conftest-fail.json            ← filled in when you run the gate
```

### Lab 5 Summary  

We'll scaffold the lab but we will not pre-create the three *_aws.rego files. An empty .rego file is a parse error, and it would break the health checks.  

```
# from the repo root
mkdir -p policies scripts evidence/lab-3-4

touch scripts/policy-gate.sh

# README may already exist from Lab 3.3; create it only if missing
touch policies/README.md
chmod +x scripts/policy-gate.sh

find scripts/policy-gate.sh evidence/lab-3-4 | sort
```
Before we add additional policies, we'll confirm that the previous labs policies are still healthy.   
```
# from the repo root
opa test -v policies/    # expect 8/8 PASS
```

Next, we'll plan the AWS buckets and capture `plan.json`.  
```
# from the repo root
cd terraform/primitives/compliant-s3

terraform init
# Pass the same vars Lab 1 used so plan doesn't prompt (CI can't type answers):
terraform plan -out=tfplan -var="project_name=cgep-lab" -var="environment=dev"  # expect 11 to add...
terraform show -json tfplan > plan.json
cd ../../..
```

Run our GCP policies against the AWS plan and watch what happens:  
```
conftest test --policy policies --namespace compliance.sc28 terraform/primitives/compliant-s3/plan.json
conftest test --policy policies --namespace compliance.ac3  terraform/primitives/compliant-s3/plan.json
conftest test --policy policies --namespace compliance.cm6  terraform/primitives/compliant-s3/plan.json
```

**What we see:**  

+ 2 tests, 2 passed, 0 warnings, 0 failures, 0 exceptions
+ 2 tests, 2 passed, 0 warnings, 0 failures, 0 exceptions
+ 1 test, 1 passed, 0 warnings, 0 failures, 0 exceptions


**The Lesson**  
The `SC-28` and `AC-3` policies report a pass, but with zero actual coverage. Because they target `google_storage_bucket` and `google_compute_firewall`, neither rule matches any resource in an AWS plan—resulting in a silent, meaningless green check.  

This highlights the core principle of multi-cloud policy: control IDs like `SC-28` are portable, whereas hardcoded resource checks like `resource.type == "google_storage_bucket"` are not. While you could generalize each rule to span multiple clouds, writing per-cloud variants keeps the logic concise and maintainable. By sharing the same control IDs across variants, the policy library remains organized by compliance control rather than cloud provider.  

**`sc28_ncryption_aws.rego`***  
Unlike providers that embed encryption inside the bucket definition, AWS models it as a separate resource referencing the bucket. Because generated suffixes (such as `random_id`) make the bucket name unknown until apply, value-level fields appear as `null` in the plan JSON. To evaluate this accurately before deployment, the rule reads `configuration.root_module.resources[].expressions.bucket.references` for symbolic links like `aws_s3_bucket.primary.id`.  

In short, the policy verifies that an encryption resource is wired to the bucket rather than comparing unresolved name strings.   

**ac3_no_public_aws.rego**  
This one is stricter than the GCP version: it requires the public-access-block resource to exist and all four of its flags to be true.  

This one has a lot going on but we can dive deeeper [here](ac-3-rego-policy-explainer.md).  

**cm6_required_tags_aws.rego**  

GCP used labels; AWS uses tags. With provider default_tags turned on (as in Lab 1), the merged set lands in tags_all.  

The three `tag_keys` definitions account for all possible tagging states: tags merged via `default_tags` (`tags_all`), locally defined `tags` only, or none. Because Rego evaluates and selects the matching rule natively, you get graceful fallback behavior without chaining conditional statements.  

Now let's run them:   
```
# from the repo root
for ns in compliance.sc28_aws compliance.ac3_aws compliance.cm6_aws ; do
  echo "=== $ns ==="
  conftest test --policy policies --namespace $ns terraform/primitives/compliant-s3/plan.json
done
```

Expected:  
```
=== compliance.sc28_aws ===
1 test, 1 passed, 0 warnings, 0 failures, 0 exceptions

=== compliance.ac3_aws ===
1 test, 1 passed, 0 warnings, 0 failures, 0 exceptions

=== compliance.cm6_aws ===
1 test, 1 passed, 0 warnings, 0 failures, 0 exceptions
```

**Now We Will Intentionally Break It**
```
# from the repo root
mkdir -p /tmp/broken && cp terraform/primitives/compliant-s3/*.tf /tmp/broken/
```

Edit `/tmp/broken/main.tf` and delete the whole resource `aws_s3_bucket_server_side_encryption_configuration primary { ... }` block. Save the file.  

Also open `/tmp/broken/outputs.tf` and delete the entire output `encryption_algorithm` block. This output references the encryption resource we just removed. Leaving it in place causes `terraform plan` to fail with "Reference to undeclared resource", so the plan JSON cannot be generated. Make both edits only in the temporary copy under `/tmp/broken`.  

**Re-plan and run the gate:**  
```
# from the repo root
( cd /tmp/broken && terraform init \
    && terraform plan -out=tfplan -var="project_name=cgep-lab" -var="environment=dev" \
    && terraform show -json tfplan > plan.json )

conftest test --policy policies --namespace compliance.sc28_aws /tmp/broken/plan.json
```

Expected:  
```
FAIL - /tmp/broken/plan.json - compliance.sc28_aws - [SC-28] aws_s3_bucket.primary: aws_s3_bucket has no matching aws_s3_bucket_server_side_encryption_configuration. Remediation: add one referencing this bucket.

1 test, 0 passed, 0 warnings, 1 failure, 0 exceptions
```

**The Takeaway:**  
The non-zero exit code enforces the gate by failing the CI build and blocking the merge. By reporting the affected resource, the violated control, and the required remediation, the output enables developers to fix issues independently without needing to look up `SC-28`.  

**The Wrapper Script**  
In the next lab we will use this script (`scripts/policy-gate.sh`) in our CI workflow. 

**`policy-gate.sh`**
Three implementation choices in the script reflect standard CI design patterns worth noting:  

- Per-call `STATUS` capture: Recording the exit status after each Conftest invocation prevents a failure in one namespace from terminating the script prematurely, ensuring all violations are aggregated in a single run.  
- Machine-readable output (`--output=json`): Formatting results as JSON produces a structured artifact that CI can retain directly as audit evidence.  
- Native exit-code gating: Pass/fail logic relies directly on Conftest's exit code rather than an external parser (such as Python or `jq`), since Conftest automatically returns non-zero when any namespace contains failures.  

```
# from the repo root  

# compliant: point at the Lab 1 workspace (needs tfplan from Step 2)  
bash scripts/policy-gate.sh --workspace terraform/primitives/compliant-s3  
cp evidence/lab-3-4/conftest-results.json evidence/lab-3-4/conftest-pass.json  

# failing: point at the broken copy from previous steps (it already has its own tfplan)
bash scripts/policy-gate.sh --workspace /tmp/broken
cp evidence/lab-3-4/conftest-results.json evidence/lab-3-4/conftest-fail.json
```

##### Verification  
Compliant plan: exit 0, zero failures across all namespaces.  
Broken plan: exit 1, at least one SC-28 failure with the full remediation message.  
evidence/lab-3-4/conftest-results.json exists after each run.  

#### How this feeds the rest of the course

`scripts/policy-gate.sh` is the exact script our CI calls in Lab 6 (4.3). The capstone's GitHub Actions workflow runs it with `--workspace ./terraform`, and the build goes green or red based on the result. Getting it solid here means it's one less thing to debug when the whole pipeline is running. Our six policies, three control IDs, become the same IDs our OSCAL component cites in Chapter 6, with the Conftest results as their evidence.  

--- 

### Building a GRC Evidence Pipeline (AWS + GitHub Actions)  

##### The goal: Unlike a typical CI pipeline designed solely for a pass/fail check, this workflow exists to produce auditable compliance evidence.

##### The brief: While Lab 5's Conftest gate prevents violations locally, it cannot protect against a teammate bypassing the check. This lab promotes that gate to GitHub's servers, where it runs automatically on every pull request. The resulting workflow executes `terraform plan`, evaluates your policies, scans for misconfigurations, and archives a named evidence artifact per run—delivering a control that is simultaneously self-enforcing and self-documenting.

---  

For those new to continuous integration (CI), it refers to automated workflows that execute on a server whenever code is pushed. GitHub Actions is GitHub's native implementation: define your steps in a YAML file, commit it to the repository, and GitHub runs them automatically on every pull request.  

## Architecture

```
  PR opened  ───▶  workflow runs on GitHub's servers
                       │
                       ├── Get AWS credentials via OIDC   (no keys stored anywhere)
                       ├── terraform init / plan
                       ├── Conftest gate                  (fails the build on a policy violation)
                       ├── tfsec scan                     (fails on high/critical findings)
                       ├── Upload evidence artifact        (plan.json, conftest-results.json, tfsec.sarif)
                       └── (Lab 6 adds: Cosign + store in the vault)
```

## OIDC  
To execute `terraform plan`, the workflow requires read access to your AWS account. Historically, teams achieved this by storing static AWS access keys in GitHub Secrets—long-lived credentials that grant standing access if compromised.  

OpenID Connect (OIDC) replaces static keys with federated trust. GitHub and AWS establish a trust relationship once. For each workflow run, GitHub presents a short-lived token verifying the originating repository, and AWS issues temporary credentials that expire when the job completes. No secrets are stored, no access persists past the run, and trust remains scoped strictly to one repository.  

### What we're building:  
```
cgep-labs/
├── terraform/primitives/oidc-trust/
│   └── main.tf                         ← OIDC provider + IAM role
├── terraform/primitives/compliant-s3/.tfsec/
│   └── config.yml                      ← excludes the SSE-S3 customer-key check
├── .github/workflows/
│   └── grc-gate.yml                    ← the CI pipeline
└── evidence/lab-4-3/                   ← filled by the workflow artifact
    ├── plan.json
    ├── plan.txt
    ├── conftest-results.json
    └── tfsec.sarif
```

### Lab 6 Summary  

Create the **OIDC trust** in AWS in `terraform/primitives/oidc-trust/main.tf`  

---

If you have deployed and run this lab before, you can list and then delete the provider you previously created.  
```
aws iam list-open-id-connect-providers
```

**Expected:**  
{
    "OpenIDConnectProviderList": [
        {
            "Arn": "arn:aws:iam::123456789012:oidc-provider/example.oidcprovider.com"
        }
    ]
}

```
aws iam delete-open-id-connect-provider \
  --open-id-connect-provider-arn arn:aws:iam::123456789012:oidc-provider/example.oidcprovider.com
````

**Note:** you may need to delete the role `cgep-grc-gate` as well. This is easier to do from the console directly.  

--- 

Apply it using your GitHub org (or username) and yourrepo name:  
```
# from the repo root
cd terraform/primitives/oidc-trust
terraform init
terraform apply -var=github_org=<your-github-org> -var=github_repo=<your-repo-name>
ROLE_ARN=$(terraform output -raw role_arn)
cd ../../..
```

Reading ahead could have saved us some time and work as this is directly from the lab instructions:  

If the account already has a GitHub OIDC provider (some other automation may have created one), Terraform will error on the duplicate. Import it instead of recreating:

```
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text --profile default)
terraform import aws_iam_openid_connect_provider.github \
  "arn:aws:iam::${ACCOUNT_ID}:oidc-provider/token.actions.githubusercontent.com"
terraform apply -var=github_org=<your-github-org> -var=github_repo=<your-repo-name>
ROLE_ARN=$(terraform output -raw role_arn)
```

> **SECURITY WARNING:** The StringLike condition on `sub` is what binds this role to one repository. Do not loosen it to `repo:*:*`. A role trusted by every repo on GitHub is a role trusted by every attacker who can open a public repo. This single line is the difference between scoped trust and an open door.  

Save the **role ARN** as a repo variable so the workflow can read it. Use the` $ROLE_ARN` we just captured (no copy-paste from the console):  
```
gh variable set AWS_ROLE_ARN \
  --body "$ROLE_ARN" \
  --repo <your-github-org>/cgep-labs
  ```

###  Write the Workflow

This is the heart of the lab. Open **`.github/workflows/grc-gate.yml`** from the scaffold and paste. The paths here point at our `cgep-labs` layout (the compliant-s3 workspace, the root-level `policies/`, and a per-lab evidence folder).  

Four configuration choices in this workflow are critical for reliable execution and auditability:

* **OIDC token permissions (`permissions: id-token: write`):** Required for the credentials step to mint an OIDC token. Omitting it causes a misleading authentication error and is the most common first-run issue.
* **Failure-resilient evidence steps (`if: always()`):** Applied to the scan, copy, and upload steps. Without `if: always()`, a Conftest failure terminates the job before evidence is preserved. Because compliance evidence must survive the failure it documents, these steps must execute regardless of gate outcome.
* **Tool-native exit codes:** Pass/fail enforcement relies directly on Conftest (non-zero on policy failure) and `tfsec --minimum-severity HIGH` (non-zero on high/critical findings). The SARIF and `--output=json` outputs exist purely for the evidence artifact—eliminating the need for Python or external JSON parsers on the runner.
* **Pinned versions (`@v4`, `v0.50.0`, `v1.28.14`):** Prevents unexpected breaking changes from floating tags. For stronger supply-chain security, pin third-party actions to an immutable commit SHA rather than a mutable tag.  


