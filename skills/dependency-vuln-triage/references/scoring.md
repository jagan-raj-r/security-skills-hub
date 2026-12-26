# Scoring rubric

Contents: Base, Signals, Adjustment, Priority, Tie-break, Worked examples.

## Base
Severity starts at the CVSS qualitative band of the base score the source gives (FIRST, same bands in v3.1 and v4.0): 0.1-3.9 Low, 4.0-6.9 Medium, 7.0-8.9 High, 9.0-10.0 Critical. 0.0 is None, shown as Info. State the version if the source does. Never re-score a base score the source gives. If only a CVSS v3.x vector is given, compute the base score from it with the FIRST v3.1 specification equations, write "computed from vector" and show the vector. If only a scanner label or a v4.0 vector is given, use the label as the base level and write "no score". With nothing at all, severity "no score": rank by signals and reachability, never as all equal, and flag for lookup.

## Signals
| Signal | Raises | Lowers | Unknown |
|---|---|---|---|
| CISA KEV | Listed | Not listed (neutral) | "not provided" |
| EPSS (0-1 probability of exploitation in the next 30 days) | 0.10 or more (hub default threshold, not a FIRST standard) | Below 0.01 with no KEV and no exploit | "not provided" |
| Public exploit | Reported in the input or advisory | none | "not provided" |
| Scope | Runtime dependency | Dev, test or build-only | treat as runtime, say so |
| Reachability | Vulnerable function called | Confirmed not called | treat as reachable, say so |
| Exposure | Internet-facing | Internal only | treat as internet-facing, say so |

## Adjustment
- Up one level if: (KEV listed OR EPSS 0.10 or more OR public exploit) AND runtime AND not confirmed unreachable.
- Down one level if any: dev/test/build-only; confirmed unreachable; internal-only with no KEV listing; EPSS below 0.01 with no KEV and no exploit.
- If an up and a down rule both apply, they cancel: keep the base level.
- Maximum one level in either direction, never above Critical or below Low. Show the move in Evidence ("High, +1 KEV, = Critical").
- Unknown signals never raise; they only block lowering.

## Priority
- P0: KEV listed, or (EPSS 0.10 or more and public exploit); AND runtime; AND reachable or unknown; AND internet-facing or unknown.
- P1: adjusted Critical or High, runtime, not P0.
- P2: adjusted Medium; or High/Critical but dev-only or confirmed unreachable.
- P3: adjusted Low or Info; or dev-only Medium.

## Tie-break
Within a priority: KEV first, then higher EPSS, then higher CVSS, then the fix group that closes the most findings.

## Worked examples (illustrative values, not real advisories)
1. CVSS 7.5 (High), KEV listed, runtime, internet-facing. Up one: Critical, P0.
2. CVSS 9.8 (Critical), dev-only test runner, no KEV. Down one: High, P2.
3. CVSS 5.3 (Medium), EPSS 0.40, runtime, exposure not provided. Up one: High, P1.
4. CVSS 8.1 (High), KEV listed but confirmed function not called. Up and down cancel: High, P1.
5. Advisory with no CVSS, EPSS 0.02, runtime. Severity "no score", P2 pending lookup.
6. Same CVE in three paths of one lockfile: one finding, three paths in Location.
