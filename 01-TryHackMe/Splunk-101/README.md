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
Purpose: Displays the number of events stored in each index.

4.2. Counting events by action
```spl
index=vpn_logs | stats count by action
```
Purpose: Groups events by action type and count them

4.3. Counting events registered by user Maleena
```spl
index=vpn_logs User+Maleena | stats count
```
Result: 60 events

4.4. Finding the username associated with IP address 107.14.182.38
```spl
index=vpn_logs "107.14.182.38" | table User
```
Result: Smith

4.5. Counting events from all countries except France
```spl
index=vpn_logs Country!="France" | stats count
```
Result: 2,814 events

4.6. Counting VPN events associated with IP address 107.3.206.58
```spl
index=vpn_logs "107.3.206.58 | stats count
```
Result: 14 events

## 5 Example of Log Analysis
During the investigation, I examined an example VPN containing the following information:
- User: Phil
- IP Address: 143.23.45.158
- Location: Virginia, USA
- Protocol: TCP
- Port: 443
- Action: teardown

## 6 Skills Learned
By completing this lab, I gained practical experience in:
- Navigating the splunk interface
- Importing and searching log data
- Using SPL to query events
- Filtering events by username and IP address
- Grouping events and counting results
- Analysing VPN connecction logs
- Understanding the basic of SIEM tools.

## 7 Conclusion

The Splunk 101 lab introduced me to the fundamentals of using Splunk for security log analysis.
I practised writing SPL queries, analysing VPN logs, filtering events and retrieving information about users, IP addresses and geographinc locations.
This lab helped me develop foundational SIEM and log analysis skills as part of my preparation for a SOC Analyst Level 1 role.

