# Case 001 — Cerber Ransomware Infection Analysis

## Overview

An independent network forensic investigation of a suspected Cerber ransomware infection using a publicly available PCAP dataset. The investigation focuses on identifying the affected endpoint, reconstructing the infection chain, analyzing suspicious network communications and extracting Indicators of Compromise (IOCs).

## Case Details

| Parameter | Details |
|---|---|
| Case ID | 001 |
| Dataset | Thanks, Brian |
| Incident date | 27 January 2017 |
| Capture duration | 6 minutes 43 seconds |
| Total packets | 6,033 |
| Primary tool | Wireshark |
| Malware family | Cerber Ransomware |
| Suspected exploit kit | RIG |
| Infection vector | Drive-by download |
| Severity | High |
| Disposition | Escalate |
| Status | Completed |

## Investigation Scope

- Capture overview and protocol hierarchy analysis
- IPv4, TCP, UDP and Ethernet endpoint analysis
- Network conversation analysis
- HTTP traffic investigation
- Suspicious UDP payload analysis
- Hidden iframe and malicious JavaScript identification
- Browser fingerprinting analysis
- Suspected malware payload identification
- Suspected command-and-control communication
- Bitcoin-related communication analysis
- Ransomware identification
- Infection chain reconstruction
- IOC extraction and SHA-256 hashing
- Incident timeline reconstruction
- SOC incident classification

## Key Findings

| Parameter | Finding |
|---|---|
| Affected hostname | STEWIE-PC |
| Affected IP address | 172.16.4.193 |
| MAC address | 5c:26:0a:02:a8:e4 |
| Initial infection traffic | Approximately 22:54 UTC |
| First suspected payload delivery | Approximately 22:55 UTC |
| Compromised website | www.homeimprovement[.]com |
| Suspected payload downloads | 3 |
| Unique payload hashes | 2 |
| Suspicious UDP packets | 1,152 |
| UDP destination port | 6892 |
| UDP destination addresses | 576 |

## Investigation Report

[View Full Investigation Report (PDF)](Cerber_Ransomware_InvestigationReport.pdf)

The report contains detailed investigation methodology, Wireshark filters, evidence screenshots, findings, infection chain reconstruction, Indicators of Compromise, incident timeline and recommended incident response actions.

## Tools Used

- Wireshark
- Linux
- SHA-256 hashing utilities

## Skills Demonstrated

- Network traffic analysis
- Packet inspection
- Network forensics
- Malware traffic analysis
- Evidence correlation
- IOC extraction
- Incident timeline reconstruction
- SOC incident triage
- Technical documentation

## Dataset Source

[Malware-Traffic-Analysis.net — January 28, 2017](https://www.malware-traffic-analysis.net/2017/01/28/index.html)

## Investigation Limitations

- The investigation was limited to network-level evidence.
- Endpoint logs and memory dumps were unavailable.
- Detailed DNS query-response analysis was not performed.
- Binary payloads were not executed or reverse-engineered.
- Individual packet-to-file hash associations require confirmation.
- Actual file encryption and malware execution were not independently confirmed.
- Definitive exploit kit attribution was not independently established.

The original report preserves the findings obtained during the independent investigation, before reviewing the official exercise solution.

## Disclaimer

This investigation was conducted for educational and defensive cybersecurity purposes using a publicly available training dataset. No live malicious infrastructure was contacted during the investigation.

## Author

**Ayaan Kazi**

B.Tech Computer Science and Engineering (Cybersecurity)

---

[Back to Main Project](../../README.md)
