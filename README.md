# soc-threat-intel-enrichment-wazuh
Built a Wazuh SIEM integration that enriches alerts with AbuseIPDB IP reputation (score, geo, ISP) via Python, enabling SOC prioritization and response decisions.

# Wazuh AbuseIPDB Threat Intelligence Enrichment

# Project Overview

This project implements a **custom threat intelligence enrichment pipeline** for a SOC environment using **Wazuh SIEM** and **AbuseIPDB**. The integration automatically enriches Wazuh security alerts with IP reputation data (abuse confidence score, geolocation, ISP, and report count), enabling SOC analysts to **prioritize alerts, reduce false positives, and make faster escalation or blocking decisions**. The solution is implemented using a **Python-based integration script** with SOC-grade error handling and is suitable for real-world blue team operations.

---

## 🧠 Architecture & Workflow



---

# Requirements

- **Operating System:** Linux (Ubuntu / CentOS / Kali)
- **SIEM:** Wazuh Manager
- **Python:** Python 3.x
- **Python Library:** `requests`
- **Threat Intel Source:** AbuseIPDB API

wazuh-abuseipdb-enrichment/
├─ src/
│  └─ abuseipdb.py
├─ wazuh/
│  ├─ integration.conf
│  └─ local_rules.xml
├─ docs/
│  ├─ ITSOLERA-Report.md
│  └─ screenshots/
├─ sample-data/
│  ├─ test_alert.json
│  └─ sample_enriched_alert.json
└─ README.md

```bash
pip3 install requests
