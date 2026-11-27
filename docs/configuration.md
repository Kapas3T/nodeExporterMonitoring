# Configuration

Both `./prometheus` and `./alertmanager` are bind-mounted into their containers. After you edit a file, restart the matching service:

```bash
docker compose restart prom          # or: alertmanager
```

## Prometheus: `prometheus/prometheus.yml`

| Setting               | Value                  |
|-----------------------|------------------------|
| `scrape_interval`     | 15s (5s for `nodeexporter`) |
| `scrape_timeout`      | 10s                    |
| `evaluation_interval` | 1m                     |
| Alertmanager target   | `alertmanager:9093`    |
| Rule files            | `rules/*.yml`          |

### Adding a scrape target

To monitor another machine, run node_exporter on it and add a target:

```yaml
scrape_configs:
  - job_name: 'nodeexporter'
    scrape_interval: 5s
    static_configs:
      - targets: ['node_exporter:9100', '192.168.1.42:9100']
```

Then check *Status → Targets* at http://localhost:9090.

### Alert rules: `prometheus/rules/*.yml`

Any `.yml` file in this folder is loaded. Example `prometheus/rules/node.yml`:

```yaml
groups:
  - name: node
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.instance }} is down"

      - alert: HighCpuUsage
        expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 90
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU above 90% on {{ $labels.instance }}"

      - alert: DiskAlmostFull
        expr: (node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100 < 10
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Less than 10% disk left on {{ $labels.instance }} ({{ $labels.mountpoint }})"
```

Check a rule file before restarting:

```bash
docker compose exec prom promtool check rules /etc/prometheus/rules/node.yml
```

## Alertmanager: `alertmanager/config.yml`

The container starts with `--config.file=/etc/alertmanager/config.yml`, so **this file must exist** or Alertmanager will exit on startup. Here is a minimal config that accepts alerts without sending them anywhere:

```yaml
route:
  receiver: default
  group_by: ['alertname', 'instance']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h

receivers:
  - name: default
```

To get notified, add a receiver (`email_configs`, `slack_configs`, `webhook_configs`, …). See the [Alertmanager docs](https://prometheus.io/docs/alerting/latest/configuration/). Validate the file with:

```bash
docker compose exec alertmanager amtool check-config /etc/alertmanager/config.yml
```

## Grafana

Grafana is not provisioned: no data source and no dashboards come preconfigured. On first login (`admin` / `admin`, and you'll be asked to change it):

1. *Connections → Data sources → Add → Prometheus*, URL `http://prom:9090`, then *Save & test*.
2. *Dashboards → New → Import*, enter ID `1860`, and pick that data source.

## Ports

Change the left side of a `ports:` mapping in `compose.yml` to move a service to another host port, for example `"3001:3000"` for Grafana.
