# ConceptNet 5.7, run locally

conceptnet_compose runs the [ConceptNet](https://conceptnet.io/) 5.7 REST API on your own machine with Docker Compose. It is for developers and researchers who want to query ConceptNet's commonsense knowledge graph (34 million edges, and Numberbatch word vectors for similarity) without depending on the public API at api.conceptnet.io.

ConceptNet itself is the work of Robyn Speer, Joshua Chin, Catherine Havasi and the other contributors to [commonsense/conceptnet5](https://github.com/commonsense/conceptnet5) ([Speer et al., 2017](https://arxiv.org/abs/1612.03975)). This repository only packages their API and their published data so they run in containers; it adds no knowledge of its own.

## Why this exists

The upstream [`conceptnet-deployment`](https://github.com/commonsense/conceptnet-deployment) repo targets AWS AMIs built with Packer and Puppet, and the [published Docker images](https://github.com/commonsense/conceptnet5/wiki/Docker) track ConceptNet 5.5.x. This stack runs the same official `conceptnet_web` API ([5.7.0 from PyPI](https://pypi.org/project/ConceptNet/) and the [GitHub source](https://github.com/commonsense/conceptnet5)) against a local PostgreSQL database loaded from the ConceptNet 5.7 assertions CSV.

## How it works

Three Docker services coordinate via an internal bridge network:

**postgres** — PostgreSQL with the `pgvector` extension, initialized with the official ConceptNet schema (edges, nodes, relations, sources, edges_gin, edge_features, ranked_features) plus an embeddings table with an HNSW index. Data persists in a named volume (~15GB with indexes).

**data-loader** — One-time job (Docker `tools` profile, not started by default). Downloads the ConceptNet 5.7 assertions CSV (~1.5GB compressed, ~9.5GB uncompressed) and loads all 34M+ edges into PostgreSQL at ~1,400 rows/sec. Takes 6–7 hours on typical hardware. A separate script (`load_embeddings.py`) loads Numberbatch vectors into the embeddings table (~4 minutes for 516K English concepts). Neither step needs to be repeated after the volume exists.

**api** — Runs `conceptnet_web.api` (cloned from the [official upstream repo](https://github.com/commonsense/conceptnet5) at build time) via Flask on port 8084. Database credentials are injected via environment variables. The `/relatedness` and `/related` endpoints additionally require `data/vectors/mini.h5` (an HDF5 file generated once from the downloaded Numberbatch text file — see below).

## Setup

### Prerequisites

- Docker 20.10+ and Docker Compose 2.0+
- 25GB free disk space (15GB database volume + 10GB raw data)
- 8GB+ RAM (PostgreSQL needs 4–6GB with the full dataset loaded)

### 1. Configure environment

```bash
cp .env.example .env
# Set POSTGRES_PASSWORD in .env
```

### 2. Start the database

```bash
docker-compose up -d postgres
docker-compose ps  # wait until postgres is healthy
```

### 3. Load data (one-time, ~7 hours)

```bash
# Load edges, nodes, and all schema tables
docker-compose run --rm data-loader python /app/loader-improved.py --yes

# Load Numberbatch embeddings into PostgreSQL (separate step, ~4 min)
docker-compose run --rm data-loader python3 /app/load_embeddings.py --yes
```

If the host is memory-constrained during embedding loading, add `--throttle=1.0`.

### 4. Generate vector file for similarity endpoints (optional)

The `/relatedness` and `/related` endpoints require `data/vectors/mini.h5`. Generate it once from the already-downloaded Numberbatch text file:

```bash
pip install pandas tables numpy
python generate_vectors.py
```

The file is mounted into the API container at `/app/data/vectors/mini.h5`. Restart the API after generating it.

### 5. Start the API

```bash
docker-compose up -d api
curl http://localhost:8084/
```

### 6. Check it works

```bash
curl "http://localhost:8084/c/en/dog?limit=2"
```

The answer is JSON-LD listing edges that start or end at `/c/en/dog`. To exercise every endpoint, run the test script from the host (it needs the `conceptnet5` and `requests` packages):

```bash
pip install conceptnet5 requests
python test_api.py --url http://localhost:8084
```

`validate.sh` checks the setup before you start (Docker, Docker Compose, `.env`, the compose file and the service files).

## Telemetry

The API service is instrumented with [OpenTelemetry](https://opentelemetry.io/) (`services/api/telemetry.py`): it sends traces and logs over OTLP gRPC to `OTEL_EXPORTER_OTLP_ENDPOINT`. Set that variable in `.env` to your own collector. The default in `.env.example` and `docker-compose.yml` is an address on a private network that other machines won't reach.

## API endpoints

| Endpoint | Description |
|---|---|
| `GET /` | API info |
| `GET /c/{lang}/{term}` | Edges for a concept (e.g. `/c/en/dog`) |
| `GET /query` | Filter edges by `start`, `end`, `node`, `rel`, `minWeight` |
| `GET /uri` | Standardize a URI |
| `GET /search` | Search concepts |
| `GET /relatedness` | Cosine similarity between two concepts (requires HDF5 file) |
| `GET /related` | Nearest neighbors by vector similarity (requires HDF5 file) |

Parameters accept full URIs (`/c/en/dog`, `/r/IsA`) or bare terms (`dog`, `IsA`) — the API adds prefixes automatically.

## Triage

**API container exits immediately**

```bash
docker-compose logs api --tail 50
```
Most common cause: database not yet healthy when the API started. Restart: `docker-compose restart api`.

**Queries return no results**

The database may not be fully loaded. Check row counts:

```bash
docker exec conceptnet-db psql -U conceptnet conceptnet5 -c "
SELECT
  (SELECT COUNT(*) FROM edges) as edges,
  (SELECT COUNT(*) FROM nodes) as nodes,
  (SELECT COUNT(*) FROM relations) as relations,
  (SELECT COUNT(*) FROM embeddings) as embeddings;"
```

Expected when fully loaded: ~34M edges, ~30M nodes, 50 relations, 516K embeddings.

**`/relatedness` or `/related` returns an error**

These endpoints require `data/vectors/mini.h5`. If the file does not exist, run `generate_vectors.py` as described above, then `docker-compose restart api`.

**Data loader OOM**

Reduce `BATCH_SIZE` in `services/data-loader/config.py` (default: 10000). For embeddings, use `--throttle=1.0`.

**Slow queries**

Verify indexes were created:

```bash
docker exec conceptnet-db psql -U conceptnet conceptnet5 \
  -c "SELECT tablename, indexname FROM pg_indexes WHERE schemaname = 'public';"
```

The most important indexes are on `edges` (start_uri, end_uri, relation_id) and the HNSW index on `embeddings`.

**Rebuild API after code changes**

```bash
docker-compose up -d --build api
```

## Data management

```bash
# Backup
docker exec conceptnet-db pg_dump -U conceptnet conceptnet5 > backup.sql

# Restore
docker exec -i conceptnet-db psql -U conceptnet conceptnet5 < backup.sql

# Full reset (deletes all loaded data)
docker-compose down -v
```

## References

- [ConceptNet 5 data downloads](https://conceptnet.io/)
- [conceptnet5 GitHub](https://github.com/commonsense/conceptnet5)
- [Numberbatch embeddings](https://github.com/commonsense/conceptnet-numberbatch)

## Contributing

Issues and pull requests are welcome at [tinkermonkey/conceptnet_compose](https://github.com/tinkermonkey/conceptnet_compose/issues). `python test_api.py` against a loaded stack is the check to run before sending a change. Questions about ConceptNet's data or API belong upstream at [commonsense/conceptnet5](https://github.com/commonsense/conceptnet5).

## License

This repository has no license yet, so its own files (the compose file, Dockerfiles and scripts) carry no grant of reuse until one is added. ConceptNet's data, which the loader downloads, is published by its authors under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) and needs that attribution wherever you use it; see [conceptnet.io](https://conceptnet.io/) and the upstream repository for the terms of their code.
