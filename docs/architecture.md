# Architecture

All four containers share one Docker bridge network, `top-network`, and reach each other by **service name**: `prom`, `alertmanager`, `grafana`, `node_exporter`.

| Service (container)                    | Image                | Host port | Role |
|----------------------------------------|----------------------|-----------|------|
| `node_exporter` (`top-node_exporter`)  | `prom/node-exporter` | none (exposes 9100 on the network only) | Exports CPU, memory, disk, network and filesystem metrics for the **host** |
| `prom` (`top-prometheus`)              | `prom/prometheus`    | 9090      | Scrapes node_exporter every 5s, evaluates rules every 1m, stores time series |
| `alertmanager` (`top-alertmanager`)    | `prom/alertmanager`  | 9093      | Receives firing alerts from Prometheus, groups and routes them |
| `grafana` (`top-grafana`)              | `grafana/grafana`    | 3000      | Dashboards, querying Prometheus |

## Data flow

1. **node_exporter** mounts the host's `/proc`, `/sys` and `/` read-only (at `/host/proc`, `/host/sys` and `/rootfs`), so the metrics describe the host, not the container. Pseudo-filesystems (`/sys`, `/proc`, `/dev`, `/host`, `/etc`) are left out of filesystem metrics.
2. **Prometheus** scrapes `node_exporter:9100` (job `nodeexporter`) every 5s. Other jobs default to 15s, with a 10s timeout.
3. Prometheus evaluates every `prometheus/rules/*.yml` file every minute and sends firing alerts to `alertmanager:9093`.
4. **Grafana** queries Prometheus at `http://prom:9090` once you add it as a data source.

## Persistence

No named volumes are declared, so the data lives inside the containers:

- Prometheus TSDB, Grafana dashboards and users, and Alertmanager silences survive `docker compose stop` and `restart`.
- They are **lost** on `docker compose down` followed by `up`, because the containers get recreated.

If you need the data to persist, add named volumes for `/prometheus` (prom), `/var/lib/grafana` (grafana) and `/alertmanager` (alertmanager).

## Restart policy

`prom`, `alertmanager` and `node_exporter` use `unless-stopped`. `grafana` uses `always`.
