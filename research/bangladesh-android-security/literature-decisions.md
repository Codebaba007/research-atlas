# Literature-Derived Research Decisions

This document bridges the literature evidence, exposed methodological problems, and the research decisions made for our study.

| Literature Evidence | Problem / Limitation Exposed | Decision for Our Study |
| :--- | :--- | :--- |
| **A. Automated scanning**: Large-scale MobSF studies show automated scanning can support scalable screening. | Automated findings are not equivalent to confirmed vulnerabilities. | Use MobSF as the primary screening layer, not ground truth. |
| **B. Manual verification**: Bangladesh financial analysis and Indonesian banking work demonstrate manual validation/reverse engineering. | Automated findings may contain false positives or lack contextual confirmation. | Manually verify important findings. |
| **C. Dynamic validation**: Bangladesh financial work demonstrates runtime testing can reveal behavior not established by static analysis. | Static evidence may not prove runtime behavior. | Use targeted dynamic validation where necessary rather than full dynamic testing for every APK. |
| **D. APK format / analysis failures**: The Bangladesh study identifies XAPK/split-APK and architecture-related tool failures. | Tool failures can silently shrink the effective dataset. | Create an explicit APK standardization stage and preserve analysis-status metadata. |
| **E. OWASP taxonomy**: Bangladesh and Indonesian studies use OWASP MASVS-oriented classifications. | Raw tool labels are not a stable cross-study taxonomy. | Map confirmed findings to OWASP MASVS and relevant MASTG tests where supported. |
| **F. Third-party code**: The Bangladesh study identifies vulnerable SDK/payment components. | First-party and third-party findings can become mixed. | Track package namespace and first-party vs third-party origin. |
| **G. Permission context**: The permission study shows permission request/use context can differ. | Permission counts alone do not establish a vulnerability. | Where permissions are analyzed, preserve Android component/context information and interpret anomalies carefully. |
| **H. Cross-sector comparison**: The reviewed studies cover different sectors separately. | There is no single common comparison framework across our three Bangladesh sectors. | Apply the same core collection, normalization, scanning, verification, and classification process to all sectors. |
