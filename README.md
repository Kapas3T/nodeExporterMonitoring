# nodeExporterMonitoring

A small Docker Compose stack that monitors the host it runs on: **node_exporter** collects host metrics, **Prometheus** scrapes and stores them, **Alertmanager** handles alerts, and **Grafana** shows the dashboards.

```
node_exporter:9100 ──scrape every 5s──▶ Prometheus:9090 ──alerts──▶ Alertmanager:9093
                                              ▲
                                              └── queried by ── Grafana:3000
```

## Quick start

Requirements: Docker with the Compose plugin, on a Linux host. node_exporter reads the host's `/proc`, `/sys` and `/`.

```bash
git clone https://github.com/Kapas3T/nodeExporterMonitoring.git
cd nodeExporterMonitoring
# Alertmanager will not start without a config file. See docs/configuration.md
docker compose up -d
```

| Service       | URL                     | Notes                              |
|---------------|-------------------------|------------------------------------|
| Grafana       | http://localhost:3000   | default login `admin` / `admin`    |
| Prometheus    | http://localhost:9090   | check *Status → Targets*           |
| Alertmanager  | http://localhost:9093   |                                    |
| node_exporter | internal only (`:9100`) | reachable on `top-network` only    |

In Grafana, add a Prometheus data source with URL `http://prom:9090`, then import a node_exporter dashboard (for example ID **1860**, "Node Exporter Full").

Stop with `docker compose down`.

## Repository layout

```
compose.yml               # the four services and the top-network bridge
prometheus/
  prometheus.yml          # scrape and alerting config
  rules/                  # alert rule files (*.yml), loaded automatically
alertmanager/
  config.yml              # Alertmanager config (you have to provide it)
docs/
  architecture.md         # how the pieces fit together
  configuration.md        # config files, alert rules, adding targets
```

## Documentation

- [Architecture](docs/architecture.md)
- [Configuration](docs/configuration.md)

## Credits and origin

> **Heads-up:** this project started as a fork of [`epfl-dojo/monitoringrafana`](https://github.com/epfl-dojo/monitoringrafana), a docker-compose example for monitoring a local computer with Grafana, Prometheus and node_exporter. It has since been **heavily modified**, and I maintain it as my own project with the agreement of the original project's owner. Thanks to the [EPFL Dojo](https://github.com/epfl-dojo) folks for the starting point.

Note: the upstream repository is private, so the link only works for EPFL Dojo members.
