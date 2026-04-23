# Dockerized Monitoring Stack

This folder contains a fully dockerized monitoring setup for GeoServer using:

- GeoServer on Apache Tomcat
- Prometheus for metrics
- Loki for logs
- Promtail for log shipping
- Grafana for dashboards

The goal of this structure is to make the Docker setup work independently without changing the non-dockerized structure in the main `MonitoringStack`.

## What Runs Here

- [docker-compose.yml](/home/megha/MonitoringStack/dockerized-stack/docker-compose.yml)
  Starts all services.
- [geoserver/Dockerfile](/home/megha/MonitoringStack/dockerized-stack/geoserver/Dockerfile)
  Builds a Tomcat-based GeoServer container.
- [geoserver/data_dir](/home/megha/MonitoringStack/dockerized-stack/geoserver/data_dir)
  Dockerized GeoServer data directory.
- [geoserver/webapp](/home/megha/MonitoringStack/dockerized-stack/geoserver/webapp)
  GeoServer web application copied into Tomcat.
- [prometheus/prometheus.yml](/home/megha/MonitoringStack/dockerized-stack/prometheus/prometheus.yml)
  Prometheus scrape config.
- [loki/loki-config.yaml](/home/megha/MonitoringStack/dockerized-stack/loki/loki-config.yaml)
  Loki storage and ingestion config.
- [promtail/promtail-config.yaml](/home/megha/MonitoringStack/dockerized-stack/promtail/promtail-config.yaml)
  Promtail log scraping and label extraction config.
- [grafana/provisioning/datasources/datasource.yml](/home/megha/MonitoringStack/dockerized-stack/grafana/provisioning/datasources/datasource.yml)
  Preconfigured Prometheus and Loki datasources.
- [grafana/provisioning/dashboards/dashboard.json](/home/megha/MonitoringStack/dockerized-stack/grafana/provisioning/dashboards/dashboard.json)
  Provisioned dashboard definition.

## Architecture

The request and observability flow is:

1. A client sends a request to GeoServer on `http://localhost:8080/geoserver`.
2. GeoServer handles the request inside the `geoserver` container.
3. GeoServer writes:
   - standard logs to `geoserver/data_dir/logs/geoserver.log`
   - audit logs to `geoserver/data_dir/logs/geoserver_audit*.log`
4. Promtail reads those log files and pushes them to Loki.
5. Loki stores the logs.
6. Grafana reads logs from Loki and metrics from Prometheus.
7. The dashboard shows:
   - request summary
   - request drilldown
   - request details
   - success/failure information from audit logs
   - security/auth failure counts from standard GeoServer logs

## How GeoServer Runs in Docker

The GeoServer container is built from Tomcat:

- base image: `tomcat:9.0-jdk17-temurin`
- deployed app path inside container: `/usr/local/tomcat/webapps/geoserver`
- GeoServer data directory inside container: `/opt/geoserver_data`

Compose sets:

- `CATALINA_OPTS=-DGEOSERVER_DATA_DIR=/opt/geoserver_data -Djava.awt.headless=true`

That is why GeoServer inside Docker uses the dockerized data directory instead of the old host-run one.

## How Metrics Work

Prometheus is configured in [prometheus.yml](/home/megha/MonitoringStack/dockerized-stack/prometheus/prometheus.yml).

It scrapes:

- itself at `localhost:9090`
- GeoServer at `geoserver:8080`

Inside Docker Compose, service names act as DNS names, so `geoserver:8080` resolves to the GeoServer container.

## How Logs Work

Promtail is configured in [promtail-config.yaml](/home/megha/MonitoringStack/dockerized-stack/promtail/promtail-config.yaml).

It scrapes two GeoServer log streams:

- `job="geoserver"`
  Reads `geoserver.log`
- `job="geoserver_audit"`
  Reads `geoserver_audit*.log`

For audit logs, Promtail extracts labels from XML:

- `service`
- `layer`
- `status`
- `failed`

These labels are what the Grafana dashboard uses to decide whether a request succeeded or failed.

The standard `geoserver.log` stream is used for operational and security events that are not part of the audit request model, such as:

- failed login
- brute force attack prevention delay
- unauthorized or access denied messages
- stack traces and application exceptions

## How Success and Failure Are Determined

The dashboard uses Loki queries over the `geoserver_audit` job.

Logic:

- success: audit entries with `status=200` or `201`
- failure: audit entries with `failed=true`

Examples:

- `200` means successful request
- `201` means created/success
- `failed=true` means GeoServer marked the audited request as failed

Note:

- a `401` login/auth failure usually appears in `job="geoserver"` rather than `job="geoserver_audit"`
- that is why security failures are shown in separate panels instead of being mixed into the request audit graphs

## Why The Dashboard Was Not Working Earlier

These were the key issues that had to be fixed:

1. Loki storage path issue
   The older Docker setup mounted WAL/index/chunks paths in a way that caused permission errors.

2. GeoServer was initially host-run, not dockerized
   Monitoring containers were trying to observe a service that was not consistently part of the Docker network.

3. Audit logs were not landing in the right place
   The copied GeoServer monitor config still had the old host path:
   `/home/megha/MonitoringStack/geoserver/data_dir/logs/`

   In Docker, this had to be changed to:
   `/opt/geoserver_data/logs/`

4. Audit format mismatch
   The dashboard and Promtail parsing logic expect XML-shaped audit entries, so audit logging needed to use XML.

Once those were fixed, the dashboard started working correctly in the dockerized structure.

## Important Files For Request Visibility

- [monitor.properties](/home/megha/MonitoringStack/dockerized-stack/geoserver/data_dir/monitoring/monitor.properties)
  Controls GeoServer monitoring and audit log output.

Important values:

- `audit.enabled=true`
- `audit.path=/opt/geoserver_data/logs/`
- `audit.format=XML`

If these are wrong, the request summary and request details panels will not work properly.

## Request Origin Map

The audit log already contains the requester IP as `RemoteAddr`.

To show a world map in Grafana, the stack now includes an optional GeoIP sidecar:

- [docker-compose.geoip.yml](/home/megha/MonitoringStack_docker/dockerized-stack/docker-compose.geoip.yml)
- [promtail-config-geoip.yaml](/home/megha/MonitoringStack_docker/dockerized-stack/promtail/promtail-config-geoip.yaml)
- [promtail/geoip/README.md](/home/megha/MonitoringStack_docker/dockerized-stack/promtail/geoip/README.md)

What it does:

1. Reads the GeoServer audit XML log
2. Extracts `RemoteAddr`
3. Looks up country/city/latitude/longitude using a GeoIP database
4. Pushes a JSON stream to Loki as `job="geoserver_audit_geo"`
5. The `GeoServer Analytics Dashboard` uses that stream for the `Request Origin Map` panel

Before enabling it, place a GeoIP city database at:

- [GeoLite2-City.mmdb](/home/megha/MonitoringStack_docker/dockerized-stack/promtail/geoip/GeoLite2-City.mmdb)

Then start the optional sidecar:

```bash
docker compose -f docker-compose.yml -f docker-compose.geoip.yml up -d promtail_geoip
```

Notes:

- private IPs such as `127.0.0.1`, `172.18.x.x`, or `192.168.x.x` will usually not resolve to a public location
- if GeoServer is behind a reverse proxy, the map is only accurate if GeoServer receives the real client IP

## Grafana Dashboard

The provisioned dashboard includes:

- `Request Summary`
  Aggregated success/failure counts by service
- `Request Drilldown`
  Clickable service-wise request bars for success, failed, and REST API activity
- `Request Details`
  Raw per-request audit entries from Loki
- `Security / Auth Failures`
  Counts from `job="geoserver"` for:
  - failed login
  - brute force attack prevention
  - unauthorized/access denied
- `Security / Auth Logs`
  Matching detail logs from `job="geoserver"`

To inspect an individual request:

1. Open Grafana at `http://localhost:${GRAFANA_PORT:-3000}`
2. Open the `GeoServerlogs` dashboard
3. Use `Request Details`
4. Expand a log row
5. Check labels such as:
   - `service`
   - `layer`
   - `status`

This tells you exactly which request succeeded or failed.

To inspect login and security-related failures:

1. Open Grafana at `http://localhost:${GRAFANA_PORT:-3000}`
2. Open the `GeoServerlogs` dashboard
3. Look at `Security / Auth Failures`
4. Open `Security / Auth Logs` for raw lines

Typical security messages shown there include:

- `Failed login`
- `Brute force attack prevention`
- `Unauthorized`
- `AccessDenied`

## Start The Stack

From [dockerized-stack](/home/megha/MonitoringStack/dockerized-stack):

```bash
sudo docker compose up -d --build
```

If port `3000` is already in use on your machine, start Grafana on a different host port:

```bash
GRAFANA_PORT=3001 sudo -E docker compose up -d --build
```

Then open Grafana at `http://localhost:3001`.

## Restart Only Specific Services

```bash
sudo docker compose restart geoserver
sudo docker compose restart promtail
sudo docker compose restart grafana
sudo docker compose restart prometheus
sudo docker compose restart loki
```

## Useful Checks

Check container status:

```bash
sudo docker compose ps
```

Check GeoServer logs:

```bash
sudo docker compose logs --tail=150 geoserver
```

Check Promtail logs:

```bash
sudo docker compose logs --tail=150 promtail
```

Check Loki logs:

```bash
sudo docker compose logs --tail=150 loki
```

Check Grafana logs:

```bash
sudo docker compose logs --tail=150 grafana
```

## If The Dashboard Stops Showing Requests

Check these in order:

1. Is GeoServer receiving requests?
   Look at:
   [geoserver.log](/home/megha/MonitoringStack/dockerized-stack/geoserver/data_dir/logs/geoserver.log)

2. Are audit files being updated?
   Look for:
   `dockerized-stack/geoserver/data_dir/logs/geoserver_audit*.log`

3. Is Promtail running and scraping?
   Check Promtail container logs.

4. Is Loki running?
   Check Loki container logs.

5. Did Grafana reload the updated dashboard?
   Restart Grafana if needed.

## One Important Operational Note

If you want the Dockerized GeoServer to own port `8080`, do not run the old local GeoServer at the same time.

Use either:

- host GeoServer, or
- dockerized GeoServer

but not both on port `8080`.

## Summary

This dockerized structure now works because:

- GeoServer runs inside Docker on Tomcat
- Prometheus scrapes the Docker GeoServer service
- Promtail reads Docker GeoServer log files
- Loki stores those logs
- Grafana is pre-provisioned with the right datasources and dashboard
- audit logs are written to the correct Docker path in XML format

That combination is what makes the request graphs and detailed request view work properly.
