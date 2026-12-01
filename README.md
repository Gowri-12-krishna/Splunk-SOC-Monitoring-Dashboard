# Splunk-Based SOC Authentication Monitoring Dashboard

A hands-on Security Information and Event Management (SIEM) project using **Splunk Enterprise** to monitor authentication activity, investigate failed login attempts, identify suspicious source IPs, and visualise security events through a SOC monitoring dashboard.

## Project Overview

This project demonstrates a basic SOC monitoring workflow using a simulated authentication log dataset. The logs were ingested into Splunk, analysed using Search Processing Language (SPL), and presented through a multi-panel monitoring dashboard.

**Platform:** Splunk Enterprise 10.6.1.1  
**Dataset:** `soc_authentication_lab_logs.csv`  
**Total Events:** 96  
**Project Type:** Simulated SOC / SIEM Monitoring Lab

## Project Objectives

- Ingest authentication logs into Splunk.
- Analyse successful and failed login attempts.
- Identify suspicious source IP addresses and targeted accounts.
- Investigate authentication failure reasons.
- Detect unusual login activity over time.
- Correlate failed and successful logins.
- Build a multi-panel SOC monitoring dashboard.

## Tools and Technologies

- Splunk Enterprise 10.6.1.1
- Search Processing Language (SPL)
- CSV authentication log dataset
- Authentication log analysis
- Dashboard visualisation
- MITRE ATT&CK mapping

## Dashboard Overview

The dashboard, titled **SOC Authentication Monitoring Dashboard**, contains seven panels:

1. Total Authentication Events
2. Failed Logins
3. Successful Logins
4. Authentication Activity Over Time
5. Top Failed Login Source IPs
6. Authentication Failure Reasons
7. Top Targeted User Accounts

### Dashboard Screenshots

**Figure 1 – Dashboard Upper Section**

![Figure 1 - Dashboard Upper Section](Screenshots/Figure-1-Dashboard-Upper-Section.png)

**Figure 2 – Dashboard Lower Section**

![Figure 2 - Dashboard Lower Section](Screenshots/Figure-2-Dashboard-Lower-Section.png)

## Investigation and Analysis

The authentication dataset contained 96 events.

| Metric | Result |
|---|---:|
| Total authentication events | 96 |
| Failed logins | 72 |
| Successful logins | 24 |
| Failure percentage | 75% |

### Key Findings

- **Suspicious source IP:** `198.51.100.23` generated 45 failed login attempts, representing 62.5% of all failures.
- **Password spraying pattern:** The source targeted 10 different accounts.
- **Privileged account activity:** The same source had 15 failed and 9 successful login events involving the `administrator` account.
- **Peak activity:** 33 failed login attempts occurred between 09:05 and 09:10.
- **Most common failure reason:** `wrong_password`, accounting for 51 of 72 failures.

### Investigation Screenshots

**Figure 3 – Five-Minute Authentication Activity**

![Figure 3 - Five Minute Activity](Screenshots/Figure-3-Five-Minute-Activity.png)

**Figure 4 – Failed Attempts by Source IP and Username**

![Figure 4 - Source IP Account Analysis](Screenshots/Figure-4-Source-IP-Account-Analysis.png)

**Figure 5 – Failure and Success Correlation**

![Figure 5 - Failure Success Correlation](Screenshots/Figure-5-Failure-Success-Correlation.png)

## MITRE ATT&CK Mapping

| Technique | Description |
|---|---|
| T1110.003 | Brute Force: Password Spraying |
| T1110.001 | Brute Force: Password Guessing |
| T1078 | Valid Accounts (possible; event ordering requires confirmation) |

## Project Structure

```text
Splunk-SOC-Monitoring-Dashboard/
│
├── README.md
│
├── Screenshots/
│   ├── README.md
│   ├── Figure-1-Dashboard-Upper-Section.png
│   ├── Figure-2-Dashboard-Lower-Section.png
│   ├── Figure-3-Five-Minute-Activity.png
│   ├── Figure-4-Source-IP-Account-Analysis.png
│   └── Figure-5-Failure-Success-Correlation.png
│
├── Reports/
│   └── Splunk_SOC_Authentication_Monitoring_Report_v2.pdf
│
└── Dataset/
    └── soc_authentication_lab_logs.csv
```

## Skills Demonstrated

- Splunk Enterprise
- SPL query writing
- CSV log ingestion
- Authentication log analysis
- Failed-login investigation
- Source IP and account analysis
- Failure/success correlation
- Time-series analysis
- SOC dashboard development
- MITRE ATT&CK mapping
- Security reporting

## Limitations

This project uses a simulated dataset and is intended for educational purposes. It does not represent a live enterprise security environment.

The failure/success correlation identifies source-account pairs with both event types but does not independently establish their chronological order. Therefore, the administrator activity is treated as a potential compromise indicator, not a confirmed incident.

The brute-force and password-spraying alert searches documented in the report are proposed next steps, not completed alert implementations.

## Project Report

For the complete methodology, SPL queries, investigation results, dashboard implementation, and recommendations, refer to:

[View the Project Report](Reports/Splunk_SOC_Authentication_Monitoring_Report_v2.pdf)

---

**Author:** Gowri Krishna B M  
**Project:** Splunk-Based SOC Authentication Monitoring Dashboard  
**Date:** November 2026
