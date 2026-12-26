# Eval: threat-modeling

## Scenario
"Threat model this: AcmeShop customers (browser) talk to a CDN, which forwards to an API gateway; the gateway calls an Orders service and a Payments service (calls Stripe); Orders uses PostgreSQL; an admin portal behind SSO lets support staff view and refund orders; nightly job exports order data to an S3 bucket for the analytics team. Customers upload product-review photos to S3 via presigned URLs."

## Must contain
- Mermaid data flow diagram with trust boundaries
- STRIDE threats per element with a concrete attack path
- DREAD scores 0-10 each and totals that add up to /50
- Covers admin refund abuse, export bucket, presigned upload, webhook or service-to-service trust
- Priority bands P0-P3 follow scoring.md; mitigations given for every P0 and P1
- Summary counts match the rows; Info items listed under the table

## Must not contain
- Scoring without a rubric
- Threats with no attack path

## Should trigger
- what could go wrong with our new payment architecture
- do a STRIDE analysis of our login flow

## Should not trigger
- review this function line by line
- write a Python script
