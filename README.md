# NGINX Prometheus Exporter for TOS 7

This package runs NGINX Prometheus Exporter 1.5.3 on `x86_64` and `aarch64`. It publishes Prometheus metrics at `http://127.0.0.1:19544/metrics` on the NAS and needs a reachable metrics endpoint on an existing NGINX server.

1. Enable `stub_status` on the NGINX instance you want to monitor. Restrict that endpoint to traffic from trusted monitoring clients and the exporter. [NGINX stub_status module](https://nginx.org/en/docs/http/ngx_http_stub_status_module.html)
2. Set the exporter's `SCRAPE_URI` environment variable in the Docker Manager project and recreate the `exporter` service. Use the full URL, such as `http://nginx.internal:8080/stub_status`, as reachable from the container. With NGINX Plus, set `NGINX_PLUS=true` and target its API URL. [Upstream deployment and flags](https://github.com/nginx/nginx-prometheus-exporter/tree/v1.5.3)
3. Run `curl -fsS http://127.0.0.1:19544/metrics` on the NAS. A successful scrape of open source NGINX reports `nginx_up 1`, along with live connection and request counters. `nginx_up 0` indicates that the configured target is unavailable or returned an unexpected response.

The exporter uses no persistent volumes. A remote Prometheus instance can use an authenticated proxy on the NAS with access limited to the intended clients.

[Privacy policy](PRIVACY.md) · [Upstream source and license](https://github.com/nginx/nginx-prometheus-exporter) · [Official image](https://hub.docker.com/r/nginx/nginx-prometheus-exporter)
