# Multiservice Server Hardening - Commands

## 1. System Updates
sudo apt update
sudo apt upgrade -y

## 2. Apache Installation and Status
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2

## 3. SSH Service
sudo systemctl status ssh
sudo ss -tulnp

## 4. Firewall - iptables
sudo iptables -F
sudo iptables -A INPUT -i lo -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A INPUT -p tcp -s 10.0.2.0/24 --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW -m limit --limit 20/minute --limit-burst 40 -j ACCEPT
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
sudo iptables -L -n -v

## 5. Save Firewall Rules
sudo netfilter-persistent save
sudo systemctl enable netfilter-persistent

## 6. AppArmor
sudo aa-status

## 7. Fail2ban Installation and Configuration
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd

## 8. SSH Attack Simulation
# Failed SSH login attempts were simulated from a mobile phone using Termius.
# The source IP was 192.168.1.21.

## 9. Auditd
sudo apt install auditd -y
sudo systemctl enable auditd
sudo systemctl start auditd
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
sudo ausearch -k passwd_changes
