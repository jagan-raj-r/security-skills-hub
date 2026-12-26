# Lookup and input formats

Contents: Where to look up each signal, Reading scanner formats.

## Where to look up each signal
| Signal | Source | Note |
|---|---|---|
| CVSS score and vector | NVD (nvd.nist.gov) or the vendor advisory | Use the score published. Only a v3.x vector: compute the base score from it and mark it computed. Name the version (v3.1 or v4.0). |
| KEV listing | CISA Known Exploited Vulnerabilities catalog, JSON and CSV feeds on cisa.gov | Listed means exploited in the wild. Not listed does not mean safe. |
| EPSS | FIRST EPSS (first.org/epss) | Probability 0 to 1 of exploitation in the next 30 days, plus a percentile. Published daily. |
| Fixed version | OSV (osv.dev), the GitHub advisory or the package registry | Use only what the source states. |
| Public exploit | Advisory references, vendor notes | Report availability only; never include or link exploit code. |

Tell the user to look these up when the input lacks them. Do not fill from memory.

## Reading scanner formats
- npm audit (JSON): vulnerabilities map with severity, via (the chain), range, fixAvailable (name and version, or true/false).
- pip-audit (JSON): dependencies list; vulns with id, fix_versions.
- Trivy (JSON): Results[].Vulnerabilities[] with VulnerabilityID, PkgName, InstalledVersion, FixedVersion, Severity, CVSS.
- Snyk (JSON): vulnerabilities[] with id, packageName, version, cvssScore, fixedIn, from (path), isUpgradable.
- Dependabot alerts: advisory ID (GHSA), CVE, manifest, scope (runtime or development), patched version.
- OSV (JSON): vulns[] with id, aliases, affected ranges, fixed events; severity may be absent.
- SBOM (CycloneDX or SPDX): lists components only. No vulnerabilities, so ask for a scan or say "no vulnerability data in input".
- Plain dependency list: no findings can be produced; list the lookups needed.

Scanner severity labels are not CVSS scores. If only a label is given, record it as the label and "no score".
Same issue under a GHSA ID and a CVE alias: merge into one finding.
