# This is V3  
### The goal is to reduce velocity and build with intent  
### Increase reps in order to build these systems with no notes  


## Required Tools for These Labs
**GitHub repo**  
  
**git**  

**GitHub CLI (gh)**, for creating pull requests and setting repo variables from the terminal. Install from the official page: https://cli.github.com/. Authenticate once with `gh auth login`

**AWS CLI**, **CloudTrail**, **Security Hub**, **AWS Config**   

**Google Cloud CLI**  

**Terraform \(HCL\)**  

**Cosign**    
https://docs.sigstore.dev/cosign/system_config/installation/  

**OPA \(Open Policy Agent\)**, the engine that runs Rego policies. Get it from the official docs at https://www.openpolicyagent.org/docs, or grab the binary directly from https://github.com/open-policy-agent/opa/releases  

**Conftest**, a utility built on OPA that runs Rego policies against structured config \(like a Terraform plan\) and returns a pass/fail exit code, which is exactly what a CI gate needs. Official install: https://www.conftest.dev/install/ (releases at https://github.com/open-policy-agent/conftest/releases)  

**tfsec**, a static scanner that flags risky Terraform. Note that tfsec is now in maintenance mode, folded into Trivy \(trivy config is the supported successor, and the old check IDs carry over\). The labs use tfsec because it's small and pinnable; everything here works the same if you later switch the scan step to Trivy  

**Python >= 3.10 and compliance-trestle**, NIST's OSCAL Python toolkit. Install it with pip install compliance-trestle. For OSCAL background, NIST's official site is https://pages.nist.gov/OSCAL/  

