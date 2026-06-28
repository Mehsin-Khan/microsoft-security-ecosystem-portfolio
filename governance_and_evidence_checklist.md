# Governance and Evidence Checklist

| Evidence Area | Microsoft Source | Evidence Item | Framework Use | Audit Readiness Check |
| --- | --- | --- | --- | --- |
| Endpoint inventory | Defender for Endpoint / Intune | Asset coverage and last seen status | ISO 27001 asset/security operations, CIS inventory | Shows scope completeness and stale device cleanup |
| Defender health | Microsoft Defender for Endpoint | Sensor health, AV mode, EDR status | NIST Detect/Respond, PCI malware protection expectations | Shows operational monitoring and alert signal reliability |
| Device compliance | Microsoft Intune | Compliance state, encryption, firewall, ASR, patch age | CIS safeguards, ISO endpoint controls | Shows configuration compliance and owner remediation |
| Identity risk | Microsoft Entra ID | Risky sign-ins, MFA result, CA policy outcome | ISO access control, NIST Protect/Detect | Shows identity risk triage and account protection |
| Conditional access | Microsoft Entra ID | Policy register, exceptions, review dates | CISM governance, audit evidence readiness | Shows access governance and exception control |
| DLP incidents | Microsoft Purview DLP | Policy match, action, false-positive decision | PCI data protection evidence, ISO information transfer | Shows sensitive data protection and triage rationale |
| Cloud posture | Defender for Cloud | Recommendation severity, age, secure score impact | NIST Identify/Protect, CIS cloud hardening | Shows posture management and secure score improvement |
| SIEM triage | Microsoft Sentinel-style workflow | Case lifecycle, source, entity, action, SLA | NIST Respond, security operations management | Shows end-to-end incident handling |
| Exceptions | Governance register | Reason, compensating control, approval, expiry | CISM governance and risk acceptance | Shows controlled risk acceptance |
| Remediation | Remediation tracker | Owner, due date, SLA, closure evidence | Audit readiness and management reporting | Shows accountability and closure discipline |
