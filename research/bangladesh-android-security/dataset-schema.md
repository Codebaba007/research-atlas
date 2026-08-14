# Dataset Schema

The research dataset must be represented at two levels to separate application-wide metadata from specific vulnerability findings. Explicit denominators ($N_{collected}$, $N_{analyzed}$, $N_{verified}$) must be maintained.

## Definitions
- **$N_{collected}$**: all applications collected.
- **$N_{analyzed}$**: applications successfully processed.
- **$N_{verified}$**: applications for which the relevant finding was manually assessed.

*Denominators must remain explicit to accurately reflect tool failures and dataset attrition throughout the pipeline.*

---

## Level 1: Application-Level Table

Represents application-wide metadata.

| Field | Purpose | Expected Format/Type | Source | Status |
| :--- | :--- | :--- | :--- | :--- |
| `app_id` | Stable internal identifier | String/UUID | Generated | Required |
| `app_name` | Public application name | String | Play Store | Required |
| `sector` | MFS, E-Commerce, or Ride-Sharing | Categorical | Protocol | Required |
| `developer` | Application owner/publisher | String | Play Store | Optional |
| `package_name` | Android package identifier | String | APK | Required |
| `version` | Exact version analyzed | String | APK | Required |
| `version_code` | Internal version code | Integer | APK | Optional |
| `min_sdk` | Minimum supported Android SDK | Integer | APK | Required |
| `target_sdk` | Target Android SDK | Integer | APK | Required |
| `apk_format` | APK, XAPK, or split-APK | Categorical | Acquisition | Required |
| `apk_size` | Artifact size at acquisition | Integer (Bytes) | File System | Required |
| `sha256` | Integrity identifier | String (Hash) | Generated | Required |
| `source` | APK acquisition source | String | Acquisition | Required |
| `acquisition_date` | Date artifact was obtained | Date (YYYY-MM-DD) | Protocol | Required |
| `analysis_status` | Complete, Partial, or Failed | Categorical | Pipeline | Required |
| `mobsf_score` | Secondary security metric | Integer (0-100) | MobSF | Optional |
| `candidate_findings` | Total automated candidate findings | Integer | MobSF | Required |
| `confirmed_findings` | Count of manually confirmed findings | Integer | Verification | Required |

---

## Level 2: Finding-Level Table

Represents candidate or confirmed findings for specific apps.

| Field | Purpose | Expected Format/Type | Source | Status |
| :--- | :--- | :--- | :--- | :--- |
| `finding_id` | Stable finding identifier | String/UUID | Generated | Required |
| `app_id` | Link to application record | String/UUID | Level 1 Table | Required |
| `sector` | Sector of the application | Categorical | Level 1 Table | Required |
| `mobsf_finding` | Original scanner finding name | String | MobSF | Required |
| `vulnerability_type` | Normalized vulnerability label | String | Classification | Required |
| `severity` | Scanner/protocol severity | Categorical | MobSF/Protocol| Required |
| `owasp_masvs` | Standardized MASVS domain | String | Classification | Required |
| `mastg_test` | Specific MASTG test | String | Classification | Optional |
| `cwe` | CWE identifier | String | Classification | Optional |
| `file_path` | Location of the finding | String | MobSF/Verification| Optional |
| `class` | Code-level location (class) | String | Verification | Optional |
| `method` | Code-level location (method) | String | Verification | Optional |
| `android_component`| Activity, Service, Receiver, etc. | Categorical | Verification | Optional |
| `namespace` | Package responsible for finding | String | Verification | Optional |
| `first_party_or_third_party`| Code origin attribution | Categorical | Verification | Optional |
| `evidence` | Short technical evidence | String | Verification | Required |
| `manual_verification`| Verification status | Categorical | Verification | Required |
| `dynamic_verification`| Runtime testing result | String | Verification | Optional |
| `notes` | Additional technical context | String | Verification | Optional |

### Verification Status Definitions for `manual_verification`:
- **Confirmed**: Evidence supports that the security issue is present and relevant.
- **False Positive**: Scanner reported finding, but inspection shows it is not applicable/security-relevant.
- **Uncertain**: Available evidence is insufficient for defensible confirmation/rejection.
- **Not Applicable**: Finding cannot meaningfully be evaluated for the application architecture.
