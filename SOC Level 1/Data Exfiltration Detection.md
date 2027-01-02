# TASK 1:  INTRODUCTION

# TASK 2: LAB CONNECTION

# TASK 3: DATA EXFIL: OVERVIEW, TECHNIQUES, AND INDICATORS
### Question 1: Exfiltrating the data through HTTP comes under which technique?
      Network-based

# TASK 4: DETECTION: DATA EXFIL THROUGH DNS TUNNELING

### Question 1: What is the suspicious domain receiving the DNS traffic?
        tunnelcorp.net
``` Open the dns_exfil.pcap file in wireshark and use the filter: dns and frame.len > 70 to filter lengthy unusual query names```
<img width="1811" height="168" alt="Screenshot From 2027-01-02 18-55-29" src="https://github.com/user-attachments/assets/db5f5fe6-cccb-4427-bf18-feb9a1335fdc" />

### Questin 2: How many suspicious traffic/logs related to dns tunneling were observed?
      315
```using the same filter as question 1 just check at the number of displayed packets```
<img width="297" height="167" alt="Screenshot From 2027-01-02 19-20-15" src="https://github.com/user-attachments/assets/2a4e0115-5a85-4037-8655-31ed95fa978a" />

### Question 3: Which local IP sent the maximum number of suspicious requests?
      192.168.1.103
```Open Splunk and upload the dns_exfil.log file (Settings>Add Data>Upload) and use the query``` <b>source="dns_exfil.log" host="tryhackme" sourcetype="dnslogs" | where len(query)>30 | stats count by src_ip</b>
<img width="1920" height="195" alt="Screenshot From 2027-01-02 19-08-55" src="https://github.com/user-attachments/assets/b9e5ae26-b7fc-4dcb-8d7d-95fdf0d2a604" />
