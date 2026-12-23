# Wazuh-Soc-Lab
Hands-on Wazuh SOC Analyst labs, Linux log investigations, security monitoring and detection.
Practical 01: Failed SSH Login Detection Using Wazuh
Objective

Detect and investigate failed SSH login attempts using Wazuh.
Lab Environment

    Operating System: Linux Mint
    SIEM: Wazuh
    Service: OpenSSH
    Target: Local Linux machine

Step 1: Generate Failed SSH Login

Command used:

ssh fakeuser@127.0.0.1

Generated multiple failed authentication attempts using a non-existent username.
Step 2: Investigate Linux Authentication Logs
<img width="1870" height="424" alt="linux-ssh-failed-login" src="https://github.com/user-attachments/assets/36d6074b-e165-4ced-a72c-29083dadb35e" />

Command used:

sudo grep -iE "failed password|invalid user|authentication failure" /var/log/auth.log | tail -n 15

Findings:

    Username: fakeuser
    Source IP: 127.0.0.1
    Authentication: Failed
    SSH connection: Closed

Step 3: Wazuh Detection

Searched for fakeuser in Wazuh Security Events.
Field 	Result
Rule ID 	5710
Alert Level 	5
Events Found 	4
Description 	SSH login attempt using a non-existent user
Investigation Conclusion
<img width="1914" height="827" alt="wazuh-alerts-rule-5710" src="https://github.com/user-attachments/assets/4662c03d-db96-41bb-a31a-8fbd764cc28a" />



Wazuh successfully detected the failed SSH login attempts using rule 5710.

This practical demonstrates Linux authentication monitoring and basic security event investigation.

Status: Completed
