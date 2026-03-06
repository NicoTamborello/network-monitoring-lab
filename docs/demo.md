# 5-Minute Live Demo Script (Interview)

## Goal
Show an end-to-end monitoring workflow: metrics collection, dashboard visibility, alert firing, and recovery.

## 0:00-0:30 - Start Stack

Run:

```bash
docker compose up -d
```

Say:
- "This brings up Prometheus, Grafana, Alertmanager, node_exporter, and blackbox_exporter."

## 0:30-1:30 - Verify Targets in Prometheus

Open:
- http://localhost:9090/targets

Say:
- "These scrape targets should be UP: prometheus, node-exporter, blackbox-exporter, and blackbox probe jobs."
- "This confirms metrics ingestion is healthy."

## 1:30-2:30 - Show Grafana Dashboard

Open:
- http://localhost:3000
- Dashboard: **Network Monitoring Overview**

Say:
- "This dashboard is auto-provisioned from JSON in the repo."
- "Panels show CPU, memory, disk usage, probe success, and ICMP latency."

## 2:30-4:00 - Trigger and Observe an Alert

Run:

```bash
docker compose stop node-exporter
```

Open:
- http://localhost:9090/alerts

Say:
- "I stopped node_exporter to simulate host monitoring failure."
- "The `InstanceDown` alert transitions to firing after its `for: 5m` condition."

Optional (parallel tab):
- http://localhost:9093
- "Alertmanager groups and routes active alerts to configured receivers."

## 4:00-4:45 - Recover Service

Run:

```bash
docker compose start node-exporter
```

Refresh:
- http://localhost:9090/targets
- http://localhost:9090/alerts

Say:
- "Target returns to UP and the alert clears after recovery."

## 4:45-5:00 - Close

Say:
- "This lab demonstrates the full monitoring loop: collect, visualize, alert, and recover."
- "The same pattern scales to remote hosts, network devices, and production alert routing."