## Network Connectivity Testing

The Kali Linux and Ubuntu Server virtual machines
are connected through an isolated VMware Host-only
network (VMnet2).

| Machine | IP Address |
|---|---|
| Kali Linux | 192.168.56.10 |
| Ubuntu Server | 192.168.56.20 |

### Tests
- Kali to Ubuntu: ICMP ping
- Ubuntu to Kali: ICMP ping

### Expected Result
Both virtual machines successfully exchange ICMP
packets within the isolated virtual network.
