<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Bank of England Statistical Series in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-boe/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-boe/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-boe/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-boe?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/boe/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-boe</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker for Bank of England statistics. It exposes five typed SQL
functions that discover statistical series and retrieve observations with their original
periods, units and source metadata.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/boe/">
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

ATTACH 'boe' AS boe (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-boe@v0.2.0 vgi-boe-worker'
);

-- Find the Official Bank Rate series code in the curated list (no network
-- request)
SELECT series_code, title
FROM boe.main.datasets(query := 'bank rate')
ORDER BY series_code;

-- Discover BoE series examples
SELECT series_code, title
FROM boe.main.datasets(query := 'rate')
ORDER BY series_code;

-- Inspect BoE series metadata
SELECT series_code, title, frequency
FROM boe.main.series(
  ['IUDBEDR'],
  start_date := '2024-01-02',
  end_date := '2024-01-05'
)
ORDER BY series_code;
```

## Documentation

- **[Orchard: Query Bank of England Statistical Series](https://query.farm/products/orchard/connectors/boe/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/boe/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
