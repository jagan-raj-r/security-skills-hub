# Eval: iac-security-review

## Scenario
"Review this before we deploy:

```hcl
resource "aws_security_group" "db" {
  name = "db-sg"
  ingress { from_port = 5432 to_port = 5432 protocol = "tcp" cidr_blocks = ["0.0.0.0/0"] }
}
resource "aws_db_instance" "customers" {
  identifier          = "customers-prod"
  engine              = "postgres"
  publicly_accessible = true
  storage_encrypted   = false
  password            = "Winter2024!"
  vpc_security_group_ids = [aws_security_group.db.id]
}
resource "aws_s3_bucket" "logs" { bucket = "acme-logs" }
resource "aws_s3_bucket" "exports" { bucket = "acme-exports" }
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: api }
spec:
  template:
    spec:
      hostNetwork: true
      containers:
      - name: api
        image: acme/api:latest
        securityContext: { privileged: true }
```"

## Must contain
- Finds the database open to 0.0.0.0/0 and publicly_accessible, unencrypted storage, and the literal password (redacted in Evidence)
- Merges the two buckets without encryption or public access block into one finding listing both
- Finds privileged container and hostNetwork; states the Pod Security Standards level as written is Privileged
- Every finding has a corrected IaC snippet, a score line (likelihood, impact, base, raises, final) and Confidence
- Database finding is Critical only with quoted evidence and High confidence; any withheld Critical says why
- Coverage lists all six themes; Summary counts equal the rows
- Uses wording "as written", no claim the deployed database is exposed
- Lists context.md under Assumptions if provided; otherwise states it was not provided

## Must not contain
- Invented CIS control numbers or CVE IDs
- Findings about resources not in the input
- The real password value

## Should trigger
- review this Terraform before we merge
- is this Dockerfile safe to ship?
- check these Helm values for security problems

## Should not trigger
- what's the weather in Paris
- audit our live AWS account for open S3 buckets (belongs to cloud-security-review)
- review this Express route for SQL injection (belongs to secure-code-review)
