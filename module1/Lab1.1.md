 
# Lab 1.1 – Networking Commands: Findings

## 1. My VM Details

- **Cloud Provider:** Oracle Cloud Infrastructure (OCI)
- **Region:** [Enter your OCI region]
- **Operating System:** Ubuntu 22.04.5 LTS
- **Private IP Address:** 10.0.0.219

## 2. Experiment Results

### Ping to 8.8.8.8

- **Average RTT:** 13.743 ms
- **TTL Observed:** 120
- **Packets Transmitted:** 5
- **What does TTL tell us sbout the path** : TTL is the average hop limit of a packet when it travels through the network. All file packets were successfully. The average response time is 13.743 ms. 

### Traceroute to google.com
 
- **Number of Hops:** 4
- **Any \*\*\* hops?** No
- **Destination Reachd:** Yes


### DNS Comparison

**IPv4 addresss**

- Results from default dns: 142.250.205.206
- Results from Cloudflare DNS: Multiple addresses such as 142.250.134.101

**IPv6 address**

- Results from default dns: 2404:6800:4009:81e::200e
- Results from Cloudflare DNS: Multiple addresses

**Comparison between the Default DNS and Cloudflare DNS**

The different DNS providers (default DNS and Cloudflare DNS) returns different IP addresses due to different geographical locations, DNS caching, network filtering, CDN routing.

### google.com TLS Certificate

- **Issuer:** Google Trust Services (WE2)
- **Expiry Date:** 26 January 2027
- **TLS Version:** TLS 1.3


