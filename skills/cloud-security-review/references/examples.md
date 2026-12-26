# Vulnerable to secure examples

Contents: Terraform (security group, S3, RDS) | IAM policy | Kubernetes pod securityContext

## Terraform: security group, S3, RDS
Vulnerable:
```hcl
resource "aws_security_group_rule" "ssh" {
  type              = "ingress"
  from_port         = 22
  to_port           = 22
  protocol          = "tcp"
  cidr_blocks       = ["0.0.0.0/0"]
  security_group_id = aws_security_group.app.id
}
resource "aws_s3_bucket" "data" { bucket = "example-data" }
resource "aws_db_instance" "db" {
  engine              = "postgres"
  instance_class      = "db.t3.medium"
  allocated_storage   = 20
  publicly_accessible = true
  storage_encrypted   = false
}
```
Secure:
```hcl
resource "aws_security_group_rule" "ssh" {
  type              = "ingress"
  from_port         = 22
  to_port           = 22
  protocol          = "tcp"
  cidr_blocks       = ["10.0.0.0/24"] # bastion or VPN range
  security_group_id = aws_security_group.app.id
}
resource "aws_s3_bucket" "data" { bucket = "example-data" }
resource "aws_s3_bucket_public_access_block" "data" {
  bucket                  = aws_s3_bucket.data.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
resource "aws_s3_bucket_server_side_encryption_configuration" "data" {
  bucket = aws_s3_bucket.data.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.data.arn
    }
  }
}
resource "aws_db_instance" "db" {
  engine              = "postgres"
  instance_class      = "db.t3.medium"
  allocated_storage   = 20
  publicly_accessible = false
  storage_encrypted   = true
  kms_key_id          = aws_kms_key.data.arn
}
```
Verify: `terraform plan` shows only the intended changes; `checkov -d .` or `trivy config .` passes.

## IAM policy
Vulnerable:
```json
{ "Version": "2012-10-17",
  "Statement": [{ "Effect": "Allow", "Action": "s3:*", "Resource": "*" }] }
```
Secure:
```json
{ "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::example-data/app/*",
    "Condition": { "Bool": { "aws:SecureTransport": "true" } }
  }] }
```
Verify: IAM Access Analyzer policy validation, or the IAM policy simulator, before attaching.

## Kubernetes pod securityContext
Vulnerable:
```yaml
containers:
- name: app
  image: example/app:latest
  securityContext:
    privileged: true
```
Secure:
```yaml
automountServiceAccountToken: false
containers:
- name: app
  image: example/app@sha256:<digest>
  securityContext:
    runAsNonRoot: true
    allowPrivilegeEscalation: false
    readOnlyRootFilesystem: true
    capabilities:
      drop: ["ALL"]
    seccompProfile:
      type: RuntimeDefault
  resources:
    limits: { cpu: "500m", memory: "256Mi" }
```
Verify: `kubectl apply --dry-run=server -f pod.yaml` (read-only check); then apply in a non-production namespace first [STATE-CHANGING].
