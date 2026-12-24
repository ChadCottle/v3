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
