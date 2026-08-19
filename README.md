# Enterprise-SOAR-Incident-Response-Automation
End-to-end cloud-native SOAR pipeline integrating Shuffle, AbuseIPDB Threat Intel, Slack Webhooks, and Human-in-the-Loop containment.
# Enterprise SOAR Automation: Automated Threat Intelligence Enrichment & Incident Containment Pipeline

[![Security: SOAR](https://img.shields.io/badge/Security-SOAR%20Automation-blue.svg)](#)
[![Threat-Intel: AbuseIPDB](https://img.shields.io/badge/Threat--Intel-AbuseIPDB%20API-orange.svg)](#)
[![Alerting: Slack](https://img.shields.io/badge/Alerting-Slack%20Webhooks-4A154B.svg)](#)
[![Governance: HITL](https://img.shields.io/badge/Governance-Human--in--the--Loop-green.svg)](#)

---

##  Executive Summary

Modern Security Operations Centers (SOCs) struggle with high alert volumes, alert fatigue, and delayed Mean Time to Respond (MTTR) when triaging high-volume endpoint and network telemetry manually. 

This project implements an end-to-end cloud-native **Security Orchestration, Automation, and Response (SOAR)** pipeline using **Shuffle**, **AbuseIPDB Threat Intelligence APIs**, **Slack Webhooks**, and automated **Containment Playbooks**. The automated workflow ingests suspicious Command and Control (C2) telemetry, performs real-time IP reputation scoring, dispatches enriched incident cards to SOC analysts, triggers Human-in-the-Loop (HITL) email authorization, and executes automated host network isolation and perimeter firewall blocking in under **10 seconds**.

---

##  Architecture & Pipeline Overview

The end-to-end pipeline connects data ingestion, threat enrichment, communication channels, analyst governance, and remediation into a unified automated workflow.

![SOAR Workflow Architecture](screenshots/01_soar_workflow_architecture.png)
<img width="1869" height="1036" alt="01_soar_workflow_architecture png" src="https://github.com/user-attachments/assets/1e816a22-c392-4d26-88e6-55127041c205" />


---

##  Technology Stack

| Category | Tool / Technology | Role in Pipeline |
|---|---|---|
| **SOAR Platform** | Shuffle (Cloud-Native) | Workflow orchestration, JSON parsing, and automation execution |
| **Threat Intelligence** | AbuseIPDB REST API (v2) | Real-time IP reputation checks, geolocation, and threat scoring |
| **ChatOps / Alerting** | Slack Webhook API | Real-time incident card delivery in `#soc-incident-alerts` |
| **Governance & Approval** | SMTP / Cloud Email Relay | Out-of-band Human-in-the-Loop (HITL) authorization mechanism |
| **Target Infrastructure** | Windows Endpoint (`WIN-CLIENT11`) | Endpoint telemetry source simulating outbound C2 activity |

---

##  Incident Response Lifecycle & Playbook Phases

### Phase 1: Ingestion & Endpoint Telemetry
The pipeline triggers automatically upon receiving security telemetry from an internal Windows endpoint exhibiting unauthorized command-line executions to external IP addresses.

![Endpoint Telemetry Ingestion](screenshots/02_webhook_telemetry_payload.png)
<img width="517" height="627" alt="02_webhook_telemetry_payload png" src="https://github.com/user-attachments/assets/6d9b19c9-1211-4c62-8eb2-8e0f54e0b874" />


```json
{
  "SourceIP": "192.168.10.15",
  "DestinationIP": "118.25.6.39",
  "user": "SOC-LAB\\testuser",
  "Threat": "Suspicious Outbound C2 Traffic",
  "host": "WIN-CLIENT11",
  "DestinationPort": "443",
  "Image": "C:\\Windows\\System32\\cmd.exe",
  "event_time": "2026-08-19 14:55:15"
}
```

---

### Phase 2: Automated Threat Intelligence Enrichment
The destination IP (`118.25.6.39`) is dynamically parsed and submitted to the AbuseIPDB v2 API endpoint. The playbook evaluates the returned threat confidence score to determine if malicious thresholds are met.

![Threat Intelligence Enrichment Output](screenshots/03_threat_intel_abuseipdb.png)
<img width="488" height="894" alt="03_threat_intel_abuseipdb png" src="https://github.com/user-attachments/assets/05abb2af-e974-42bf-b677-dac886972ea2" />


* **Evaluated Indicator:** `118.25.6.39`
* **Abuse Confidence Score:** `100%` (Confirmed Malicious)
* **ISP / Domain:** `Tencent Cloud Computing` / `tencentcloud.com`
* **Country:** `CN`
* **Threat Classification:** Active Command & Control (C2) node

---

### Phase 3: Real-Time SOC Alerting & ChatOps
Rather than forcing analysts to manually check multiple portals, the workflow formats all enriched telemetry into a single actionable incident card and posts it directly to the `#soc-incident-alerts` Slack channel.

![Slack SOC Alert](screenshots/04_slack_soc_incident_alert.png)
<img width="1866" height="1021" alt="slack_soc_incident_alert png" src="https://github.com/user-attachments/assets/27a73f66-b7a5-4158-89d8-1e802b951b7a" />


---

### Phase 4: Human-in-the-Loop (HITL) Authorization
To prevent disruption of critical enterprise assets caused by automated false positives, destructive remediation is gated behind a Human-in-the-Loop (HITL) authorization step. An alert email is automatically dispatched to the SOC analyst's inbox.

![Analyst Approval Email](screenshots/05_analyst_approval_email.png)
<img width="1857" height="914" alt="analyst_approval_email png" src="https://github.com/user-attachments/assets/e734ac73-b393-496d-bf1a-b900ac83ae46" />


---

### Phase 5: Automated Containment & Remediation
Following authorization, the playbook executes remediation tasks:
1. **Host Isolation:** Disables network adapters on host `WIN-CLIENT11` to prevent lateral movement.
2. **Perimeter Blocking:** Generates dynamic firewall rules to block inbound and outbound communication with `118.25.6.39`.

![Automated Containment Execution](screenshots/06_automated_containment_action.png)
<img width="468" height="329" alt="06_automated_containment_action png" src="https://github.com/user-attachments/assets/2f1bacdc-3408-46ef-ab16-fd188c2dc60f" />


```json
{
  "action": "isolate_endpoint",
  "target_host": "WIN-CLIENT11",
  "firewall_rule": "BLOCK IN/OUT 118.25.6.39",
  "status": "COMPLETED_CONTAINMENT"
}
```

---

### Phase 6: Workflow Execution Audit & Verification
Every execution run is audited, timestamped, and stored in the SOAR execution history for compliance and post-incident reviews.

![Workflow Execution History](screenshots/07_workflow_execution_history.png)
<img width="489" height="907" alt="07_workflow_execution_history png" src="https://github.com/user-attachments/assets/4c1aa2cb-c5fb-4401-9346-c6e9a3dadddf" />


---

##  Measurable SOC Impact

* **MTTR Reduction:** Reduced Mean Time to Respond from **~20-30 minutes** of manual analysis down to **under 10 seconds**.
* **Triage Efficiency:** Eliminated repetitive API lookups by automating threat scoring prior to analyst notification.
* **Operational Safety:** Maintained operational integrity through Human-in-the-Loop gating on destructive containment actions.

---

##

* **GitHub:** [https://github.com/razzchy77](https://github.com/razzchy77)
