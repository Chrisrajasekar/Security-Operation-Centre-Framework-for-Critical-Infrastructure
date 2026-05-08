# Security-Operation-Centre-Framework-for-Critical-Infrastructure
This GitHub project is designed to be a "living" technical portfolio that demonstrates your ability to operate as a Senior SOC Analyst  who prioritizes proactive defense over reactive alert-clearing. By referencing the historical context of the critical infrastructure sector, this repository showcases your strategic value to a team like Cyderes.

# 🛡️ Sentinel: Proactive SOC Framework for Energy Infrastructure

## 📌 Project Overview
This repository establishes a high-fidelity, proactive daily operational framework.It is specifically tuned for critical infrastructure environments (Oil & Gas), focusing on identifying "Initial Access" markers and validating automated response systems to prevent large-scale outages.

[cite_start]This framework demonstrates my ability to manage enterprise security using **Microsoft Sentinel**, **Defender for Office 365**, **Proofpoint**, and **Abnormal Security**[

---

## ⚡ The "Daily Five" Proactive Framework
A Senior SOC Analyst's value is measured by the incidents they prevent.This table outlines the specific daily actions I take to harden the environment.

| Task | Category | Why It Matters | Proactive Action |
| :--- | :--- | :--- | :--- |
| **1. Zero-Hour Email Analysis** | 📧 Email Security | Suncor relies on a massive vendor network; attackers use BEC to impersonate them. | Pivot from reported phish to search mail flow for "homoglyph" domains (e.g., `sunc0r.com`). |
| **2. EDR "LotL" Hunting** | 🖥️ Endpoint Security | Ransomware often starts with "living-off-the-land" commands to bypass traditional AV. | Run daily queries for suspicious `PowerShell` or `mshta.exe` executions outside maintenance windows. |
| **3. Impossible Travel Audit** | 🆔 Identity Security | Compromised credentials for service accounts are primary ransomware entry points. | Correlate `svc-` account logins against known VPN exit nodes to catch unauthorized access. |
| **4. Supply Chain Intel Sync** | 🌐 Threat Intel | Energy companies are prime targets for geo-political actors. | Ingest IOCs from the Canadian Centre for Cyber Security and "retro-hunt" 30 days of logs. |
| **5. SOAR Playbook Audit** | 🤖 Automation | During outages, speed is everything. Automation must be 100% reliable. | Every morning, verify that the automated "purge" of malicious emails is functioning correctly. |

---

## 🔄 Daily Operational Workflow
This flowchart illustrates the transition from high-level threat intelligence to technical execution.

```mermaid
graph TD
    A[08:00 AM: Start Shift] --> B{Review Sector Intel}
    B -->|New IOCs Found| C[Retro-Hunt 30-Day Logs]
    B -->|No New IOCs| D[Execute Daily KQL Hunting Lab]
    C --> E[Verify SOAR Automation Health]
    D --> E
    E --> F{Anomalies Detected?}
    F -->|Yes| G[Escalate to Incident Response]
    F -->|No| H[Queue Monitoring & Tuning]








