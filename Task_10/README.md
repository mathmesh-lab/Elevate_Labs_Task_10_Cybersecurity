# Task 10: Firewall Configuration & Testing

# Objective

The objective of this task is to understand firewall concepts and gain hands-on experience in configuring, testing, and analyzing firewall rules using UFW (Uncomplicated Firewall). This task demonstrates how firewalls help protect systems by controlling inbound and outbound network traffic.

# Tools Used

- UFW (Uncomplicated Firewall)
- Kali Linux (Virtual Machine)

# Concepts Covered

- Firewall fundamentals

- Stateful vs stateless firewalls

- Inbound and outbound rules

- Port-based filtering

- IP-based blocking

- Firewall logging and monitoring

- Security impact analysis

# Firewall Overview

A firewall is a security mechanism that monitors and controls network traffic based on predefined rules.
UFW is a user-friendly frontend for iptables, designed to simplify firewall configuration.

All configurations in this task were performed on an authorized local system.

# Firewall Configuration Steps

1. Checking Firewall Status

- Verified the initial firewall status before configuration.
sudo ufw status verbose

2. Enabling the Firewall

- Activated UFW to start filtering network traffic.
sudo ufw enable

3. Allowing Required Ports

- Allowed essential services for normal system operation.
sudo ufw allow 22
sudo ufw allow 80

4. Blocking Unnecessary Ports

- Blocked unused services to reduce the attack surface.
sudo ufw deny 21

5. Blocking a Malicious IP

- Simulated blocking of a suspicious IP address.
sudo ufw deny from 192.168.1.100

6. Enabling Firewall Logging

- Enabled logging to monitor firewall activity.
sudo ufw logging on

7. Testing Firewall Rules

- Tested blocked ports to verify firewall enforcement.
nc -zv localhost 21

# Impact Analysis

- Unused ports were successfully blocked
- Only required services were allowed
- Unauthorized access attempts were prevented
- Logging enabled visibility into blocked traffic
- Overall system attack surface was reduced

# Security Recommendations

- Regularly review firewall rules
- Close unused ports and services
- Monitor firewall logs
- Combine firewall with IDS/IPS solutions
- Follow principle of least privilege