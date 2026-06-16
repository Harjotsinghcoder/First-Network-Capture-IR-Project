# First Network Capture (IR Practice)

## Objective
Capture real network traffic and understand OSI layers using Wireshark.

## Tools Used
- Wireshark
- Ping command
- Nslookup command

## What I Did
- Captured DNS traffic
- Captured ICMP (ping) traffic
- Observed TCP connections when browsing websites

## Observations

### DNS
- Domain names were converted into IP addresses
- Example: github.com → IP address

### ICMP
- Ping used ICMP Echo Request and Reply
- Used to test connectivity

### TCP
- Three-way handshake observed:
  SYN → SYN-ACK → ACK

## OSI Mapping
- DNS → Layer 7 (Application)
- ICMP → Layer 3 (Network)
- TCP → Layer 4 (Transport)

## Conclusion
This project helped me understand how real network traffic maps to OSI layers.