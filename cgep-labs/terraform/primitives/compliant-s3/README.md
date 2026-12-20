# This module enforces SC-28, AU-3, AU-6, CM-6, AC-3 on a single S3 bucket.

| Control | What it means in plain terms | Where it lives in your code |
|---|---|---|
| **SC-28** | Data is encrypted while it sits in storage, so a stolen disk is useless. | `aws_s3_bucket_server_side_encryption_configuration` |
| **AC-3** | Nobody on the public internet can reach the bucket. | `aws_s3_bucket_public_access_block` (four flags, all `true`) |
| **AU-3** | There's a record of who accessed the data. | `aws_s3_bucket_logging` writing to the log bucket |
| **AU-6** | Those records are kept somewhere you can actually review. | the separate log bucket |
| **CM-6** | The resource is set to an approved configuration, and that's labeled and enforced. | required tags + versioning | 
