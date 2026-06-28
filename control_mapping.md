# Control Mapping

    This document summarizes the control mapping approach. The Excel workbook contains the full `Control Mapping` tab.

    | ControlRef | Framework | Control Objective | Microsoft Capability | Evidence Artifact | Owner | Frequency | Management Use | Audit Readiness Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CTRL-0001 | ISO/IEC 27001:2022 | Asset visibility and endpoint coverage | Microsoft Defender for Cloud | Endpoint inventory export | Cloud Security Lead | Monthly | Risk reduction steering | Ready |
| CTRL-0002 | NIST CSF | Malware prevention and EDR monitoring | Microsoft Intune | Defender health report | Cloud Security Lead | Monthly | Audit readiness | Ready |
| CTRL-0003 | CIS Controls | Identity risk detection and response | Microsoft Sentinel-style SIEM | Intune compliance report | IAM Manager | Monthly | Audit readiness | Ready |
| CTRL-0004 | PCI DSS evidence expectation | Strong authentication and conditional access | Microsoft Defender for Endpoint | Entra risk export | DLP Governance Owner | Weekly | Operational health tracking | Evidence gap |
| CTRL-0005 | CISM-style governance | Device configuration compliance | Microsoft Entra ID | Conditional access policy register | Endpoint Operations | Monthly | Audit readiness | Needs enrichment |
| CTRL-0006 | Security operations management | Sensitive data leakage prevention | Microsoft Purview DLP | Purview DLP incident evidence | Risk Office | Daily | Exception governance | Needs enrichment |
| CTRL-0007 | Audit evidence readiness | Cloud security posture management | Secure Score-style governance | Defender for Cloud recommendation export | Risk Office | Event-driven | Operational health tracking | Ready |
| CTRL-0008 | ISO/IEC 27001:2022 | Centralized alert triage and correlation | Microsoft Defender for Cloud | SIEM triage timeline | Risk Office | Daily | Executive reporting | Ready |
| CTRL-0009 | NIST CSF | Exception approval and expiry management | Microsoft Intune | Exception approval record | DLP Governance Owner | Weekly | Exception governance | Ready |
| CTRL-0010 | CIS Controls | Remediation ownership and SLA tracking | Microsoft Sentinel-style SIEM | Remediation closure screenshot | IAM Manager | Weekly | Audit readiness | Ready |
| CTRL-0011 | PCI DSS evidence expectation | Management reporting and risk acceptance | Microsoft Defender for Endpoint | Executive dashboard pack | DLP Governance Owner | Quarterly | Risk reduction steering | Management review required |
| CTRL-0012 | CISM-style governance | Audit evidence collection and retention | Microsoft Entra ID | Endpoint inventory export | DLP Governance Owner | Weekly | Exception governance | Ready |
| CTRL-0013 | Security operations management | Asset visibility and endpoint coverage | Microsoft Purview DLP | Defender health report | Cloud Security Lead | Monthly | Executive reporting | Ready |
| CTRL-0014 | Audit evidence readiness | Malware prevention and EDR monitoring | Secure Score-style governance | Intune compliance report | Security Operations Manager | Event-driven | Risk reduction steering | Needs enrichment |
| CTRL-0015 | ISO/IEC 27001:2022 | Identity risk detection and response | Microsoft Defender for Cloud | Entra risk export | Security Operations Manager | Weekly | Executive reporting | Ready |
| CTRL-0016 | NIST CSF | Strong authentication and conditional access | Microsoft Intune | Conditional access policy register | DLP Governance Owner | Quarterly | Executive reporting | Ready |

    ## Mapping approach

    - **ISO/IEC 27001:2022:** used for access control, asset visibility, logging, monitoring, incident response, supplier/system configuration, and management review style evidence.
    - **NIST CSF:** used to show Identify, Protect, Detect, Respond, and Recover operational coverage.
    - **CIS Controls:** used for inventory, secure configuration, malware defense, logging, access control, data protection, and vulnerability/posture remediation.
    - **PCI DSS evidence expectations:** used as an evidence discipline for endpoint protection, access control, logging, vulnerability remediation, malware controls, and data protection.
    - **CISM-style governance:** used to show risk ownership, exception approval, management reporting, and control effectiveness review.
