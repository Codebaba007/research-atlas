# DEC-003: Verification Policy

## Context
Automated tools frequently flag findings that are not exploitable or relevant given the application context.

## Decision
Automated candidate findings require appropriate manual verification before they can be treated as confirmed vulnerabilities.

## Reasoning
Without manual verification, the research would merely be measuring the output patterns of a specific scanner rather than actual security risks present in the Bangladeshi application ecosystem.

## Evidence from literature
Bangladesh financial analysis and Indonesian banking work demonstrate the importance of manual validation/reverse engineering, as automated findings may contain false positives or lack contextual confirmation.

## Consequences
Verification may involve JADX, Apktool, or targeted dynamic analysis. Findings will be classified into Confirmed, False Positive, Uncertain, or Not Applicable.

## Status
Accepted for current methodology
