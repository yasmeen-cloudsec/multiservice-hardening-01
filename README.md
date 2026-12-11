# Multiservice Server Hardening and Intrusion Detection

## Project Overview
This project focuses on securing a Linux server and detecting unauthorized access attempts.

## Task 1: Multiservice Server Hardening
- Installed and configured Apache and SSH services.
- Created a custom Apache web page.
- Configured iptables firewall rules.
- Saved firewall rules for persistence.
- Checked AppArmor security status.

## Task 2: Intrusion Detection
- Installed and configured Fail2ban.
- Simulated failed SSH login attempts using a second device.
- Verified that Fail2ban detected and banned the source IP.
- Installed and configured Auditd.
- Monitored changes to the `/etc/passwd` file.
- Created an incident report.

## Tools Used
- Ubuntu Linux
- Apache
- OpenSSH
- iptables
- AppArmor
- Fail2ban
- Auditd
- Termius

## Project Structure
- `iptables-rules.txt`: Saved firewall rules.
- `incident_report.md`: Incident report.
- `Screenshots/`: Evidence screenshots.

## Security Results
Fail2ban successfully detected three failed SSH login attempts and banned the tested IP address for 10 minutes.

Auditd was used to monitor changes to the system's user account file.

## Author
Yasmeen Khaled Adwan
