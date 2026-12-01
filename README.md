<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query PagerDuty Incidents, On-Call, Schedules and Services in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-pagerduty/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-pagerduty/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-pagerduty/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-pagerduty?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/pagerduty/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-pagerduty</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

PagerDuty incident management as SQL, read-only, through the
[PagerDuty REST API v2](https://developer.pagerduty.com/api-reference/): incidents with
time to acknowledge and resolve, each incident's timeline, alerts and notes, who is (or
was) on call, schedules and escalation chains, services and the business-service graph,
users and teams, deploys and other change events, maintenance windows, Analytics metrics
and the audit trail.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/pagerduty/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'pagerduty' AS pagerduty (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-pagerduty'
);

-- The incidents() result columns (binds only; create a pagerduty secret and
-- drop LIMIT 0 for rows)
SELECT incident_id, title, status, urgency, time_to_ack_seconds
FROM pagerduty.main.incidents()
LIMIT 0;

-- The oncalls() result columns (binds only; create a pagerduty secret and
-- drop LIMIT 0 for rows)
SELECT user_name, escalation_policy_name, escalation_level
FROM pagerduty.main.oncalls()
LIMIT 0;

-- High-urgency incidents and median time to resolve per service since
-- October
SELECT service, count(*) AS incidents,
  median(time_to_resolve_seconds) / 60 AS median_minutes_to_resolve
FROM pagerduty.main.incidents(with_timeline := true)
WHERE created_at >= TIMESTAMPTZ '2026-10-01' AND urgency = 'high'
GROUP BY service
ORDER BY incidents DESC;
```

## Documentation

- **[Orchard: Query PagerDuty Incidents, On-Call, Schedules and Services](https://query.farm/products/orchard/connectors/pagerduty/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/pagerduty/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (windows, chunking, offset-cap splitting, paging, backoff)
make test-sql                  # test/sql/pagerduty.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
