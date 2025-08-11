# Task 5 – Live Network Packet Capture & Protocol Identification

## Objective
To capture live network packets using Wireshark and identify basic protocols and traffic types.

## Tools Used
- Wireshark (Free & Open-Source)

## Procedure
1. Selected the active network interface in Wireshark.
2. Captured live traffic for a short duration while browsing the internet and performing basic network activities.
3. Saved the capture file as `task5_capture.pcapng`.
4. Used Wireshark's **Statistics → Protocol Hierarchy** to identify and analyze protocols.

## Protocols Identified (from capture)
| Protocol | Percent Packets | Packets | Percent Bytes | Bytes |
|----------|-----------------|---------|---------------|-------|
| **Internet Protocol Version 6 (IPv6)** | 53.2% | 2099 | 2.2% | 83976 |
| ├── User Datagram Protocol (UDP) | 25.5% | 1004 | 23.1% | 87688 |
| │   ├── QUIC IETF | 0.4% | 14 | 0.2% | 854 |
| │   ├── Network Time Protocol (NTP) | 0.4% | 14 | 0.1% | 816 |
| │   └── Multicast DNS (mDNS) | 0.2% | 7 | 0.1% | 558 |
| ├── Transmission Control Protocol (TCP) | 11.1% | 437 | 15.7% | 593529 |
| │   ├── Transport Layer Security (TLS) | 0.9% | 34 | 0.4% | 16219 |
| │   ├── Hypertext Transfer Protocol (HTTP) | 0.8% | 30 | 0.2% | 6595 |
| │   └── Online Certificate Status Protocol (OCSP) | 0.2% | 8 | 0.0% | 227 |
| ├── Internet Control Message Protocol v6 (ICMPv6) | 0.9% | 35 | 0.0% | 1160 |

| **Internet Protocol Version 4 (IPv4)** | 46.6% | 1836 | 1.0% | 36720 |
| ├── User Datagram Protocol (UDP) | 4.1% | 162 | 0.0% | 1296 |
| │   ├── QUIC IETF | 0.8% | 30 | 0.0% | 1345 |
| │   ├── Multicast DNS (mDNS) | 0.1% | 4 | 0.0% | 387 |
| │   └── Domain Name System (DNS) | 2.5% | 100 | 0.2% | 7463 |
| ├── Transmission Control Protocol (TCP) | 42.5% | 1674 | 60.6% | 2298394 |
| │   ├── Transport Layer Security (TLS) | 21.9% | 864 | 60.6% | 2298394 |
| │   ├── Hypertext Transfer Protocol (HTTP) | 0.2% | 9 | 0.0% | 2019 |
| │   └── Online Certificate Status Protocol (OCSP) | 0.1% | 4 | 0.0% | 1108 |
| └── Address Resolution Protocol (ARP) | 0.2% | 8 | 0.0% | 224 |

## Traffic Type Analysis
- **Application Layer:** HTTP, HTTPS/TLS, QUIC, DNS, mDNS, NTP, OCSP  
- **Transport Layer:** TCP, UDP  
- **Network Layer:** IPv4, IPv6, ICMPv6, ARP  

## Findings
1. Majority of packets are IPv6 (53.2%) and IPv4 (46.6%).
2. Most traffic is TCP-based (especially TLS for secure communication).
3. Significant QUIC traffic observed, indicating HTTP/3 usage.
4. DNS and mDNS packets show active domain resolution.
5. Minimal ICMPv6 and ARP traffic observed, indicating stable network conditions.

## Deliverables
- Packet Capture: `task5_capture.pcapng`
- Report: `README.md`
- Wireshark scanning.png
- protocols.png