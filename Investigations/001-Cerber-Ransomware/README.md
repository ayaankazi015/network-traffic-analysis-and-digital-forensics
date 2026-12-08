# Case 001 — Cerber Ransomware Infection Analysis

## Overview

An independent network forensic investigation of a suspected Cerber ransomware infection using a publicly available PCAP dataset.

## Case Details

| Parameter | Details |
|---|---|
| Case ID | 001 |
| Dataset | Thanks, Brian |
| Incident date | 27 January 2017 |
| Total packets | 6,033 |
| Primary tool | Wireshark |
| Malware family | Cerber Ransomware |
| Suspected exploit kit | RIG |
| Severity | High |
| Disposition | Escalate |

## Investigation Scope

- Protocol, endpoint and conversation analysis
- Suspicious HTTP and UDP communication
- Malware infection chain reconstruction
- Ransomware identification
- IOC extraction and SHA-256 hashing
- Incident timeline reconstruction
- SOC incident classification

## Investigation Report

[View Full Investigation Report](Cerber_Ransomware_InvestigationReport.pdf)

## Dataset Source

[Malware-Traffic-Analysis.net — January 28, 2017](https://www.malware-traffic-analysis.net/2017/01/28/index.html)

## Limitations

This investigation was conducted independently using network-level evidence. Malware execution, actual file encryption and definitive exploit kit attribution were not independently confirmed.
