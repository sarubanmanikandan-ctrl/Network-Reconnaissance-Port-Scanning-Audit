# Network Reconnaissance & Port Scanning Audit

## 1. Project Overview
This project demonstrates network reconnaissance
and packet analysis using Nmap and Wireshark.

## 2. Tools Used
- Nmap 7.993
- Wireshark 5.0.1

## 3. Objective
To study network services and analyze packet traffic
in an authorized lab environment.

## 4. Nmap Scan

### Authorized Lab Target
- Target IP: 192.168.56.101
- Host status: Up
- Service version scan: Completed
- TCP SYN scan: Completed
- UDP scan: Completed
- OS detection: Linux 2.6.x (estimated)
- Scan output files saved in the nmap-output folder.

## 5. Wireshark Analysis

- Interface used: Ethernet 2 (VirtualBox Host-Only).
- Capture file: network-capture.pcapng.
- Screenshot: packet-analysis.png.
- Capture status: Completed.
- Traffic generated: ICMP ping to 192.168.56.101.
- Display filter tested: icmp.
- ICMP packets observed successfully.
- No unencrypted credentials were confirmed.

## 6. Findings
Nmap Results

- Authorized target: Metasploitable 2 (192.168.56.101).
- Host status: Up.
- TCP services identified include FTP, SSH, Telnet, SMTP, HTTP, IRC and other services.
- UDP scan identified DNS (53) and NetBIOS (137) as open.
- Some UDP ports were reported as open|filtered.
- OS detection estimated Linux kernel 2.6.x.

Wireshark Results

- Packet capture completed using the VirtualBox Host-Only network.
- ICMP traffic was captured during the ping test.
- Capture file saved as network-capture.pcapng.
- Packet analysis screenshot saved as packet-analysis.png.
- No unencrypted credentials were confirmed.

Security Observations

- Unnecessary services should be disabled.
- Telnet and other insecure services should be replaced with secure alternatives.
- Systems should be regularly updated and monitored.

## 7. Conclusion
The network reconnaissance and packet analysis exercise was completed successfully in an authorized Metasploitable 2 virtual lab. Nmap identified multiple TCP and UDP services, while OS detection estimated a Linux 2.6 kernel. Wireshark captured ICMP traffic generated during testing. The exercise demonstrated basic network scanning, service identification, packet capture and security observation techniques.

## 8. Limitations
- Scanning was performed only against the authorized Metasploitable 2 virtual machine.
- UDP scan identified open and open|filtered ports.
- OS detection estimated a Linux 2.6 kernel.
- Wireshark captured ICMP traffic generated during the lab test.
- No unencrypted credentials were confirmed.
- Further packet analysis may be required to identify additional anomalies.