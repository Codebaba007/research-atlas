# DEC-002: Dataset Structure

## Context
When conducting comparative security analysis, we need to distinguish between application-level properties (e.g., sector, SDKs) and the individual vulnerabilities found within them.

## Decision
Use a two-level application-level and finding-level dataset.

## Reasoning
A dual-level dataset schema ensures that app metadata is not duplicated unnecessarily and that findings can be tracked with their specific attributes (e.g., origin, type) independently of the application baseline.

## Evidence from literature
The literature highlights the necessity of distinguishing between different sectors and tracking finding origins (first vs third-party), which requires structured datasets.

## Consequences
We must maintain explicit denominators ($N_{collected}$, $N_{analyzed}$, $N_{verified}$) to prevent tool failures from silently distorting statistical prevalence.

## Status
Accepted for current methodology
