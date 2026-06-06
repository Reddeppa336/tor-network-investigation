<<<<<<< HEAD
Tor Network Traffic Investigation Lab

Overview

This project demonstrates the deployment and analysis of a Tor-based networking environment on Linux. The objective was to understand how Tor routes traffic, prevents DNS leaks, and protects user privacy while also learning how security analysts can identify and investigate Tor-related network activity.

Objectives

- Install and configure Tor on Linux
- Configure transparent proxying concepts
- Analyze network traffic using Wireshark and tcpdump
- Monitor Tor services and listening ports
- Investigate DNS behavior
- Identify active Tor relay connections
- Document security findings

Tools Used

- Tor
- Linux
- tcpdump
- Wireshark
- ss
- curl
- whois
- host

Key Findings

- Tor encrypts traffic before it enters the Tor network.
- DNS requests can be protected through Tor DNS handling.
- Wireshark can observe encrypted traffic but cannot decrypt Tor circuits.
- Active Tor relays can be identified through connection analysis.
- Traffic metadata remains visible even when payloads are encrypted.

Skills Demonstrated

- Network Traffic Analysis
- Linux Administration
- DNS Security Analysis
- Packet Capture and Inspection
- Security Monitoring
- Incident Documentation

Conclusion

This lab provided practical experience in anonymity networks, traffic analysis, and security monitoring. The investigation demonstrated how Tor protects user privacy while also highlighting the visibility that network defenders still retain through metadata and traffic observation.
=======
# tor-network-investigation
Hands-on cybersecurity lab exploring Tor network architecture, DNS leak analysis, packet inspection, traffic monitoring, and SOC-style network investigations using Linux and Wireshark.
>>>>>>> 3d71d053ee77c467bd5f801f5cc2e41ec424387f
