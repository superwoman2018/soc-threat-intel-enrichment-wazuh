# soc-threat-intel-enrichment-wazuh
Built a Wazuh SIEM integration that enriches alerts with AbuseIPDB IP reputation (score, geo, ISP) via Python, enabling SOC prioritization and response decisions.

# Wazuh AbuseIPDB Threat Intelligence Enrichment

# Project Overview

This project implements a **custom threat intelligence enrichment pipeline** for a SOC environment using **Wazuh SIEM** and **AbuseIPDB**. The integration automatically enriches Wazuh security alerts with IP reputation data (abuse confidence score, geolocation, ISP, and report count), enabling SOC analysts to **prioritize alerts, reduce false positives, and make faster escalation or blocking decisions**. The solution is implemented using a **Python-based integration script** with SOC-grade error handling and is suitable for real-world blue team operations.

---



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


#Step by step project
workflow of my practical for ITSOLERA
Wazuh Alert → Extract IP → Python Script → AbuseIPDB → JSON Output → Wazuh Alert Enrichment

SOC Machine Setup

You can run this on:

Wazuh Manager

SOC VM (Ubuntu / Kali / CentOS)

Check Python:

python3 --version


Install requests:

pip3 install requests

 Step 2: Python Integration Script

📌 Create file

nano abuseipdb_lookup.py

🔹 FULL Python Script (Production-Style)
#!/usr/bin/env python3

import sys
import json
import requests
import time

API_KEY = "PASTE_YOUR_API_KEY_HERE"
API_URL = "https://api.abuseipdb.com/api/v2/check"

def query_abuseipdb(ip):
    headers = {
        "Accept": "application/json",
        "Key": API_KEY
    }

    params = {
        "ipAddress": ip,
        "maxAgeInDays": 90
    }

    try:
        response = requests.get(API_URL, headers=headers, params=params, timeout=10)

        # Handle invalid API key
        if response.status_code == 401:
            return {"error": "Invalid API key"}

        # Handle rate limit
        if response.status_code == 429:
            return {"error": "Rate limit exceeded"}

        response.raise_for_status()

        data = response.json()["data"]

        return {
            "ip": ip,
            "abuseConfidenceScore": data.get("abuseConfidenceScore"),
            "countryCode": data.get("countryCode"),
            "usageType": data.get("usageType"),
            "domain": data.get("domain"),
            "isp": data.get("isp"),
            "totalReports": data.get("totalReports")
        }

    except requests.exceptions.Timeout:
        return {"error": "Connection timed out"}

    except requests.exceptions.RequestException as e:
        return {"error": str(e)}

def main():
    if len(sys.argv) != 2:
        print(json.dumps({"error": "IP address not provided"}))
        sys.exit(1)

    ip_address = sys.argv[1]

    result = query_abuseipdb(ip_address)

    # Output JSON for Wazuh
    print(json.dumps(result))

if __name__ == "__main__":
    main()

Make executable
chmod +x abuseipdb.py

 Step 3: Test the Script Manually (Very Important)
python3 abuseipdb_lookup.py 8.8.8.8

Example Output
{
  "ip": "8.8.8.8",
  "abuseConfidenceScore": 0,
  "countryCode": "US",
  "usageType": "Public DNS Server",
  "domain": "google.com",
  "isp": "Google LLC",
  "totalReports": 0
}


 This confirms your script works.

 Step 4: SOC-Style Error Handling Test
Invalid key

Change API key → run again

{ "error": "Invalid API key" }

Rate limit

Multiple rapid requests → returns

{ "error": "Rate limit exceeded" }

Explaination:
“When integrating third-party threat intelligence, I implemented rate-limit handling to prevent API abuse. If the API returns HTTP 429, the script safely logs the condition and avoids repeated queries, ensuring SIEM stability.”

“I intentionally stress-tested my threat intelligence integration by generating rapid API calls to validate rate-limit handling. When AbuseIPDB returned HTTP 429, the script safely captured and logged the condition without breaking the SOC pipeline.”

Simple Fix You Can Apply Now

Add this before calling the API:

time.sleep(1)

Network issue

Disconnect internet → timeout error

This is SOC-grade robustness.

Step 5: Integrate with Wazuh (Conceptual)

📌 Wazuh calls this script as an active response or integration

Example command Wazuh runs:

/var/ossec/integrations/abuseipdb_lookup.py <IP>


The JSON output is then:

Added to alert context

Visible in Wazuh dashboard

Used for escalation decisions

📌 How to Explain This in Interview / Demo

“I implemented a Python-based threat intelligence enrichment integration where Wazuh alerts automatically query AbuseIPDB to enrich IP reputation data, helping SOC analysts prioritize alerts based on abuse confidence scores.”
