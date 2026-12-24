# Incident Response Report: IR-2026-001

| Field | Details |
| :--- | :--- |
| **Incident ID** | `IR-2026-001` |
| **Alert Reference** | `ALT-2026-001` (`sample-logs/c2-outbound-alert.json`) |
| **Severity** | High (Simulated True Positive — Containment Tested) |
| **Affected Host** | `WIN-CLIENT11` (`192.168.10.15`) |
| **User Account** | `SOC-LAB\testuser` |
| **Status** | Closed — Contained (Lab Simulation) |
| **Event Timestamp** | `2026-08-19 14:55:15` |
| **Playbook Duration** | Under 10 seconds (enrichment + alerting) |

---

## 1. Executive Summary
On August 19, 2026, endpoint telemetry from `WIN-CLIENT11` triggered an automated alert for suspicious outbound Command and Control (C2) traffic initiated by `C:\Windows\System32\cmd.exe` toward external IP `118.25.6.39` over port `443`. The Shuffle SOAR pipeline ingested the webhook payload, enriched the destination IP via AbuseIPDB v2, dispatched an actionable incident card to `#soc-incident-alerts`, and routed an out-of-band Human-in-the-Loop (HITL) approval email prior to executing simulated containment.

## 2. Indicators of Compromise (IOCs)
* **Source IP:** `192.168.10.15` (`WIN-CLIENT11`)
* **Destination IP:** `118.25.6.39` (`Tencent Cloud Computing / tencentcloud.com`, CN)
* **Destination Port:** `443` (HTTPS)
* **Process / Image:** `C:\Windows\System32\cmd.exe`
* **MITRE ATT&CK Mapping:** `T1071.001` — Application Layer Protocol (Web/HTTPS)

## 3. Timeline of Events
* **`14:55:15`** — Endpoint telemetry generated on `WIN-CLIENT11` showing outbound port `443` connection from `cmd.exe` to `118.25.6.39`.
* **`16:36:46`** — Shuffle webhook ingested JSON payload and initiated automated enrichment (`Parent Execution`).
* **`16:36:46`** — AbuseIPDB v2 API queried for `118.25.6.39` (live query returned `0%` confidence / `0` reports; simulated high-risk threshold override applied to validate the `>= 75%` alert & containment branch).
* **`16:36:47`** — Enriched alert card posted to Slack (`#soc-incident-alerts`) and HITL approval email sent to SOC lead.
* **Post-Approval** — Simulated containment executed (`isolate_endpoint` on `WIN-CLIENT11` and `BLOCK IN/OUT 118.25.6.39` firewall rule logged).

## 4. Containment & Remediation Actions (Lab Mode)
* **Host Isolation (Simulated):** Marked network adapters disabled on `WIN-CLIENT11` to prevent lateral movement.
* **Perimeter Block (Simulated):** Generated firewall rule payload `BLOCK IN/OUT 118.25.6.39`.
* **Production Note:** In an enterprise environment, these actions invoke authenticated APIs on an EDR platform (e.g., Wazuh Active Response, CrowdStrike Falcon, Microsoft Defender) and perimeter firewall (e.g., Palo Alto PAN-OS, Fortinet FortiGate).

## 5. Lessons Learned
* Automated API enrichment eliminates repetitive manual lookups during Tier-1 triage.
* Out-of-band email approval ensures destructive actions (host isolation) require explicit analyst verification.
