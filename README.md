# AWS S3 Remote State Backend

Bootstrap module for Terraform remote state. Creates an S3 bucket with security hardening as a first step before any infrastructure deployment.

## Production-Ready Features

- **Encryption at Rest:** Server-side encryption by default using native `AES256`.
- **State Locking & Concurrency Control:** Uses native Terraform `use_lockfile = true` (v1.10+) — eliminates the need for a legacy DynamoDB locking table.
- **State History & Rollback:** S3 Bucket Versioning tracks every state mutation and enables recovery from corruption.
- **Access Control:** Strict public access block (`aws_s3_bucket_public_access_block`) and `BucketOwnerEnforced` ownership rules — no public visibility, no cross-account access.
- **Deletion Protection:** `prevent_destroy` lifecycle hook prevents accidental bucket deletion during infrastructure updates.

---

## 🛠️ Deployment Lifecycle & State Migration Strategy

To solve the chicken-and-egg problem of storing backend state inside
a bucket that doesn't exist yet, follow this two-stage process:

### 1. Pre-deployment (Local Bootstrap)
Before the physical S3 bucket exists in your AWS account, ensure the `backend "s3"` configuration block within the setup files is commented out:

```bash
 # backend "s3" {
  #   bucket       = "your-bucket-name"
  #   key          = "state-path"
  #   region       = "your-region"
  #   encrypt      = true
  #   use_lockfile = true
  # }
```

## 2. Local initialization

Execute commands:

```bash
terraform init
```

```bash
terraform apply
```

The command will create a bucket in AWS and a local state file on your computer.

## 3. State migration to remote S3 storage

Uncomment the backend "s3" block

```bash
  backend "s3" {
    bucket       = "your-bucket-name"
    key          = "state-path"
    region       = "your-region"
    encrypt      = true
    use_lockfile = true
  }
```

Execute the command:

```bash
terraform init -migrate-state
```

Confirm copying the state

## 4. Verification

* Run `terraform state list` to verify remote data fetching.
* Make sure the `terraform.tfstate` file is not in the local directory.

## 5. Remote state is ready to work
