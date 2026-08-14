# Bangladesh Android Security Research

## Purpose
Comparative security assessment of Bangladeshi Android applications across:
- Financial Services / MFS
- E-Commerce
- Ride-Sharing

## 1. Research Objective
To conduct a comparative security assessment of Bangladeshi Android applications across three critical sectors using a unified static analysis and verification pipeline.

## 2. Research Question
How do the security vulnerability profiles of Bangladeshi Financial Services/MFS, E-Commerce, and Ride-Sharing Android applications differ when evaluated using a common static-analysis, verification, and OWASP-based methodology?
*(See [Initial / Working Research Questions](research-questions.md))*

## 3. Research Gap
The current research gap is a methodological and comparative one. While existing studies cover different sectors, geographic contexts, security properties, and analysis techniques, this study seeks to unify these approaches into a common empirical framework for comparing multiple Bangladeshi application sectors.
*(See [Research Gap](research-gap.md))*

## 4. Current Methodology
**Current Phase:** Literature → Methodology Design

The proposed methodology involves automated static analysis followed by manual verification of significant findings, ensuring that automated tools are used as a detection layer rather than ground truth.
*(See [Methodology](methodology.md) and [Literature Decisions](literature-decisions.md))*

## 5. Scope
The scope encompasses Android applications operating in Bangladesh that fall within the defined target sectors, utilizing publicly available APKs.

## 6. Sectors
1. Financial Services / Mobile Financial Services (MFS)
2. E-Commerce
3. Ride-Sharing

## 7. Research Pipeline
1. Dataset Collection
2. APK Standardization
3. Automated Static Analysis
4. Triage + Manual Verification
5. OWASP MASVS / MASTG Classification
6. Cross-Sector Analysis

## 8. Dataset Architecture
The dataset will be represented at two levels:
- Application-level Metadata Table
- Finding-level Table
*(See [Dataset Schema](dataset-schema.md))*

## 9. Current Status
**Current Phase:** Literature → Methodology Design

*(Note: The project is in the methodology design phase. No final sample sizes have been established, and pilot analysis has not commenced.)*

## 10. Research Documents / Links
- [Research Questions](research-questions.md)
- [Research Gap](research-gap.md)
- [Literature Decisions](literature-decisions.md)
- [Methodology](methodology.md)
- [Dataset Schema](dataset-schema.md)
- [Inclusion Criteria](inclusion-criteria.md)
- [Vulnerability Taxonomy](vulnerability-taxonomy.md)
- [Analysis Plan](analysis-plan.md)
- [Decision Records](decisions/)
- [Findings](findings/README.md)
