# CriblCoffee DevOps Pack
----

This Pack enables DevOps teams to ingest, normalize, and route logs from a multi-tier web application stack including load balancers, web servers, WAF, databases, and point-of-sale systems.

This Pack processes logs from HAProxy, Nginx, Cloudflare WAF, PostgreSQL, and Odoo POS applications, normalizing request tracing headers for correlation and flattening nested structures for improved searchability.

## About this Pack

Here are some of the benefits this Pack provides:

* **Request Correlation** - Extracts and normalizes `x-request-id` headers across HAProxy, Nginx, and WAF for end-to-end request tracing.
* **Data Normalization** - Parses JSON-formatted logs and flattens nested header structures up to 5 levels deep.
* **Security Cleanup** - Removes sensitive Cloudflare headers (`cf-visitor`) and internal processing metadata.
* **Multi-Source Routing** - Automatically routes logs based on hostname or namespace to appropriate processing pipelines.

## Routes

| Route Name | Filter | Pipeline | Description |
|------------|--------|----------|-------------|
| Web Applications Data | `host=='haproxy' \|\| host=='nginxweb' \|\| host=='waf'` | WebServerData | Routes web server logs from HAProxy, Nginx, and WAF |
| Postgres Data | `host=='postgres'` | PostgresFlatten | Routes database logs from PostgreSQL |
| POS Data | `host.includes("pos") \|\| namespace=="pos" \|\| namespace=="cribl"` | passthru | Routes Point-of-Sale/Odoo logs |
| default | `true` | main | Catch-all for all other data |

## Pipelines

### WebServerData

Processes web application logs from HAProxy, Nginx, and WAF:

1. Filters events to only process logs from haproxy, nginxweb, or waf hosts
2. Extracts JSON from the `_raw` field
3. Normalizes `x-request-id` headers from Nginx and WAF into a consistent `x_request_id` field
4. Removes Cloudflare visitor headers
5. Flattens nested header structures using underscore delimiter
6. Cleans up internal fields (`_raw`, `cribl_pipe`)

### PostgresFlatten

Minimal processing pipeline for PostgreSQL logs:

1. Extracts JSON from the `_raw` field
2. Removes the `_raw` field

## Sample Data

This Pack includes the following sample data files for testing:

| Sample | Events | Description |
|--------|--------|-------------|
| pos_MUC_demo.log.json | 40 | Odoo POS application logs including health checks, sync events, and job processing |
| webapp.log | 20 | WAF, HAProxy, and Nginx traffic with Cloudflare headers and request tracing |
| az-devopssample.log | 100 | Mixed DevOps infrastructure logs |

## Deployment

After installing this Pack:

1. Configure your Sources to send logs from your HAProxy, Nginx, WAF, PostgreSQL, and POS systems.
2. Ensure the `host` field is correctly set to match the route filters (`haproxy`, `nginxweb`, `waf`, `postgres`) or set the `namespace` field for POS data.
3. Attach the Pack's routes to your desired Destination.

## Upgrades

Upgrading certain Cribl Packs using the same Pack ID can have unintended consequences. See [Upgrading an Existing Pack](https://docs.cribl.io/stream/packs#upgrading) for details.

If you have customized the WebServerData or PostgresFlatten pipelines, export your modifications before upgrading and reapply them after installation.

## Release Notes

### Version 0.0.1 - 2025-01-19

Initial release

* Added WebServerData pipeline for HAProxy, Nginx, and WAF log processing
* Added PostgresFlatten pipeline for PostgreSQL log processing
* Added routes for web applications, database, and POS data
* Added sample data files for testing

## Contributing to the Pack

To contribute to this Pack, or to report any issues or enhancement requests, please connect with the CriblCoffee team on [Cribl Community Slack](https://cribl-community.slack.com).

## Contact

To contact us please email <your-email@example.com>.

## License

This Pack uses the following license: [`Apache 2.0`](https://github.com/criblio/appscope/blob/master/LICENSE).
