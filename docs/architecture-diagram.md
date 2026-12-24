# Enterprise SOAR Pipeline Architecture

This diagram illustrates the end-to-end automated threat intelligence enrichment, alerting, Human-in-the-Loop (HITL) governance, and simulated containment flow implemented in **Shuffle SOAR**.

```mermaid
flowchart TD
    A[Windows Endpoint Telemetry<br/>WIN-CLIENT11 / cmd.exe] -->|Suspicious Outbound C2 JSON| B[Shuffle Webhook Ingestion]
    B --> C[Parse IOC: Destination IP<br/>e.g., 118.25.6.39]
    C --> D[AbuseIPDB v2 API<br/>Reputation & Confidence Check]
    D --> E{Abuse Confidence Score<br/>>= 75%?}
    
    E -->|Yes - High Risk| F[Slack Alert Card<br/>#soc-incident-alerts]
    E -->|No - Low Risk / 0%| G[Log & Analyst Review<br/>False-Positive Closure]
    
    F --> H[Email HITL Approval<br/>Out-of-Band SOC Authorization]
    H -->|Approved| I[Simulated Containment<br/>Lab Mode: isolate_endpoint & firewall_rule]
    H -->|Rejected| G
    
    I --> J[Workflow Execution Audit Log<br/>Timestamped Compliance Record]
    G --> J
```

## Key Architectural Decisions
* **Out-of-Band HITL Approval:** Destructive actions (host isolation, perimeter IP blocking) require explicit human email authorization to avoid disrupting critical systems on false positives.
* **Separation of Lab vs. Production:** Phase 5 (`Shuffle Tools`) simulates EDR/Firewall API responses cleanly in a lab environment; in production, it swaps directly for **Wazuh Active Response**, **CrowdStrike Falcon**, or **Palo Alto PAN-OS** APIs.
* **Secrets Hygiene:** All API keys, webhook URLs, and SMTP credentials are documented as placeholders in `config/.env.example` and never committed to source control.
