# Network Packet Analyzer

This project is a Python-based packet sniffer tool that captures and analyzes live network packets. It displays source and destination IP addresses, protocols, and payload data in real time.

## Features
- Captures live network packets using raw sockets
- Displays Ethernet frame details (MAC addresses, protocol)
- Parses IPv4 packets (version, TTL, source & destination IP)
- Analyzes TCP segments (ports, sequence, flags)
- Analyzes UDP segments (ports, length)
- Analyzes ICMP packets (type, code, checksum)
- Displays payload data in readable format

## Technologies Used
- Python
- socket
- struct
- textwrap

## Requirements

- Linux OS (raw sockets require Linux)
- Root / Administrator privileges

## How to Run

```bash
sudo python3 packet_sniffer.py
```

## Example

```text
============================================================
  Network Packet Analyzer - Educational Use Only
  Press Ctrl+C to stop.
============================================================

Ethernet Frame:
    Destination MAC: FF:FF:FF:FF:FF:FF, Source MAC: AA:BB:CC:DD:EE:FF, Protocol: 8
    IPv4 Packet:
        Version: 4, Header Length: 20, TTL: 64
        Protocol: 6, Source: 192.168.1.5, Destination: 142.250.190.46
        TCP Segment:
        Source Port: 54321, Destination Port: 443
        Sequence: 123456789, Acknowledgement: 987654321
        Flags: {'URG': 0, 'ACK': 1, 'PSH': 1, 'RST': 0, 'SYN': 0, 'FIN': 0}
```

## Ethical Notice
This tool is built for educational purposes only. Only use it on networks you own or have explicit permission to monitor. Unauthorized packet sniffing is illegal.

## Author
Suyash Patil
