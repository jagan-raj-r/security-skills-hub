# Usage guide

Example prompts:

- "Run iac-security-review on this Terraform module before we merge." (paste files)
- "Review this Kubernetes Deployment and tell me which Pod Security Standards level it meets."
- "Is this Dockerfile safe to ship? Give me a corrected version."
- "Check this CloudFormation template for public exposure and missing encryption."
- "Review these Helm values for the prod environment."

Tips: say the tool, cloud and environment, and whether the workload is internet-facing. For more accurate results, add a context.md next to the code or paste it with the request: data classification, which resources are internet-facing by design, accepted risks, module sources. The skill works without it; with it, fewer items stay "unverified". Results can differ between runs, so recheck findings against your own plan output or linter before acting.
