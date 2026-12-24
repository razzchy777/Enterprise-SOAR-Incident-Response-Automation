# Incident Response Report: IR-2026-002

| Field | Details |
| :--- | :--- |
| **Incident ID** | `IR-2026-002` |
| **Trigger** | Outbound Connection Review — Low-Risk Threat Intel Verdict |
| **Severity** | Low (False Positive / Benign Cloud IP) |
| **Affected Host** | `WIN-CLIENT11` (`192.168.10.15`) |
| **Status** | Closed — No Containment Required |
| **Evaluated IP** | `118.25.6.39` (Live AbuseIPDB v2 Query) |

---

## 1. Executive Summary
This report documents the **Human-in-the-Loop (HITL) safeguard** when live threat intelligence indicates no active abuse. During live querying against the AbuseIPDB v2 API, `118.25.6.39` returned an `abuseConfidenceScore` of `0%` with `0` total reports. Because the score fell below the configured `75%` threshold (`ABUSEIPDB_CONFIDENCE_THRESHOLD=75`), the playbook routed the event to analyst review rather than triggering automated host isolation.

## 2. Threat Intelligence Findings
* **Indicator:** `118.25.6.39`
* **ISP / Domain:** `Tencent Cloud Computing (Beijing) Co., Ltd` / `tencentcloud.com`
* **Usage Type:** Data Center / Web Hosting / Transit
* **Abuse Confidence Score:** `0%`
* **Total Reports:** `0`
* **Tor Exit Node:** `false`

## 3. Analyst Disposition
* **Decision:** Rejected automated containment; closed as **False Positive / Low-Risk Review**.
* **Rationale:** Isolating a corporate endpoint solely on an outbound port `443` connection to a cloud-hosting IP with zero abuse history would cause unnecessary business disruption.

## 4. Value of HITL Governance
* Demonstrates why enterprise SOAR playbooks pair automated enrichment with **conditional thresholds** and **human approval gates**.
* Preserves full auditability of closed low-risk events in Shuffle's execution history without creating alert-induced outages.
