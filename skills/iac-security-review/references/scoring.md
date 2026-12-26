# Scoring

Method: likelihood x impact, then fixed raises. The method is the hub's cloud-configuration pattern; the bands below are this skill's own definition, not an external standard.

## Step 1: base level
Likelihood and impact are each 1 (Low), 2 (Medium) or 3 (High). Base = product.

| Product | Base level |
|---|---|
| 1 | Info |
| 2 or 3 | Low |
| 4 | Medium |
| 6 or 9 | High |

Anchor examples:
- Likelihood 3: the weakness works with no further condition in the code, for example a security group open to 0.0.0.0/0 on SSH. 2: needs one more condition, for example an attacker already inside the VPC. 1: needs several conditions or a privileged insider.
- Impact 3: admin control, or read or write of a data store, or node escape. 2: limited data or a single workload. 1: hygiene or detection loss only, for example missing tags or log retention too short.

## Step 2: fixed raises
Each raise is +1 level on the scale Info, Low, Medium, High, Critical. Each applies at most once per finding.
- +1 internet exposure: the code itself makes the resource reachable from the internet (0.0.0.0/0 or ::/0, public IP, public load balancer, public access flag, K8s Service type LoadBalancer or NodePort, Ingress with no restriction). Exposure that depends on a variable or module not supplied is not counted; list it under Assumptions.
- +1 sensitive data: the code shows the resource holds or reaches sensitive data (database, secret store, backup, log with personal data, names or tags such as pii, prod-customers) or context.md says so. If unknown, write "data: unverified" and do not raise.
- +1 chaining: another finding in this report combines with it into a path (for example public ingress + privileged container + wildcard role). List the chained IDs in Evidence. Both ends of the chain get the raise once.

## Step 3: cap and Critical gate
- Cap at Critical.
- Critical requires confirmed evidence in the supplied code (a quoted line, not an inference) AND Confidence High. If either is missing, report High and state "Critical withheld: <reason>".
- Confidence: High = the code states it directly; Medium = depends on a default or a module input not supplied; Low = inferred. Low confidence findings cannot exceed Medium.

## Merging
The same issue on several resources (for example five buckets without encryption) is one finding. Location lists every resource with file:line. Score it once, using the worst instance.

## Tie-break
Higher severity first, then findings with the +1 internet exposure raise, then lower theme number in the Anchor order, then file order.

## Example score line
`L=3 I=3 base=High raises=+exposure,+data final=Critical (cap) confidence=High`
