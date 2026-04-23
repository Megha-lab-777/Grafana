Place a GeoIP city database here before enabling the map pipeline.

Expected file:
- `GeoLite2-City.mmdb`

Recommended path:
- [GeoLite2-City.mmdb](/home/megha/MonitoringStack_docker/dockerized-stack/promtail/geoip/GeoLite2-City.mmdb)

Then start the optional GeoIP sidecar:

```bash
docker compose -f docker-compose.yml -f docker-compose.geoip.yml up -d promtail_geoip
```

This sidecar reads the GeoServer audit log, extracts `RemoteAddr`, enriches it with GeoIP, and writes a JSON log stream to Loki under `job="geoserver_audit_geo"`.
