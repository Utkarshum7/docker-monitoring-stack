# Docker Monitoring Stack

A lightweight monitoring stack that runs as Docker containers and collects host + container metrics using Prometheus, cAdvisor, node-exporter, and Grafana.

## Architecture

- **cAdvisor** — collects container-level metrics (CPU, memory, network, filesystem)
- **node-exporter** — collects host-level metrics (CPU, disk, memory, network)
- **Prometheus** — scrapes metrics from cAdvisor/node-exporter and stores time-series data; evaluates alert rules
- **Grafana** — visualizes metrics with pre-configured dashboards

## Prerequisites

1. Docker Engine (>= 20.x recommended) and Docker Compose (v1.27+ or Compose v2)
2. A user with permission to run Docker
3. Windows PowerShell (for this setup)

## Project Structure

```
dock-monitor/
├─ docker-compose.yml
├─ prometheus/
│  ├─ prometheus.yml
│  └─ alert.rules.yml
├─ grafana/
│  ├─ provisioning/
│  │  ├─ datasources/
│  │  │  └─ prometheus.yml
│  │  └─ dashboards/
│  │     └─ provisioning.yml
│  └─ dashboards/        # optional: put JSON dashboard files here
└─ README.md
```

## Quick Start

1. **Start the monitoring stack:**
   ```powershell
   docker-compose up -d
   ```

2. **Verify all containers are running:**
   ```powershell
   docker-compose ps
   ```

3. **Check the logs:**
   ```powershell
   docker-compose logs -f prometheus
   ```

## Access Points

- **Prometheus UI**: http://localhost:9090
  - Check targets: http://localhost:9090/targets
  - Should show `cadvisor` and `node-exporter` as **UP**

- **cAdvisor UI**: http://localhost:8080
  - Raw container metrics: http://localhost:8080/metrics

- **Node Exporter**: http://localhost:9100
  - Raw host metrics: http://localhost:9100/metrics

- **Grafana**: http://localhost:3000
  - Login: `admin` / `admin`
  - Prometheus datasource is pre-configured

## Importing Dashboards

### Option 1: Manual Import (Recommended for first-time setup)

1. Go to http://localhost:3000
2. Login with `admin`/`admin`
3. Click "+" → "Import"
4. Use these dashboard IDs from Grafana.com:
   - **Docker Host**: `193` (by dockprom)
   - **Docker Containers**: `194` (by dockprom)
   - **Node Exporter Full**: `1860`

### Option 2: Automatic Provisioning

1. Download dashboard JSON files from [dockprom/dashboards](https://github.com/stefanprodan/dockprom/tree/master/grafana/dashboards)
2. Place them in the `grafana/dashboards/` folder
3. Restart Grafana: `docker-compose restart grafana`

## Monitoring Features

### Pre-configured Alerts

The stack includes these alert rules in `prometheus/alert.rules.yml`:

- **MonitorServiceDown**: Alerts when any monitoring target goes down
- **HighCPULoad**: Triggers when 1-minute load average > 1.5
- **HighMemoryUsage**: Triggers when memory usage > 85%

### Key Metrics Available

**Host Metrics (from node-exporter):**
- CPU usage, load average
- Memory usage, swap
- Disk I/O, space usage
- Network I/O

**Container Metrics (from cAdvisor):**
- Per-container CPU, memory usage
- Container network I/O
- Filesystem usage per container
- Container restart counts

## Configuration

### Prometheus Configuration

Edit `prometheus/prometheus.yml` to:
- Add more scrape targets
- Modify scrape intervals
- Add service discovery

### Alert Rules

Edit `prometheus/alert.rules.yml` to:
- Add custom alert conditions
- Modify thresholds
- Add new alert groups

### Grafana Configuration

- **Datasources**: `grafana/provisioning/datasources/prometheus.yml`
- **Dashboard provisioning**: `grafana/provisioning/dashboards/provisioning.yml`

## Security Considerations

⚠️ **Important Security Notes:**

1. **Docker Socket Access**: cAdvisor has read access to the Docker socket and host filesystem - this provides root-level access
2. **Network Exposure**: All services are exposed on localhost - do not expose to public internet
3. **Authentication**: Change default Grafana password in production
4. **Firewall**: Consider restricting access to monitoring ports (3000, 8080, 9090, 9100)

### Production Security Recommendations

1. **Reverse Proxy**: Use Nginx/Caddy with authentication
2. **TLS**: Enable HTTPS for all services
3. **User Management**: Set up proper Grafana users and roles
4. **Network Isolation**: Use dedicated Docker networks
5. **Resource Limits**: Set memory/CPU limits for containers

## Troubleshooting

### Common Issues

1. **Targets showing as DOWN in Prometheus:**
   ```powershell
   # Check if exporters are accessible
   curl http://localhost:8080/metrics
   curl http://localhost:9100/metrics
   ```

2. **Grafana can't connect to Prometheus:**
   ```powershell
   # Test connectivity from Grafana container
   docker exec -it grafana ping prometheus
   docker exec -it grafana curl http://prometheus:9090/metrics
   ```

3. **No data in dashboards:**
   - Verify Prometheus targets are UP
   - Check Prometheus UI for data: http://localhost:9090
   - Run the same PromQL queries in Prometheus to verify data exists

### Useful Commands

```powershell
# View all container logs
docker-compose logs

# Restart a specific service
docker-compose restart prometheus

# Reload Prometheus configuration
curl -X POST http://localhost:9090/-/reload

# Check container resource usage
docker stats

# Access Prometheus container shell
docker exec -it prometheus sh
```

## Scaling and Extensions

### Multi-Host Monitoring

To monitor multiple Docker hosts:

1. Run node-exporter and cAdvisor on each host
2. Update `prometheus/prometheus.yml` with additional targets:
   ```yaml
   - job_name: 'node-exporter'
     static_configs:
       - targets: ['host1:9100', 'host2:9100', 'host3:9100']
   ```

### Adding Alertmanager

1. Add Alertmanager service to `docker-compose.yml`
2. Configure `alertmanager/config.yml` for Slack/email notifications
3. Update `prometheus.yml` with alerting configuration

### Long-term Storage

For production environments with large data volumes:
- Consider Thanos or Cortex for scalable storage
- Set up remote write to external storage
- Implement data retention policies

## Maintenance

### Backup

```powershell
# Backup Prometheus data
docker run --rm -v dock-monitor_prometheus_data:/data -v ${PWD}:/backup alpine tar czf /backup/prometheus-backup.tar.gz -C /data .

# Backup Grafana data
docker run --rm -v dock-monitor_grafana_data:/data -v ${PWD}:/backup alpine tar czf /backup/grafana-backup.tar.gz -C /data .
```

### Updates

```powershell
# Update all services
docker-compose pull
docker-compose up -d

# Update specific service
docker-compose pull prometheus
docker-compose up -d prometheus
```

## Support

For issues and questions:
- Check container logs: `docker-compose logs [service-name]`
- Verify network connectivity between services
- Ensure all required ports are available
- Check Docker daemon is running and accessible

## License

This monitoring stack uses open-source components:
- Prometheus: Apache 2.0
- Grafana: Apache 2.0
- cAdvisor: Apache 2.0
- node-exporter: Apache 2.0
