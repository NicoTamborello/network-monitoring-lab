# Network Monitoring Lab

This repository is a hands-on monitoring lab for core infrastructure observability. It demonstrates how to collect host and probe metrics, visualize service health, and route alerts using a production-style open-source stack. The goal is to show practical monitoring fundamentals that transfer directly to real environments.

## Skills demonstrated

- Multi-service environment orchestration with Docker Compose
- Prometheus scrape configuration and alert rule design for host and service health
- Blackbox probing for ICMP, TCP connect, and HTTP 2xx checks
- Alertmanager routing and grouping with webhook-based notification flow
- Grafana provisioning with datasource and dashboards-as-code
- Runbooks and an incident demo that validates alert firing and recovery

## Architecture (at a glance)

```text
[Targets]
   |
   +--> [node_exporter] -----\
   +--> [blackbox_exporter] --+--> [Prometheus] --> [Alertmanager]
                               \
                                +--> [Grafana Dashboards]
```

Metrics and probe results flow into Prometheus for querying and alert evaluation, then branch to Alertmanager for notification routing and Grafana for visualization.

See full architecture: [docs/architecture.md](docs/architecture.md)
## Tech Stack

- Prometheus
- Grafana
- Alertmanager
- node_exporter
- blackbox_exporter

## Quickstart

```powershell
git clone https://github.com/NicoTamborello/network-monitoring-lab.git
cd network-monitoring-lab
docker compose up -d
docker compose ps
```

## URLs

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093

## Login Note

Use a local Grafana user (default in fresh setup is often `admin` / `admin`, then change it on first login).

If you need to reset the Grafana admin password:

```bash
docker compose exec grafana grafana cli admin reset-admin-password <new-password>
```

## How to Verify

1. Open Prometheus at http://localhost:9090/targets.
2. Confirm these targets are `UP`:
   - `prometheus`
   - `node-exporter`
   - `blackbox-exporter`
   - `blackbox-*` probe jobs
3. Open Grafana and confirm the **Network Monitoring Overview** dashboard is present.

## Demo: Trigger an Alert

1. Stop node exporter:

```bash
docker compose stop node-exporter
```

2. Wait at least 5 minutes (the `InstanceDown` alert has `for: 5m`).
3. Check Prometheus alerts page: http://localhost:9090/alerts
4. Start node exporter again:

```bash
docker compose start node-exporter
```

5. Confirm alert returns to `Inactive` after recovery.

## Repo Structure

- `docker-compose.yml` - local monitoring stack orchestration
- `prometheus/` - Prometheus scrape config, alert rules, and blackbox modules
- `alertmanager/` - Alertmanager routing/receiver config
- `grafana/provisioning/` - auto-provisioned datasource and dashboards provider
- `grafana/dashboards/` - dashboard JSON files loaded at startup
- `docs/runbooks/` - operational runbooks and incident procedures

## Runbooks

See: [docs/runbooks/](docs/runbooks/)

## Future Improvements

- Add `snmp_exporter` for network device telemetry
- Monitor remote hosts and services beyond localhost
- Enable TLS and authentication hardening across endpoints
- Add Prometheus recording rules for faster dashboards and cleaner alerts
## Screenshots
![Grafana Overview](docs/screenshots/grafana-overview.png)
![Prometheus Targets](docs/screenshots/prometheus-targets.png)
![Prometheus Alerts](docs/screenshots/prometheus-alerts-firing.png)
![Alertmanager](docs/screenshots/alertmanager-targets-firing.png)