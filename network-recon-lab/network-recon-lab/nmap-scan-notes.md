# 🛰️ Nmap Scan Notes

## 🎯 Purpose

Use Nmap to identify active hosts, open ports, and running services in a lab network.

## 🔍 Commands Practiced

```bash
# Find active hosts
nmap -sn 192.168.1.0/24

# Scan common ports
nmap 192.168.1.1

# Detect services and versions
nmap -sV 192.168.1.1
