# Network Intrusion Detection System (NIDS)

## Project Overview
This project implements a Network Intrusion Detection System using Suricata 8.0.9 on Kali Linux.

The system monitors network traffic, detects selected network activities using custom detection rules, and generates alerts and logs.

## Tools and Technologies
- Kali Linux
- Suricata 8.0.9
- Emerging Threats Rules
- Custom Suricata Rules
- EVE JSON Logs

## Custom Detection Rules
1. ICMP Ping Detection
2. DNS Query Detection for example.com
3. HTTP HEAD Request Detection

## Implementation
- Installed and configured Suricata.
- Updated Emerging Threats detection rules.
- Configured HOME_NET and local rules.
- Monitored network traffic on eth0.
- Tested ICMP, DNS and HTTP traffic.
- Verified alerts in fast.log and eve.json.

## Test Results

| Protocol | Test | Result |
|---|---|---|
| ICMP | Ping to 8.8.8.8 | PASS |
| DNS | Lookup example.com | PASS |
| HTTP | HEAD request to example.com | PASS |

## Log Files
- fast.log – Human-readable alerts.
- eve.json – Detailed network events in JSON format.

## Detection Mode
This project runs in IDS mode. It detects and reports matching traffic but does not automatically block packets.

## Conclusion
Successfully configured and tested a Suricata-based Network Intrusion Detection System with custom rules for ICMP, DNS and HTTP traffic.
