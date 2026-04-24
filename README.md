# IcmpHelperLibrary# Traceroute & ICMP Network Diagnostics

This project is a Python-based traceroute and ping tool built using raw sockets and ICMP messages. It traces the path packets take across the network by increasing the Time-To-Live (TTL) value and analyzing router responses.

## Features

- ICMP Echo Request and Echo Reply handling
- Traceroute using TTL-based hop discovery
- ICMP Type 0, 3, and 11 response parsing
- RTT (Round Trip Time) tracking
- Packet loss calculation
- Min, Max, and Average RTT reporting
- Host unreachable and timeout diagnostics

## How to Run

Use administrator/root privileges since raw sockets are required.

Run:

sudo python3 IcmpHelperLibrary.py

Before running:

- Disable firewall if ICMP traffic is blocked
- Uncomment either `sendPing()` or `traceRoute()` inside `main()`

## Example Test Hosts

icmpHelperPing.traceRoute("www.google.com")

icmpHelperPing.traceRoute("www.baidu.com")

icmpHelperPing.traceRoute("www.uchile.cl")

icmpHelperPing.traceRoute("164.151.129.20")

## Technologies Used

- Python 3
- Raw Sockets
- ICMP Protocol
- TTL-based Routing Diagnostics

## Purpose

This project was created for CS 372 to strengthen understanding of network routing, ICMP behavior, packet diagnostics, and real-world traceroute functionality.