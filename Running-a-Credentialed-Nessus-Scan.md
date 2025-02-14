# Getting Started 
(assuming you have up to date info on the network you are going to scan)

***

First, understand the structure of the network you want to scan

_For example:_

![image](https://github.com/user-attachments/assets/ddb0b5ba-559c-484b-830d-b7c76a47dd87)

this diagram shows the subnets of a LAN, including VLANs and their respective IP ranges

Any kind of documentation showing which IP address ranges are in use and their respective use cases (infrastructure, Databases, Local Services) can prove useful in assessing which vulnerabilities are most critical to an organizations security.

## Running a basic host discovery scan

(assuming you already have installed Nessus and assigned a license, If not refer to [insert link here])

**1.** Go to **My Scans**, Then go to **New Scan**
![image](https://github.com/user-attachments/assets/8e1707d4-fcf8-485d-9919-fafbf24406c4)

**2.** In Scan Templates, Run the **Host Discovery** Scan
![image](https://github.com/user-attachments/assets/b2bd60c0-85ae-4fb0-9527-a7c2a26ced87)

**3.** On the Host Discovery Scan page, Name the scan, put a description and target folder to save the scan, Enter any target IPs and their subnet masks, and **Hit Save**
![image](https://github.com/user-attachments/assets/5585e655-7fb4-4257-b194-12bd41ddfaa2)
