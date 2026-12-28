
---

#### Repository 2: `soc-lab-inc-2026-002/README.md`

```markdown
# INC-2026-002: Multi-Source SIEM Threat Hunting, Detection Alerting & SOC Dashboard

**Role:** SOC Analyst / Detection Engineer  
**Environment:** Splunk Cloud (`soc_lab` index), Web Server (`web-srv-01`), Edge Firewall (`fw-edge-01`), Linux Host (`soc-ubuntu-target`)  
**MITRE ATT&CK:** `T1083` (File and Directory Discovery), `T1190` (Exploit Public-Facing Application), `T1110` (Brute Force), `T1041` (Exfiltration Over C2 Channel)  
**Verdict:** True Positive — Web Reconnaissance, SQL Injection Exploitation & Outbound Data Exfiltration

---

## 1. Executive Summary

Using Splunk Cloud (`soc_lab` index), multi-source telemetry across Apache web access logs (`access_combined`), perimeter firewall logs (`syslog`), and Linux authentication logs (`linux_secure`) was correlated to reconstruct a four-stage intrusion originating from external IP **`185.220.101.42`**.

Threat hunting queries uncovered automated directory enumeration (`Nikto/2.1.6`), successful SQL injection exploitation (`sqlmap/1.7`) returning `18,420` bytes of user database records (`HTTP 200`), blocked lateral port probes (`3306`/`22`), and **`528.88 MB` (`554,570,000` bytes)** of unauthorized outbound data exfiltration from internal web server **`10.0.2.15`** over TCP port `8443`. Following the investigation, a scheduled High-severity detection alert and a 4-panel SOC monitoring dashboard were deployed.

---

## 2. Reconstructed Attack Kill Chain

| Stage | Time (UTC) | Source → Destination | Telemetry & Technical Findings | MITRE ATT&CK |
| :--- | :--- | :--- | :--- | :--- |
| **1. Web Recon** | `16:15:02 – 16:16:40` | `185.220.101.42` → `web-srv-01` | `Nikto/2.1.6` directory brute-forcing (`/admin`, `/phpmyadmin/`, `/.env`, `/backup.sql.gz`, `/config.php.bak`) returning `404`/`403`. | `T1083` |
| **2. Exploitation** | `16:17:28` | `185.220.101.42` → `web-srv-01` | `sqlmap/1.7` executed `GET /api/users?id=1 UNION SELECT username,password,email FROM users--` (`HTTP 200`, `18,420` bytes). | `T1190` |
| **3. Port Probing** | `16:19:05 – 16:21:10` | `185.220.101.42` → `fw-edge-01` | Blocked firewall probes targeting MySQL (`3306`) and SSH (`22`) alongside SSH brute-force telemetry on `soc-ubuntu-target`. | `T1110` |
| **4. Exfiltration** | `16:24:15 – 16:28:40` | `10.0.2.15` → `185.220.101.42` | 3 allowed outbound TCP transfers (`dst_port=8443`, `rule=outbound-https`) totaling **`528.88 MB`**. | `T1041` |

---

## 3. Detection Engineering & Visualization

* **Scheduled Detection Rule:** Configured `SOC-HIGH: Outbound Data Exfiltration (>100 MB)` to evaluate outbound `action=ALLOW` firewall byte volume hourly (`total_mb_out > 100`) and trigger a **High** severity ticket in Splunk's `Triggered Alerts` queue.
* **4-Panel SOC Dashboard:** Built `INC-2026-002: Multi-Source Threat Hunting SOC Dashboard` tracking HTTP status code distribution, top web request sources, outbound transfer volume by destination IP (MB), and the correlated multi-stage attack timeline.

### Visual Evidence
* **Multi-Source Log Ingestion (`soc_lab`):**  
  ![Splunk Multi-Source Ingestion](screenshots/01-splunk-multi-source-ingestion.png)
* **URL-Decoded SQL Injection Threat Hunt:**  
  ![Web SQLi Decoded Hunt](screenshots/02-web-sqli-decoded-hunt.png)
* **Firewall Outbound Exfiltration Hunt (`528.88 MB`):**  
  ![Firewall Exfiltration Hunt](screenshots/03-firewall-exfiltration-hunt.png)
* **Cross-Source Correlated Attack Timeline:**  
  ![Correlated Attack Timeline](screenshots/04-correlated-attack-timeline.png)
* **Automated High-Severity Detection Alert:**  
  ![Splunk Detection Alert](screenshots/05-splunk-detection-alert.png)
* **4-Panel SOC Monitoring Dashboard:**  
  ![Splunk SOC Dashboard](screenshots/06-splunk-soc-dashboard.png)

---

## 4. Repository Structure & Evidence Integrity

```text
soc-lab-inc-2026-002/
├── logs/
│   ├── firewall.log
│   └── web_access.log
├── evidence/
│   └── 01-spl-threat-hunting-queries.txt
    └── 02-correlated-attack-timeline.csv
├── screenshots/
│   ├── 01-splunk-multi-source-ingestion.png
│   ├── 02-web-sqli-decoded-hunt.png
│   ├── 03-firewall-exfiltration-hunt.png
│   ├── 04-correlated-attack-timeline.png
│   ├── 05-splunk-detection-alert.png
│   └── 06-splunk-soc-dashboard.png
└── SHA256SUMS.txt
