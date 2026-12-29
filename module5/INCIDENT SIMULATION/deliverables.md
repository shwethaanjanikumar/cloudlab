
# Lab 5.1 – P1 Incident Simulation

## Objective

Simulate a P1 production incident by making the Nginx gateway unavailable, detecting the outage using monitoring tools, documenting the incident, and restoring service in 45 minutes

## Implementation

1. Stopped the Nginx service to simulate a gateway outage.
2. Verified that Uptime Kuma detected the outage and displayed the monitor as DOWN.
3. Created a P1 incident issue in the GitHub support repository.
4. Added investigation updates and comments to the incident issue.
5. Checked Prometheus metrics during the incident.
6. Restarted Nginx to restore the gateway service.
7. Verified that Nginx was responding and Uptime Kuma displayed the monitor as UP.
8. Completed the Post-Incident Review (PIR) and documented Preventive and Corrective Actions (PACE).

## Result

Successfully simulated and resolved a P1 gateway outage. The incident was detected through monitoring, documented in GitHub, and resolved by restoring the Nginx service.

## Evidence

- Nginx outage and recovery.
- Uptime Kuma DOWN and UP status.
- GitHub P1 incident issue and comments.
- Prometheus metrics.
- PIR and PACE documentation.
