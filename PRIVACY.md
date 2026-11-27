# NGINX Prometheus Exporter for TOS privacy policy

The exporter connects to the NGINX endpoint you configure and returns aggregate metrics to authorized monitoring systems. Those systems may store the metrics according to their own retention settings. The exporter uses no local data volume and may write operational errors to the container log.

Restrict access to both the NGINX status endpoint and exported metrics. Remove internal hostnames and sensitive URLs from diagnostic reports before sharing them.

Docker Hub receives standard download and network metadata. The package maintainer does not receive metrics or configuration.
