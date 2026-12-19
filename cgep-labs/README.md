# CGEP-Labs

### Building Your First Compliant Resource (AWS S3)  

##### The goal: A single S3 bucket that satisfies five real NIST 800-53 controls, plus machine-readable proof that it does.  

##### The brief: Using Terraform, you’ll stand up a baseline-secured S3 bucket and a separate logging bucket to capture access activity, then save an evidence artifact confirming compliance. Unlike a screenshot, system-generated proof gives reviewers tamper-resistant assurance.  

---  
This simple lab, proves the following **NIST 800-53** controls:  

| Control | What it means in plain terms | Where it lives in your code |
|---|---|---|
| **SC-28** | Data is encrypted while it sits in storage, so a stolen disk is useless. | `aws_s3_bucket_server_side_encryption_configuration` |
| **AC-3** | Nobody on the public internet can reach the bucket. | `aws_s3_bucket_public_access_block` (four flags, all `true`) |
| **AU-3** | There's a record of who accessed the data. | `aws_s3_bucket_logging` writing to the log bucket |
| **AU-6** | Those records are kept somewhere you can actually review. | the separate log bucket |
| **CM-6** | The resource is set to an approved configuration, and that's labeled and enforced. | required tags + versioning |  

