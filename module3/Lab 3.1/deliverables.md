

# Lab 3.1 – Uptime Kuma Monitoring

## Objective

To deploy Uptime Kuma using Docker, configure monitors for lab VMs, simulate a service failure, and observe recovery.

## Work Performed

- Connected to VM1 using SSH.
- Pulled and deployed the Uptime Kuma Docker image.
- Accessed the dashboard through port 3001.
- Created three monitors for VM2:
    - **HTTP(s) Monitor:** Lab Nginx Server – checks Nginx availability.
    - **TCP Port Monitor:** Lab SSH Port – checks SSH port 22 availability.
    - **Ping Monitor:** Lab VM Reachability – checks VM network reachability.
- Stopped Nginx on VM2 to simulate a failure.
- Observed the DOWN alert and incident timeline.
- Restarted Nginx and verified recovery.

## Testing and Observations

- Uptime Kuma was successfully deployed using Docker.
- VM1 successfully reached VM2 with 0% packet loss.
- HTTP request returned `200 OK` after Nginx recovery.
- Stopping Nginx triggered a DOWN alert.
- Restarting Nginx restored the HTTP monitor to UP.

## Conclusion

Successfully deployed Uptime Kuma, configured three monitors, simulated an Nginx failure, and verified service recovery. This exercise demonstrated the importance of continuous monitoring and incident detection.
