# Cloud-Native API Gateway

An open-source API gateway codebase for studying service routing, traffic management, and extensible middleware.

## Features

- Route and proxy requests to upstream services.
- Apply authentication, rate limits, and traffic policies through plugins.
- Explore load balancing, health checks, and gateway observability.

## Technology stack

Lua, OpenResty/NGINX, PostgreSQL, Docker, and plugin-based configuration.

## Getting started

1. Review the gateway source and integration tests.
2. Follow the [upstream installation guide](https://docs.konghq.com/gateway/latest/install/) for a supported local or container setup.
3. Configure a test service and route before experimenting with authentication and traffic policies.

This snapshot has not been independently deployed or benchmarked.

## Source attribution

This is an imported study snapshot of [Kong Gateway](https://github.com/Kong/kong), not an independently authored implementation. Original contributors retain credit. See [source provenance](SNAPSHOT_SOURCE.md) and [Apache 2.0 license](LICENSE).
