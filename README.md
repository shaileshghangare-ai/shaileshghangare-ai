![Shailesh Ghangare | SOC Analyst L1 and Blue Team Labs](soc-banner.png)

**Aspiring SOC Analyst L1** · Nagpur, India · Open to entry-level security roles and internships

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/shailesh-ghangare-8a021234a/) [![Email me](https://img.shields.io/badge/Email%20me-03666C?style=for-the-badge)](https://mail.google.com/mail/?view=cm&fs=1&to=shaileshghangare@gmail.com)

[Network monitor demo report](https://github.com/shaileshghangare-ai/Network-Intrusion-Detection-System/blob/main/docs/demo-report.pdf) · [File activity lab report](https://github.com/shaileshghangare-ai/Ransomware-Detection-System/blob/main/docs/sample-report.pdf)

I build Python tools to investigate security alerts on Windows and Linux. I use logs and packet data to decide which alerts need a closer look.

![Wazuh SIEM](https://img.shields.io/badge/Wazuh%20SIEM-075985?style=flat-square) ![Wireshark](https://img.shields.io/badge/Wireshark-075985?style=flat-square) ![Python](https://img.shields.io/badge/Python-164E63?style=flat-square) ![PowerShell](https://img.shields.io/badge/PowerShell-164E63?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-1E3A5F?style=flat-square) ![Git](https://img.shields.io/badge/Git-1E3A5F?style=flat-square)

## Featured investigations

| Project | What I investigated | Results |
| --- | --- | --- |
| [Windows SOC lab](https://github.com/shaileshghangare-ai/SOC-Analyst-Lab) | Used PowerShell and Python to match successful logons with special privileges by Logon ID. | Reviewed **1,000 security events** and correlated all **11 privilege events** with logons. |
| [Wazuh SIEM lab](https://github.com/shaileshghangare-ai/Wazuh-SIEM-Lab) | Built a Streamlit dashboard to filter alerts by severity, map activity to MITRE ATT&CK and verify evidence with SHA-256. | Investigated **11 alerts** across SSH authentication, file changes, sudo activity and a custom rule. |
| [Network intrusion detection](https://github.com/shaileshghangare-ai/Network-Intrusion-Detection-System) | Built a passive TCP monitor with Scapy, alert review states and IP masking for PDF and CSV exports. | Tested IPv4 and IPv6 capture on Windows. **20 automated tests passed** for [v0.2.0](https://github.com/shaileshghangare-ai/Network-Intrusion-Detection-System/releases/tag/v0.2.0). |

### How I read an alert

In my [file activity lab](https://github.com/shaileshghangare-ai/Ransomware-Detection-System), editing 21 of 30 test files triggered a **HIGH** alert. Eight seconds later, the dashboard showed **REVIEW** with 14 changes. Both readings came from the same burst of edits as older events left the 10-second window. Adding the counts would have overstated the activity.

For a real investigation, I would check backup and sync schedules, then compare the timestamps with endpoint logs to identify the process responsible.

**Tools I use** · Wazuh, Wireshark, Python, PowerShell, Bash, Git and Streamlit on Windows, Ubuntu and Kali Linux.

## More projects

| Area | Lab work |
| --- | --- |
| AI security | [NEUROVAJRA](https://github.com/shaileshghangare-ai/NEUROVAJRA) · Built an offline scanner for prompt injection, sensitive data exposure and risky AI responses, with optional local Ollama integration. |
| Email security | [Phishing analysis](https://github.com/shaileshghangare-ai/Phishing-Analysis-Lab) · Inspected SPF, DKIM and DMARC results and compared sender and reply-to domains in synthetic emails. |
| Digital forensics | [Evidence investigation](https://github.com/shaileshghangare-ai/Digital-Forensics-Lab) · Verified evidence hashes, built timelines and recovered a deleted file from a FAT16 image. |
| Malware analysis | [Static analysis](https://github.com/shaileshghangare-ai/Malware-Analysis-Lab) · Examined a benign training sample in an isolated Kali Linux VM. |
| Vulnerability assessment | [Nessus](https://github.com/shaileshghangare-ai/Nessus-Based-Vulnerability-Assessment-and-Security-Analysis) · [Nmap](https://github.com/shaileshghangare-ai/Network-Scanning-Using---Nmap) · [DVWA and Burp Suite](https://github.com/shaileshghangare-ai/Web-Application-Pentesting) |
| AWS security | [IAM access](https://github.com/shaileshghangare-ai/AWS-Create-Group-and-user) · [Root account MFA](https://github.com/shaileshghangare-ai/AWS-IAM-Root-User-Multi-Factor-Authentication-MFA) · [S3 permissions](https://github.com/shaileshghangare-ai/AWS-S3-Bucket) · [CloudWatch](https://github.com/shaileshghangare-ai/AWS-cloudwatch) |

I conduct security testing in authorized lab environments.
