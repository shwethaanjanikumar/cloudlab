 
# Lab 1.1 – Networking Commands: Findings

## 1. My VM Details

- **Cloud Provider:** Oracle Cloud Infrastructure (OCI)
- **Region:** [Enter your OCI region]
- **Operating System:** Ubuntu 22.04.5 LTS
- **Private IP Address:** 10.0.0.219

## 2. Experiment Results

### Experiment 1: Ping to 8.8.8.8

- **Average RTT:** 13.743 ms
- **TTL Observed:** 120
- **Packets Transmitted:** 5
- **Packets Received:** 5
- **Packet Loss:** 0%
- **Observation:** All five packets were successfully received. The average response time was approximately 13.7 ms. TTL indicates the remaining hop limit of a packet as it travels through the network.

### Experiment 2: Traceroute to google.com

- **Destination IP:** 142.250.205.206
- **Number of Hops:** 4
- **Unresponsive Hops:** None
- **Destination Reached:** Yes
- **Observation:** Traceroute identified four responding hops between the VM and Google. No timeout hops were observed.

### Experiment 3: DNS Comparison

**Default DNS**

- DNS Server: 127.0.0.53
- Resolved IPv4 Address: 142.250.205.206
- Resolved IPv6 Address: 2404:6800:4009:81e::200e

**Cloudflare DNS (1.1.1.1)**

- DNS Server: 1.1.1.1
- Resolved IPv4 Addresses: Multiple addresses, including 142.250.134.101
- Resolved IPv6 Addresses: Multiple addresses

**Comparison and Observation:**

The two DNS servers returned different IP addresses for google.com. This can happen because of geographic location, DNS caching, load balancing and CDN routing.

### Experiment 4: Google.com TLS Certificate

- **Certificate Issuer:** Google Trust Services (WE2)
- **Certificate Subject:** *.google.com
- **Expiry Date:** 26 January 2027
- **TLS Version:** TLS 1.3
- **Observation:** The TLS connection was successfully established, confirming that HTTPS communication was working.

## 3. Additional Experiments

### Experiment 5: Nmap Scan

- **Command:** `nmap -sV localhost`
- **Host Status:** Up
- **Open Port 22:** SSH
- **Open Port 111:** RPCBind
- **Observation:** Nmap identified two open TCP ports and detected the services running on them.

### Experiment 6: HTTPS Connectivity Using Curl

- **Command:** `curl -v https://www.google.com`
- **Connection Status:** Successful
- **Port:** 443
- **TLS Version:** TLS 1.3
- **HTTP Protocol:** HTTP/2
- **Observation:** The VM successfully established an encrypted HTTPS connection with Google.

### Experiment 7: DNS Trace

- **Command:** `dig google.com @8.8.8.8 +trace`
- **DNS Server:** 8.8.8.8
- **DNS Resolution:** Root DNS → TLD DNS → Authoritative DNS
- **Observation:** The DNS lookup followed the DNS hierarchy and eventually returned an IPv4 address. Some IPv6 queries failed because IPv6 connectivity was unavailable.

## 4. Overall Conclusion

The experiments helped demonstrate basic network connectivity, packet transmission, routing paths, DNS resolution, port scanning and secure HTTPS communication.

The VM successfully communicated with external servers, resolved domain names and established TLS-encrypted connections.
