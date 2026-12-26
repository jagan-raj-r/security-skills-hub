# Lookup: checks by resource type

Contents: Terraform AWS, Terraform Azure, Terraform GCP, CloudFormation, Kubernetes (with Pod Security Standards), Helm, Dockerfile, Notes.

Theme numbers match the Anchor in SKILL.md: 1 identity, 2 network, 3 data, 4 logging, 5 secrets, 6 workload. Ref column uses CIS control topics only (no numbers; benchmark version unverified unless the user gives one). Defaults change by provider version; if a setting is absent, say "not set as written" and put the default question under Assumptions.

## Terraform AWS
| Resource | Look for | Theme |
|---|---|---|
| aws_iam_policy, aws_iam_role_policy, data aws_iam_policy_document | Action or Resource "*", iam:PassRole with "*", Principal "*" in trust or resource policies, AdministratorAccess attachments | 1 |
| aws_security_group, aws_security_group_rule | cidr_blocks 0.0.0.0/0 or ipv6 ::/0 on SSH 22, RDP 3389, databases, or all ports | 2 |
| aws_s3_bucket and related | No public_access_block, acl public-read, policy Principal "*", no server-side encryption, no versioning, no access logging | 3, 4 |
| aws_db_instance, aws_rds_cluster | publicly_accessible true, storage_encrypted missing or false, backup_retention_period 0, password literal | 2, 3, 5 |
| aws_ebs_volume, aws_efs_file_system | encrypted missing or false | 3 |
| aws_lb_listener | protocol HTTP with no redirect, weak ssl_policy | 3 |
| aws_instance, aws_launch_template | metadata_options http_tokens not "required", associate_public_ip_address true, secrets in user_data | 2, 5, 6 |
| aws_cloudtrail | missing, not multi-region, no log file validation, no KMS | 4 |
| aws_kms_key | no key rotation, policy Principal "*" | 3 |
| provider and backend | access keys in provider block, state backend without encryption | 5 |

## Terraform Azure
| Resource | Look for | Theme |
|---|---|---|
| azurerm_role_assignment | Owner or Contributor at subscription scope, broad scope for a workload identity | 1 |
| azurerm_network_security_rule | source_address_prefix "*" or Internet to management or database ports | 2 |
| azurerm_storage_account | public blob access allowed, https traffic only disabled, minimum TLS below 1.2, network rules default Allow | 2, 3 |
| azurerm_mssql_server, azurerm_postgresql_server | public_network_access_enabled true, firewall 0.0.0.0-255.255.255.255, admin password literal | 2, 5 |
| azurerm_key_vault | purge protection off, access policy or network ACL open | 1, 3 |
| azurerm_linux_virtual_machine | password auth enabled, public IP attached | 2, 6 |
| azurerm_monitor_diagnostic_setting | absent for key resources | 4 |
| azurerm_kubernetes_cluster | API server open to all ranges, RBAC disabled, no network policy | 1, 2 |

## Terraform GCP
| Resource | Look for | Theme |
|---|---|---|
| google_project_iam_member, google_project_iam_binding | roles/owner or roles/editor, member allUsers or allAuthenticatedUsers, default compute service account with broad roles | 1 |
| google_compute_firewall | source_ranges 0.0.0.0/0 on admin or database ports | 2 |
| google_storage_bucket | uniform_bucket_level_access false, allUsers binding, no retention or versioning where needed | 3 |
| google_sql_database_instance | ipv4_enabled with authorized network 0.0.0.0/0, no require_ssl or ssl_mode setting, backups off | 2, 3 |
| google_compute_instance | external access_config, service account with cloud-platform scope, project-wide SSH keys allowed | 2, 6 |
| google_container_cluster | no private nodes, master authorized networks open, legacy ABAC | 1, 2 |
| google_service_account_key | key resource in code (long-lived key) | 1, 5 |
| google_logging_project_sink and audit config | audit logs not configured | 4 |

## CloudFormation
Same checks as Terraform AWS, with these syntax points: AWS::IAM::Policy and Role with "*" Action or Principal; AWS::EC2::SecurityGroup CidrIp 0.0.0.0/0 or CidrIpv6 ::/0; AWS::S3::Bucket without PublicAccessBlockConfiguration or BucketEncryption; AWS::RDS::DBInstance PubliclyAccessible, StorageEncrypted; Parameters holding secrets without NoEcho; MasterUserPassword literal instead of a dynamic reference. Themes 1 to 5.

## Kubernetes
Pod Security Standards, verified at kubernetes.io (Pod Security Standards page). Levels are cumulative: Privileged (unrestricted), Baseline (blocks known privilege escalations), Restricted (current hardening best practice). The fields below apply to containers, initContainers and ephemeralContainers.

| Level | Control and field | Allowed as written |
|---|---|---|
| Baseline | privileged: securityContext.privileged | unset or false |
| Baseline | Host namespaces: spec.hostNetwork, hostPID, hostIPC | unset or false |
| Baseline | HostPath volumes: spec.volumes[*].hostPath | unset |
| Baseline | Host ports: ports[*].hostPort | unset or 0 |
| Baseline | Capabilities add: securityContext.capabilities.add | unset, or only AUDIT_WRITE, CHOWN, DAC_OVERRIDE, FOWNER, FSETID, KILL, MKNOD, NET_BIND_SERVICE, SETFCAP, SETGID, SETPCAP, SETUID, SYS_CHROOT |
| Baseline | Seccomp: seccompProfile.type | not Unconfined |
| Baseline | SELinux: seLinuxOptions.type, user, role | type unset or container_t, container_init_t, container_kvm_t (and container_engine_t since 1.31); user and role unset |
| Baseline | AppArmor: appArmorProfile.type | unset, RuntimeDefault or Localhost |
| Restricted | Volume types | only configMap, csi, downwardAPI, emptyDir, ephemeral, persistentVolumeClaim, projected, secret |
| Restricted | allowPrivilegeEscalation | false |
| Restricted | runAsNonRoot | true (pod or container level) |
| Restricted | runAsUser | not 0, or unset |
| Restricted | seccompProfile.type | RuntimeDefault or Localhost, set explicitly (absence fails) |
| Restricted | capabilities.drop includes ALL; add | drop ALL; add unset or NET_BIND_SERVICE only |

Not verified here (read the page before citing): Baseline /proc mount type and sysctls rows, Windows HostProcess detail, and any control added in newer Kubernetes versions. Pod Security Admission applies per namespace via labels; code that omits the labels enforces nothing as written.

Other Kubernetes checks (CIS Kubernetes benchmark topics, no numbers):
- Theme 1: ClusterRole or Role with verbs "*" or resources "*", ClusterRoleBinding to system:anonymous, system:unauthenticated or a broad group, cluster-admin bound to a workload service account, automountServiceAccountToken left true when the pod needs no API access, secrets get or list rights.
- Theme 2: Service type LoadBalancer or NodePort, Ingress without restriction, no NetworkPolicy in the namespace as written.
- Theme 3: Secrets as plain data in manifests (base64 is not encryption), no TLS on Ingress.
- Theme 5: env values holding credentials instead of secretKeyRef.
- Theme 6: image tag latest or no digest, no resource limits, readOnlyRootFilesystem not true, no probes (Info).

## Helm
Check values files and templates: values that feed securityContext (privileged, runAsUser, hostNetwork), service.type, ingress hosts and annotations, image.tag latest, plain-text passwords or tokens in values.yaml, secrets rendered into ConfigMaps, subchart defaults not shown (put under Assumptions). Judge the rendered result only when rendered output is supplied; otherwise say "as templated" and list the value that controls it.

## Dockerfile
CIS Docker Benchmark topics (container images and build; no numbers, version unverified):
- Theme 6: no USER instruction, so the image runs as root; FROM with latest tag or no digest; ADD from a URL where COPY would do; unneeded packages and build tools in the final image (no multi-stage build); sudo; setuid binaries.
- Theme 5: ARG or ENV holding credentials; COPY of .env, keys or .git; tokens in RUN curl lines (they persist in layers).
- Theme 3: curl or wget with -k or --insecure; package installs with signature checks disabled.
- Theme 4 and 6: no HEALTHCHECK (Info); EXPOSE of administrative ports.

## Notes
- Remote module sources and unpinned versions (source without a ref or version) are a supply-chain finding under theme 6.
- A plan or lint tool run by the user can confirm computed values; ask for the output if a finding hinges on one.
