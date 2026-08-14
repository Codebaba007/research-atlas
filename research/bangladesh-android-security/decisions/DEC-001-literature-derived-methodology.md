# DEC-001: Literature-Derived Methodology

## Context
Large-scale Android security studies often rely on automated scanners (like MobSF), but other studies highlight that automated findings contain false positives or lack context without manual validation.

## Decision
MobSF is the automated screening layer, not ground truth.

## Reasoning
To achieve a scalable yet empirically valid cross-sector comparison, we need automation to extract candidate findings and manual review to verify them. Equating automated output directly to vulnerabilities creates unacceptable false positive rates.

## Evidence from literature
- Large-scale MobSF studies show automated scanning can support scalable screening.
- Automated findings are not equivalent to confirmed vulnerabilities.

## Consequences
Candidate findings from MobSF must go through a manual triage and verification stage before being considered confirmed vulnerabilities.

## Status
Accepted for current methodology
