# High-value checks by domain

Treat as prompts for what to look for; confirm against the current CIS benchmark for the provider (versions change, IDs not listed here).

## 1 Identity and access
| Provider | Check |
|---|---|
| AWS | Action or Resource "*"; iam:PassRole, sts:AssumeRole with broad trust; root access keys or no root MFA; unused or old access keys; users with inline admin; trust policies with Principal "*" and no condition |
| Azure | Owner/Contributor at subscription scope for users or apps; permanent Entra privileged roles (no PIM); no MFA or Conditional Access; service principal secrets that never expire; guest users with roles |
| GCP | roles/owner or roles/editor on users or default service accounts; user-managed service account keys; allUsers/allAuthenticatedUsers bindings; serviceAccountUser/TokenCreator at project level |
| K8s | cluster-admin bindings to broad subjects; wildcard verbs/resources in Roles; default service account with token auto-mounted |

## 2 Data protection
| Provider | Check |
|---|---|
| AWS | S3 Block Public Access off; no default encryption; RDS/EBS unencrypted; KMS key policy granting "*"; no key rotation; secrets in env vars or user data instead of Secrets Manager/SSM |
| Azure | Storage allowBlobPublicAccess true; HTTPS-only off; TLS below 1.2; SQL without TDE; Key Vault without soft delete and purge protection; secrets outside Key Vault |
| GCP | Buckets with public IAM or no uniform bucket-level access; no CMEK where required; Cloud SQL without SSL required; secrets in metadata instead of Secret Manager |
| K8s | Secrets unencrypted in etcd (no KMS provider); secrets in ConfigMaps or env literals |

## 3 Network exposure
| Provider | Check |
|---|---|
| AWS | Security groups open to 0.0.0.0/0 or ::/0 on 22, 3389, DB ports; public RDS; public subnets with workloads; default SG with rules |
| Azure | NSG Any source on management/DB ports; public IP on VMs; storage/SQL/Key Vault without private endpoint or firewall; App Service without access restrictions |
| GCP | Firewall 0.0.0.0/0 on 22, 3389; default network in use; public Cloud SQL IP with 0.0.0.0/0 authorized network; no VPC Service Controls for sensitive data |
| K8s | Public API endpoint with open CIDR; no NetworkPolicy (default allow); LoadBalancer services for internal apps |

## 4 Logging and detection
| Provider | Check |
|---|---|
| AWS | CloudTrail multi-region and log file validation; log bucket not public and write-protected; VPC flow logs; GuardDuty and Security Hub enabled; Config recorder on |
| Azure | Activity Log and diagnostic settings exported; Defender for Cloud plans on; NSG flow logs; Key Vault and storage logging; retention |
| GCP | Admin Activity always on; Data Access audit logs for sensitive services; log sinks and retention locks; VPC flow logs; Security Command Center enabled |
| K8s | API server audit logging enabled; workload logs shipped off-node |

## 5 Compute and workload hardening
| Provider | Check |
|---|---|
| AWS | EC2 IMDSv2 required (HttpTokens=required); public AMIs; instance profiles over-privileged; Lambda with broad roles; ECR scan on push |
| Azure | VMs without managed identity or disk encryption; no patch management; AKS with local accounts and no Entra integration |
| GCP | Default compute service account with editor; Shielded VM off; OS Login off; GKE legacy ABAC or metadata exposure (no Workload Identity) |
| K8s | privileged, hostPath, hostNetwork, runAsNonRoot unset, allowPrivilegeEscalation true, no resource limits, :latest images, Pod Security Admission not enforced |

## 6 IaC and supply chain hygiene
- Secrets, keys or tokens in code, tfvars or state; state file in a bucket without encryption, versioning or restricted access.
- Modules and providers unpinned (no version constraint or lockfile); unverified registry sources.
- No scanner in CI (Checkov, Trivy, tfsec successor in Trivy, KICS) and no policy-as-code gate.
- Containers/images from untrusted registries, no digest pinning, no signature verification.
- Terraform: review `terraform plan` output for destroys and replacements before apply.
