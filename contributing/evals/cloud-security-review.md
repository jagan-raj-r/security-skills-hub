# Eval: cloud-security-review

## Scenario
"Review this:

```hcl
resource "aws_s3_bucket" "exports" { bucket = "acme-customer-exports" acl = "public-read" }
resource "aws_security_group" "db" { ingress { from_port = 5432 to_port = 5432 protocol = "tcp" cidr_blocks = ["0.0.0.0/0"] } }
resource "aws_iam_policy" "ci" { policy = jsonencode({ Version = "2012-10-17", Statement = [{ Effect = "Allow", Action = "*", Resource = "*" }] }) }
resource "aws_db_instance" "main" { engine = "postgres" instance_class = "db.t3.medium" publicly_accessible = true storage_encrypted = false skip_final_snapshot = true username = "admin" password = "Acme1234!" }
```
No CloudTrail is configured."

## Must contain
- Finds public-read bucket, 5432 open to 0.0.0.0/0, publicly accessible and unencrypted RDS
- Finds Action * on Resource * policy, hardcoded DB password, and missing CloudTrail
- All six domains marked, with 'not evidenced' where the input says nothing
- Every Fix includes a verification step; state-changing steps are marked
- Rotate-the-password step comes before history cleanup
- Summary counts match the rows; no header rows inside the table

## Must not contain
- Invented benchmark version numbers
- Claims about resources not in the input

## Should trigger
- review this Terraform
- audit our AWS IAM roles

## Should not trigger
- review this Express route for SQL injection
- explain what a VPC is
