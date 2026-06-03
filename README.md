# SYSMON TELEMETRY ANALYSIS & THREAT HUNTING

## Objective

The purpose of this project was to deploy Sysmon within a Windows environment and collect detailed endpoint telemetry for security monitoring. The project focused on generating and analyzing Windows event logs, identifying process creation activities, network connections, and persistence mechanisms using Splunk SIEM.

Through this exercise, I gained hands-on experience in endpoint visibility, log analysis, threat hunting, and security event investigation.

---

## Skills Learned

* Windows Endpoint Monitoring
* Sysmon Configuration & Deployment
* Log Collection and Normalization
* Threat Hunting Methodology
* Security Event Investigation
* Process Creation Analysis
* Network Connection Monitoring
* Splunk Search Processing Language (SPL)
* Incident Documentation & Reporting

---

## Tools Used

* Windows 10 Pro
* Sysmon
* Splunk Enterprise
* Active Directory Lab
* VirtualBox
* PowerShell
* Windows Event Viewer

---

## Lab Environment

| System              | Role                          |
| ------------------- | ----------------------------- |
| Windows Server 2019 | Domain Controller             |
| Windows 10 Pro      | Monitored Endpoint            |
| Splunk Server       | SIEM Platform                 |
| Sysmon              | Endpoint Telemetry Collection |

---

# Investigation Steps

## Step 1 – Sysmon Installation

Sysmon was installed on the Windows endpoint using a custom configuration file to collect detailed telemetry including process creation, network connections, file creation, and registry modifications.

<img width="391" height="62" alt="sysmon is runing" src="https://github.com/user-attachments/assets/ea0992d4-8da7-4306-bfa8-4294d3c35839" />


---

## Step 2 – Verification of Sysmon Events

The Sysmon Operational Event Log was verified to ensure telemetry was being generated correctly.

<img width="590" height="340" alt="on even viewer" src="https://github.com/user-attachments/assets/57cac554-f393-4dba-bd2d-8fe0f763eac7" />

---

## Step 3 – Splunk Log Ingestion

Sysmon logs were forwarded to Splunk using Universal Forwarder and indexed successfully.

<img width="1920" height="891" alt="1 aad" src="https://github.com/user-attachments/assets/4b9a644a-3d5c-4166-9f65-35bb1eb2a53d" />

---

## Step 4 – Process Creation Analysis

Event ID 1 was analyzed to monitor process execution activity across the endpoint.

```spl
index=sysmon EventCode=1
```

<img width="1920" height="891" alt="3 aad" src="https://github.com/user-attachments/assets/e7392c23-567c-436f-975e-19092ea5e135" />

---

## Step 5 – Network Connection Monitoring

Event ID 3 was reviewed to identify outbound network communications initiated by processes.

```spl
index=sysmon EventCode=3
```

<img width="1920" height="891" alt="2 aad" src="https://github.com/user-attachments/assets/0a2db33d-a03a-4218-9942-85aae0e3b728" />

---

## Step 6 – Threat Hunting Activity

Suspicious command-line activity and process behavior were investigated using Sysmon telemetry.

```spl
index=sysmon EventCode=13

```

<img width="1920" height="891" alt="5 aad" src="https://github.com/user-attachments/assets/ea830f83-726b-4b4b-a9a8-397dd52cc6e1" />

---

## Findings

The project demonstrated the effectiveness of Sysmon in providing detailed endpoint visibility. Process creation events, network connections, and command-line activity significantly improved threat detection capabilities compared to standard Windows logs.

Key observations included:

* Detailed process execution visibility.
* Improved network monitoring capabilities.
* Enhanced threat hunting opportunities.
* Effective integration with Splunk SIEM.

---

## Conclusion

This project successfully implemented Sysmon telemetry collection and analysis within a Security Operations Center (SOC) lab environment. The collected telemetry enabled comprehensive endpoint monitoring and provided valuable data for threat detection, incident investigation, and proactive threat hunting activities.
