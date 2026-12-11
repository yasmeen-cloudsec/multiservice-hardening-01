# Incident Report

## 1. Summary
A simulated SSH brute-force attack was performed against the Ubuntu server to test intrusion detection and prevention.

## 2. Detection
During the test, multiple failed SSH login attempts were detected.
The source IP address was 192.168.1.21.
Fail2ban detected 3 failed attempts within the configured time window.

## 3. Containment
Fail2ban automatically banned the source IP address for 600 seconds (10 minutes), preventing further SSH connection attempts during the ban period.

## 4. Impact
No successful unauthorized login was observed during the test.
The activity was a controlled security simulation, and the server successfully detected and blocked the tested source IP.
