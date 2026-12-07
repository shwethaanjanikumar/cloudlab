 
# Lab 1.1 Findings

## My VM Details

- **Cloud Provider:** Oracle Cloud Infrastructure (OCI)
- **Region:** ap-hyderabad-1
- **Operating System:** Ubuntu 22.04

## Experiment Results

### Ping to 8.8.8.8

- **Average RTT:** 13.743 ms
- **TTL Observed:** 120
- **Packets Transmitted:** 5
- **What does TTL tell us sbout the path** : TTL is the average hop limit of a packet when it travels through the network. All file packets were successfully. The average response time is 13.743 ms. 

### Traceroute to google.com
 
- **Number of Hops:** 4
- **Any \*\*\* hops?** No
- **Destination Reached:** Yes at hop number 4


### DNS Comparison

**IPv4 addresss**

- Results from default dns: 142.250.205.206
- Results from Cloudflare DNS(1.1.1.1): Multiple addresses such as 142.250.134.101

**IPv6 address**

- Results from default dns: 2404:6800:4009:81e::200e
- Results from Cloudflare DNS(1.1.1.1): Multiple addresses

**Comparison between the Default DNS and Cloudflare DNS**

The different DNS providers (default DNS and Cloudflare DNS) returns different IP addresses due to different geographical locations, DNS caching, network filtering, CDN routing.

### google.com TLS Certificate

- **Issuer:** Google Trust Services (WE2)
- **Expiry Date:** 26 January 2027
- **TLS Version:** TLS 1.3

## Screenshots

<img width="541" height="530" alt="lab1" src="https://github.com/user-attachments/assets/c13e2369-1ec6-44db-bf80-8d9ddfe84487" />
<img width="894" height="530" alt="lab2" src="https://github.com/user-attachments/assets/814d284e-d4e0-44c5-8627-b0642fc7a588" />
<img width="450" height="520" alt="lab3" src="https://github.com/user-attachments/assets/a420c18d-9e88-48b5-872b-7651f19c9442" />
<img width="945" height="521" alt="lab4" src="https://github.com/user-attachments/assets/41b07f52-0456-4621-9dfe-494c5c28fe9a" />
<img width="946" height="536" alt="lab5" src="https://github.com/user-attachments/assets/e1551e0c-5cc7-4d36-b60e-72e924147fae" />
<img width="834" height="526" alt="lab6" src="https://github.com/user-attachments/assets/cbc018e5-9244-491e-ba0d-6c40c41dd5d2" />
<img width="949" height="526" alt="lab7" src="https://github.com/user-attachments/assets/83edbd1d-2b9a-4f83-bad8-3247407703b9" />
<img width="432" height="42" alt="lab8" src="https://github.com/user-attachments/assets/965c390f-f9cd-4904-8f4b-4629bd038827" />









