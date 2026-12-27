# Splunk 101
## 1 Lab information
- Platform: TryHackMe
- Room: Splunk 101
- Category: SIEM / Log Analysis
- Tool: Splunk Enterprise
- Status: Completed
## 2 Lab objectives
The main objective of this lab was to understand the basic of splunk and learn how to use it for log analysis.

During this lab, I learned about:
- Splunk components
- Diffrent Splunk features and options.
- Data ingestion (importing log files)
- Seraching and analysing events
- SPL (Search Processing Language)
- Basic log filtering and data analysis

## Data set
During this lab I worked with VPN logs
- index:vpn_logs
- Total number of events: 2,862

The dataset contained information such as:
- IP adress
- Usernames
- Geographic locations
- Network protocols
- Port numbers
- VPN connections action

## 4 Practical Exercises
4.1. Checking the number of events in each index
```spl
index=* | stats count by index
```

## Findings
To be documened
## Skills Learned
To be completed
