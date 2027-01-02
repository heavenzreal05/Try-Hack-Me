# TASK 1: INTRODUCTION

# TASK 2: NETWORK DISCOVERY\
### QUESTION 1: What do attackers scan, other than, IP addresses, ports, and OS version, in order to identify vulnerabilities in a network?
    Services

# TASK 3: EXTERNAL VS INTERNAL SCANNING

### Question 1: Which file contains logs that showcase internal scanning activity?
    log-session-2.csv
<img width="1214" height="318" alt="Screenshot From 2027-01-01 02-56-04 (Edited)" src="https://github.com/user-attachments/assets/9239a7cf-b233-49f9-b27f-5fa2857299f3" />

### Question 2: How many log entries are present for the internal IP performing internal scanning activity?
    2276
<img width="1895" height="419" alt="Screenshot From 2027-01-01 03-13-44 (Edited)" src="https://github.com/user-attachments/assets/7287a1cc-3157-43fe-bcaa-094120aa1c8a" />

### Question 3: What is the external IP address that is performing external scanning activity? 
    203.0.113.25
<img width="1920" height="488" alt="Screenshot From 2027-01-01 03-18-53 (Edited)" src="https://github.com/user-attachments/assets/8a7ed065-d3bc-46d5-af18-5a3e6696437e" />

# TASK 4: HORIZONTAL AND VERTICAL SCANNING
### Question 1: One of the log files contains evidence of a horizontal scan. Which IP range was scanned? Format X.X.X.X/X
    203.0.113.0/24
<img width="850" height="549" alt="Screenshot From 2027-01-01 10-54-07 (Edited)" src="https://github.com/user-attachments/assets/24037a8b-b0d0-4e6e-9f86-de269fdcad28" />

### Question 2: In the same log file, there is one IP address on which a vertical scan is performed. Which IP address is this?
    192.168.230.145
<img width="1796" height="199" alt="Screenshot From 2027-01-01 10-59-26 (Edited)" src="https://github.com/user-attachments/assets/79584537-cc70-46e6-b9e5-e033ade203e3" />

### Question 3: On one of the IP addresses, only a few ports are scanned which host common services. Which are the ports that are scanned on this IP address? Format: port1, port2, port3 in ascending order.
    80, 445, 3389
<img width="1834" height="176" alt="Screenshot From 2027-01-01 11-01-11 (Edited)" src="https://github.com/user-attachments/assets/e00adc5a-e57e-4c01-8cd1-b8df8b60352c" />

# TASK 5: THE MECHANICS OF SCANNING
### Question 1: Which source IP performs a ping sweep attack across a whole subnet?
    192.168.230.127
<img width="1436" height="170" alt="Screenshot From 2027-01-01 11-15-35" src="https://github.com/user-attachments/assets/9753eba5-f050-4f1f-a870-6a007067de8f" />

### Question 2: The zeek.conn.conn_state value shows the connection state. Using the information provided by this value, identify the type of scan being performed by 203.0.113.25 against 192.168.230.145
    tcp syn scan
```192.168.230.145 did not respond to all the syn packet from 203.0.113.25```

### Question 3: Is there any UDP scanning attempt in the logs? Y/N
    N
<img width="1480" height="168" alt="Screenshot From 2027-01-01 11-32-06" src="https://github.com/user-attachments/assets/b0a66338-d6ea-472b-b4d9-d0d5319a854b" />

# TASK 6: CONCLUSION
