# Network Allocation & IP Table

This document outlines the static IP addresses and network interface configurations for the isolated academic lab environment.

| Hostname | Role / Purpose | Interface | IP Address | Subnet Mask | Gateway / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Kali-Linux** | Attacker / Management | `eth1` (VMnet2) | `192.168.56.10` | `255.255.255.0` | Host-Only isolated subnet |
| **Ubuntu-Honeypot** | Cowrie Server | `ens37` (VMnet2) | `192.168.56.20` | `255.255.255.0` | Host-Only isolated subnet |
| **Ubuntu-Honeypot** | Package Updates | `ens33` (VMnet8) | DHCP (NAT) | Standard NAT | *Temporary* (Disabled during live trials) |
| **Host Machine** | VMware Host Gateway | `VMnet2` | `192.168.56.1` | `255.255.255.0` | Virtual switch gateway |
