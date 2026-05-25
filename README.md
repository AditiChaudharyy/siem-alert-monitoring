# SIEM Alert Monitoring Lab

## Overview
SOC Analyst project - Linux auth log monitoring using Splunk Cloud SIEM.

## Tools Used
- Kali Linux (log generation)
- Splunk Cloud (SIEM)
- SPL (Splunk Processing Language)

## Attack Scenario Detected
Brute force attack with privilege escalation and backdoor creation.

## SPL Queries Written
- Brute force detection (>5 failed logins)
- Successful login monitoring
- New user creation alert
- Root shell access detection

## MITRE ATT&CK Techniques
- T1110: Brute Force
- T1136: Create Account
- T1548: Abuse Elevation Control
