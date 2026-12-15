# Lab 1.3 – WireGuard VPN Setup and Verification

## Objective

To create and test a secure WireGuard VPN connection between two Ubuntu virtual machines.

## Work Performed

- Installed WireGuard on both VMs.
- Generated server and client key pairs.
- Configured VM1 as the server and VM2 as the client.
- Started the WireGuard service.
- Used wg show to verify the connection and handshake.
- Tested connectivity by pinging between both VMs.
- Used tcpdump to monitor network traffic.

## Results

- Successfully established a WireGuard connection between both VMs.
- Both VMs were able to communicate with 0% packet loss.
- tcpdump captured 92 UDP packets on port 51820.
- The wg show command confirmed an active handshake and data transfer.
## WireGuard and InstaSafe ZTNA Mapping

| WireGuard | InstaSafe ZTNA |
|-----------|-----------------|
| Server | Gateway |
| Client | Agent |
| Keys | Authentication |
| Tunnel | Secure connection |
| AllowedIPs | Access controls |
| Handshake | Authentication process |

## Conclusion

Successfully established a WireGuard VPN connection between two Ubuntu virtual machines. Both VMs communicated without packet loss, and tcpdump confirmed that UDP traffic was passing through the tunnel. This lab provided a better understanding of secure connections, peer authentication and encrypted communication.