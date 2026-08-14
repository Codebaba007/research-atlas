# DEC-004: OWASP Classification

## Context
Comparing vulnerabilities across sectors requires a standardized taxonomy. Raw tool output labels can vary and do not always represent a stable taxonomy.

## Decision
Use OWASP MASVS as the common top-level taxonomy and MASTG references where a valid mapping exists.

## Reasoning
OWASP provides an internationally recognized standard for mobile application security. Mapping to MASVS domains allows for a structured and defensible comparison between different applications and sectors.

## Evidence from literature
Bangladesh and Indonesian studies use OWASP MASVS-oriented classifications, as raw tool labels are not a stable cross-study taxonomy.

## Consequences
Original tool finding names must be preserved alongside the mapped MASVS taxonomy. Mappings should only be made where supported by evidence and valid guidance.

## Status
Accepted for current methodology
