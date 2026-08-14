# Analysis Plan

## Main Comparison
The main cross-sector analysis compares:
**MFS vs E-Commerce vs Ride-Sharing**

## Initial Descriptive Measures

1. Proportion of apps containing each confirmed vulnerability
2. Average confirmed vulnerabilities per application
3. Vulnerability prevalence by MASVS domain
4. Severity distribution
5. First-party vs third-party vulnerability distribution
6. Permission/security-risk distributions
7. Candidate vs confirmed finding counts
8. False-positive rate where the verification denominator supports it

## Calculating Prevalence

When reporting prevalence, the denominator must be explicit.

Prevalence of Vulnerability V = (confirmed apps with vulnerability V) / (apps successfully evaluated for V) × 100

Explicitly distinguish:
- **$N_{collected}$**: all applications collected
- **$N_{analyzed}$**: applications successfully processed
- **$N_{verified}$**: applications for which the relevant finding was manually assessed

*Statistical test selection pending final sample size and distribution.*
