

# LiteSpeed Web Server Dashboard

**Prometheus + LiteSpeed Prometheus Exporter**

A complete Grafana dashboard for monitoring LiteSpeed Web Server using the official LiteSpeed Prometheus Exporter.

This dashboard provides real-time visibility into traffic, connections, caching efficiency, virtual host performance, backend applications, and server health.
It is designed as a full replacement for the Apache Exporter dashboards—specifically optimized for OpenLiteSpeed and LiteSpeed Enterprise environments.

⸻

## **Features**

**Server Overview**
	•	LiteSpeed server availability (litespeed_up)
	•	Total requests per second (aggregated from all virtual hosts)
	•	HTTP & HTTPS traffic (bytes/sec)
	•	Current idle / active / SSL connections
	•	Available worker slots

**Traffic Monitoring**
	•	Incoming & outgoing HTTP/HTTPS bytes per second
	•	Long-term trends for bandwidth usage
	•	Visual breakdown by protocol (HTTP vs. HTTPS)

**Virtual Host Metrics**
	•	Requests per second per vhost
	•	Static content hits
	•	Public & private cache hit rates
	•	Full visibility into per-domain performance

**Backend (ExtApp/Proxy/FCGI/LSAPI) Metrics**
	•	Requests/sec per backend
	•	Backend connections (in-use / idle)
	•	Useful for debugging PHP-FPM, LSAPI, Node.js, reverse proxies, and external apps

**LiteSpeed Containers (CGroups)**
	•	CPU usage
	•	Memory usage
(Useful for shared hosting / multi-tenant setups where each user runs in isolated containers.)

⸻

## Requirements

**1. Prometheus**

Must be configured to scrape the LiteSpeed Prometheus Exporter.

Example Prometheus job:
```
- job_name: 'litespeed'
  static_configs:
    - targets:
        - "YOUR_SERVER_IP:PORT"
```

**2. LiteSpeed Prometheus Exporter**

GitHub:
```
https://github.com/litespeedtech/litespeed-prometheus-exporter
```

You must install and run the exporter on the LiteSpeed server with API statistics enabled.

**3. Grafana**

Tested with Grafana 8, 9, and 10
Works with both dark and light themes.

⸻

**Installation**
	1.	Download the dashboard JSON file (the one provided in this repository).
	2.	In Grafana go to:
Dashboards → Import
	3.	Upload the JSON file.
	4.	Select your Prometheus data source when prompted.
	5.	Click Import.

You should immediately start seeing live metrics if the exporter is correctly configured.

⸻

## **Template Variables**

The dashboard includes two variables for easy multi-server monitoring:

**Variable	Description**
$job	Prometheus job name (supports multiple LSWS servers)
$instance	Server instance/endpoint (IP:PORT)

This makes the dashboard work out-of-the-box for clusters as well as single installations.

⸻

## **Metrics Used**

The dashboard covers all major metric groups provided by the exporter:

**Global Server Metrics**
	•	litespeed_up
	•	litespeed_current_http_connections
	•	litespeed_current_ssl_connections
	•	litespeed_current_idle_connections
	•	litespeed_available_connections
	•	litespeed_available_ssl_connections

**Traffic Metrics**
	•	litespeed_incoming_http_bytes_per_second
	•	litespeed_outgoing_http_bytes_per_second
	•	litespeed_incoming_ssl_bytes_per_second
	•	litespeed_outgoing_ssl_bytes_per_second

**Virtual Host Metrics**
	•	litespeed_requests_per_second_per_vhost
	•	litespeed_static_hits_per_second_per_vhost
	•	litespeed_public_cache_hits_per_second_per_vhost
	•	litespeed_private_cache_hits_per_second_per_vhost

**Backend App Metrics**
	•	litespeed_requests_per_second_per_backend
	•	litespeed_connections_in_use_per_backend
	•	litespeed_connections_idle_per_backend

**CGroups (optional)**
	•	cgroups_cpu_percent
	•	cgroups_memory_bytes

(If you use CloudLinux or container-based hosting, this section is especially useful.)

⸻

## Compatibility

This dashboard works with:
	•	LiteSpeed Enterprise Web Server
	•	OpenLiteSpeed
	•	cPanel + LiteSpeed Enterprise
	•	CyberPanel installations
	•	Plesk + LiteSpeed
	•	Standalone servers
	•	Any environment scraping the LiteSpeed Prometheus Exporter

⸻

## Contributing

Pull requests are welcome!
If you find missing metrics or want panel improvements, feel free to open an issue.

⸻

## License

This dashboard is distributed under the MIT License.

⸻

## Support the Project

If you find this dashboard helpful, please give it a  star on Grafana.com and GitHub.
Your support motivates further improvements and additional dashboards!

