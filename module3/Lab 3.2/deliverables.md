# Lab 3.2 – Prometheus and Grafana Monitoring

## Objective

To deploy Prometheus, Grafana and Node Exporter on an OCI virtual machine, monitor system resource utilization and visualize infrastructure metrics through a Grafana dashboard.

## Work Performed

- Deployed Prometheus, Grafana and Node Exporter using Docker Compose.
- Configured Prometheus to scrape Node Exporter metrics every 15 seconds.
- Configured Node Exporter to access the host filesystem for accurate VM disk metrics.
- Added Prometheus as a data source in Grafana.
- Executed PromQL queries to monitor CPU, memory, disk and network usage.
- Created Grafana dashboard panels for CPU, memory and network monitoring.
- Configured an 80% CPU utilization threshold.
- Imported the Node Exporter Full dashboard (ID: 1860).

## Metrics Monitored

- **CPU Usage:** Measured CPU utilization to identify periods of high processing demand.
- **Memory Usage:** Monitored memory consumption and available system memory.
- **Disk Usage:** Checked root filesystem utilization to identify potential storage issues.
- **Network Traffic:** Measured incoming network traffic to observe data received by the VM.

## Testing and Observations

- Verified that all three monitoring containers were running.
- Prometheus successfully collected metrics from Node Exporter.
- CPU and memory queries returned utilization values.
- Disk usage metrics showed the actual OCI VM root filesystem.
- Network metrics were queried to monitor incoming traffic.
- Grafana displayed the collected metrics through dashboard panels.

## Prometheus/Grafana vs SigNoz

Prometheus and Grafana are primarily used for infrastructure monitoring. Prometheus collects metrics, while Grafana visualizes them through dashboards. They help identify issues such as high CPU usage, memory pressure and disk exhaustion.

SigNoz provides application observability through metrics, logs and distributed traces. It helps investigate application errors, slow requests and failures between services.

During a P1 incident, Prometheus and Grafana can help identify infrastructure-related problems, while SigNoz can be used to investigate application-level errors and performance issues. Using both provides a broader understanding of the incident.

## Conclusion

Successfully deployed Prometheus, Grafana and Node Exporter on OCI and verified the collection of infrastructure metrics. Created Grafana dashboards to visualize system performance and explored how monitoring and observability tools support troubleshooting during P1 incidents.
