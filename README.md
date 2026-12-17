# Prometheus Lab: Stop and Observe a Node Exporter

Hands-on lab where I monitor three Node Exporter instances with Prometheus, stop one of them, and observe how Prometheus reflects the failure and the recovery.

## Objective

Stop one node exporter container (`node-exporter1`) and see how that is reflected in the Prometheus console (**Status → Targets**).

## Environment

- Prometheus (`bitnami/prometheus:latest`) running in Docker
- Three Node Exporter containers: `node-exporter1`, `node-exporter2`, `node-exporter3`
- Scrape job `job="node"` configured in `prometheus.yml`, with each target labeled by `group` (`monitoring_node_ex1`, `monitoring_node_ex2`, `monitoring_node_ex3`)
- Cloud IDE (Theia) terminal and the Prometheus UI on port 9090

## Steps performed

### 1. Stop node-exporter1

```bash
docker stop node-exporter1
```

### 2. Observe the target going down

After the next scrape, the Prometheus **Targets** page shows `node (2/3 up)`:

- `node-exporter1:9100` is **DOWN**
- The error reads `dial tcp: lookup node-exporter1 ... no such host`
- `node-exporter2` and `node-exporter3` stay **UP**

![node-exporter1 down](screenshots/01-node-exporter1-down.png)

### 3. Restart node-exporter1

```bash
docker start node-exporter1
```

### 4. Observe recovery

After the next scrape the page shows `node (3/3 up)` again, with all three endpoints in the **UP** state and the error column empty.

![all targets up](screenshots/02-node-exporter1-restarted-all-up.png)

## What I learned

- Prometheus marks a target `DOWN` when a scrape fails, and shows the reason in the **Error** column.
- A failed target does not affect the other targets in the same job. Each is scraped independently.
- The `up` metric and the Targets page make it easy to spot failing exporters.
- Once the exporter is back, Prometheus recovers automatically on the next scrape, with no configuration change needed.

## Repo structure

```
.
├── README.md
└── screenshots/
    ├── 01-node-exporter1-down.png
    └── 02-node-exporter1-restarted-all-up.png
```
