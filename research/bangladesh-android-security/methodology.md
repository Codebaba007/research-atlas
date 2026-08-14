# Methodology

**CURRENT / WORKING METHODOLOGY**

The current working pipeline is designed to systematically assess and verify the security posture of Android applications.

## Pipeline Overview

Collect
↓
Standardize APKs
↓
MobSF Scan
↓
Triage
↓
Manual Verification
↓
OWASP Mapping
↓
Cross-Sector Comparison

---

## Stages

### Stage 1: Dataset Collection
- **Purpose**: Identify and acquire relevant applications for the target sectors.
- **Input**: Sector definitions and inclusion criteria.
- **Process**: Discover and download APKs.
- **Output**: Raw APK dataset.
- **Relevant Research Decision**: Define cross-sector parameters and preserve sources.
- **Important Limitations**: Public availability constraints.

### Stage 2: APK Standardization
- **Purpose**: Prepare APKs for uniform automated analysis.
- **Input**: Raw APKs, XAPKs, split-APKs.
- **Process**: Fusing split-APKs and unpacking XAPKs into standard analyzable `.apk` formats.
- **Output**: Standardized APKs ready for analysis.
- **Relevant Research Decision**: Explicitly tracking tool failures and analysis status.
- **Important Limitations**: Obfuscation and unsupported formats may cause analysis failures.

### Stage 3: Automated Static Analysis
- **Purpose**: Baseline security screening and candidate finding generation.
- **Input**: Standardized APKs.
- **Process**: Run MobSF to perform static analysis.
- **Output**: Raw MobSF reports containing candidate findings and MobSF scores.
- **Relevant Research Decision**: MobSF is a detection layer, not ground truth.
- **Important Limitations**: Tool coverage can fail; raw findings contain false positives.

### Stage 4: Triage + Manual Verification
- **Purpose**: Filter false positives and confirm findings.
- **Input**: Candidate findings from MobSF.
- **Process**: Decompile apps (e.g., using JADX, Apktool) and manually inspect Smali/code to establish relevance and exploitability. Targeted dynamic validation is used when necessary.
- **Output**: Verified findings classified as Confirmed, False Positive, Uncertain, or Not Applicable.
- **Relevant Research Decision**: Candidate findings must be triaged, and important findings must be manually verified.
- **Important Limitations**: Manual verification is time-consuming and relies on researcher expertise.

### Stage 5: OWASP MASVS / MASTG Classification
- **Purpose**: Standardize the vulnerability taxonomy.
- **Input**: Confirmed findings.
- **Process**: Map findings to corresponding OWASP MASVS domains and MASTG tests (where valid).
- **Output**: Normalized vulnerabilities mapped to OWASP standards.
- **Relevant Research Decision**: Confirmed findings should be mapped to OWASP MASVS/MASTG, preserving original MobSF finding names.
- **Important Limitations**: Not all automated findings have a clean 1:1 mapping to OWASP standards.

### Stage 6: Cross-Sector Analysis
- **Purpose**: Compare vulnerability profiles across sectors.
- **Input**: Classified, confirmed vulnerabilities.
- **Process**: Analyze prevalence and distribution across MFS, E-Commerce, and Ride-Sharing sectors.
- **Output**: Comparative security benchmark.
- **Relevant Research Decision**: Confirmed vulnerability prevalence is the primary comparative outcome.
- **Important Limitations**: Sample size dependencies and dataset attrition impacts.

---

## Important Methodological Principles

1. MobSF is a detection layer, not ground truth.
2. Candidate findings must be triaged.
3. Important findings must be manually verified.
4. Manual verification may use JADX, Apktool, or Smali/code inspection.
5. Dynamic analysis is targeted, not mandatory for every finding.
6. Confirmed findings should be mapped to OWASP MASVS, relevant MASTG tests where valid, and CWE where supported.
7. Preserve original MobSF finding names.
8. Track first-party vs third-party origin where feasible.
9. Explicitly track tool failures and analysis status.
10. MobSF score is a supporting metric, not the sole or primary outcome.
11. Confirmed vulnerability prevalence is the primary comparative outcome.
