Infrastructure — Docker Compose, Observability & Helm
==============================================================

.. note::

   This document describes the **OpenZync backend infrastructure** as deployed
   via ``docker-compose.backend.yml`` and the Kubernetes Helm chart.  All paths
   are relative to ``openzync-core/infra/`` unless otherwise noted.

   Runtime configuration comes from ``OZ_*`` environment variables (``.env``
   via ``env_file``); per-user configuration lives in the database.  See
   :ref:`configuration-and-secrets` in :doc:`/domains/core`.

.. contents:: Sections
   :local:
   :depth: 3
   :class: this-will-duplicate-information-and-it-is-still-useful-here

Quick Start
-----------

Bring up the entire stack from a cold start::

   # 1. Generate required secrets (or populate from infra/.env.example)
   export POSTGRES_PASSWORD=$(openssl rand -base64 32)
   export OZ_SECRET_KEY=$(python -c "import secrets; print(secrets.token_urlsafe(48))")

   # 2. Start all services (local-db brings up the profile-gated postgres)
   docker compose -f infra/docker-compose.backend.yml --profile local-db up -d

   # 3. Tail logs until the bootstrap sequence completes
   docker compose -f infra/docker-compose.backend.yml logs -f

   # With observability (optional):
   docker compose -f infra/docker-compose.backend.yml --profile observability up -d

The api service is available at ``http://localhost:8000`` once the bootstrap
sequence completes (~60s on a cold start).

---

Docker Compose Backend Stack
----------------------------

The compose file at ``infra/docker-compose.backend.yml`` defines the backend
services across Docker Compose profiles.

**Default profile** (always on)::

   api, worker, redis, falkordb, ollama

**Profiles**::

   --profile local-db        postgres, postgres-init, postgres-migrate,
                             minio, minio-init
   --profile migrate         migrate (external-DB one-shot)
   --profile alt-graph       surrealdb
   --profile observability   prometheus, grafana, alloy

Service Graph
~~~~~~~~~~~~~

The boot sequence is enforced by ``depends_on`` conditions::

   postgres ─► postgres-init ─► postgres-migrate   (--profile local-db)
   redis (service_healthy) ──┐
   falkordb, ollama (service_started) ──► api, worker

Phases at a glance:

#. **Postgres starts** (``--profile local-db`` only).  ``postgres`` boots
   with pgvector and becomes healthy via ``pg_isready``.
#. **DB users + least-privilege roles.**  ``postgres-init`` creates the
   ``openzync`` database, ``openzync_migrator`` (DDL), and ``openzync_app``
   (CRUD) roles (one-shot, ``service_completed_successfully`` gate).
#. **Migrations.**  ``postgres-migrate`` runs ``alembic upgrade head``
   with ``env_file: ../.env``; ``entrypoint_migrate.sh`` fail-fasts when
   neither ``OZ_DATABASE_URL`` nor ``DATABASE_URL`` is set.
#. **api + worker start.**  Both take plain ``.env`` via ``env_file`` and
   fail fast on missing ``OZ_DATABASE_URL`` / ``OZ_SECRET_KEY``.  They
   depend on ``redis: service_healthy``; ``falkordb``/``ollama`` are
   ``service_started`` start-order only — aux outages degrade (logged,
   ``/ready`` reports), never block boot.

Logging defaults (all services)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: yaml

   driver: json-file
   options:
     max-size: "10m"
     max-file: "3"

All restart-loop services use ``restart: unless-stopped``.

Named Volumes
~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1

   * - Volume
     - Purpose
     - Mount points
   * - ``postgres-data``
     - Postgres data directory
     - ``/var/lib/postgresql/data``
   * - ``redis-data``
     - Redis persistence
     - ``/data``
   * - ``ollama-data``
     - LLM model storage
     - ``/root/.ollama``
   * - ``minio-blob-data``
     - Blob storage objects
     - ``/data``
   * - ``falkordb-data``
     - FalkorDB data
     - ``/data``
   * - ``surrealdb-data``
     - SurrealDB data (alt-graph profile)
     - ``/data``
   * - ``prometheus-data`` / ``grafana-data``
     - Observability storage
     - service data paths

Services — Default Profile
~~~~~~~~~~~~~~~~~~~~~~~~~~

postgres
""""""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Image
     - ``pgvector/pgvector:pg15``
   * - Container name
     - ``openzync-postgres``
   * - Ports
     - ``127.0.0.1:5432:5432``
   * - Restart
     - ``unless-stopped``

.. list-table:: Environment
   :header-rows: 1

   * - Variable
     - Source / Default
     - Purpose
   * - ``POSTGRES_PASSWORD``
     - **REQUIRED** on first boot
     - Superuser password
   * - ``POSTGRES_USER``
     - ``postgres``
     - Superuser name
   * - ``POSTGRES_DB``
     - ``postgres``
     - Initial database

.. list-table:: Volumes
   :header-rows: 1

   * - Host/Volume
     - Mount
   * - ``postgres-data``
     - ``/var/lib/postgresql/data``

Healthcheck via ``pg_isready -U postgres -d postgres`` (interval 5s).

postgres-init
"""""""""""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Image
     - ``pgvector/pgvector:pg15``
   * - Container name
     - ``openzync-postgres-init``
   * - Depends on
     - ``postgres: service_healthy``
   * - Restart
     - ``no`` (one-shot bootstrap)
   * - Entrypoint
     - ``/bin/bash /init_postgres.sh``

Creates the ``openzync`` database and two least-privilege roles:

* ``openzync_migrator`` — DDL (used by Alembic)
* ``openzync_app`` — CRUD (used by api + worker at runtime)

Passwords come from ``POSTGRES_MIGRATOR_PASSWORD`` /
``POSTGRES_APP_PASSWORD`` when set, otherwise auto-generated; the script
prints an export snippet for ``.env`` and writes a container-local
credentials copy (mode 0600).

.. list-table:: Environment
   :header-rows: 1

   * - Variable
     - Source / Default
     - Purpose
   * - ``POSTGRES_HOST``
     - ``postgres``
     - Hostname of the postgres container
   * - ``POSTGRES_PORT``
     - ``5432``
     - Postgres port
   * - ``DB_NAME``
     - ``openzync``
     - Target database name
   * - ``POSTGRES_SUPERUSER_PASSWORD``
     - ``${POSTGRES_PASSWORD}``
     - Superuser password (env-provided; optional, auto-rotates if absent)

postgres-migrate
""""""""""""""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Build context
     - ``..`` (monolith root)
   * - Dockerfile
     - ``services/api/Dockerfile``
   * - Image tag
     - ``openzync-api:latest``
   * - Container name
     - ``openzync-postgres-migrate``
   * - Depends on
     - ``postgres-init: service_completed_successfully``
   * - Restart
     - ``no`` (one-shot migration)
   * - Entrypoint
     - ``/bin/sh /entrypoint_migrate.sh``
   * - Command
     - ``alembic upgrade head``

The migration container reads ``OZ_DATABASE_URL`` from ``env_file: ../.env``
(use the migrator URL here — DDL user — not the app URL the api/worker use);
``entrypoint_migrate.sh`` fail-fasts when neither ``OZ_DATABASE_URL`` nor
``DATABASE_URL`` is set.

api
"""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Build context
     - ``..``
   * - Dockerfile
     - ``services/api/Dockerfile``
   * - Image
     - ``ghcr.io/rohnsha0/openzync/api:latest``
   * - Container name
     - ``openzync-api``
   * - Depends on
     - ``redis: service_healthy``; ``falkordb``/``ollama``: ``service_started``
   * - Ports
     - ``127.0.0.1:8000:8000``
   * - Restart
     - ``unless-stopped``

.. list-table:: Resource limits
   :header-rows: 1

   * - Limit
     - Value
   * - CPU limit
     - 1 core
   * - CPU reservation
     - 0.5 cores
   * - Memory limit
     - 2 GB
   * - Memory reservation
     - 1 GB

.. list-table:: Environment
   :header-rows: 1

   * - Variable
     - Source
     - Purpose
   * - ``OZ_DATABASE_URL`` / ``OZ_SECRET_KEY``
     - ``../.env`` (``env_file``)
     - Required; entrypoint fail-fasts when unset
   * - ``UVICORN_WORKERS``
     - ``1``
     - Uvicorn worker processes (entrypoint handles the rest)

The entrypoint (``/entrypoint_api.sh``, baked into the image) fail-fasts
when ``OZ_DATABASE_URL`` / ``OZ_SECRET_KEY`` are unset, logs a redacted
summary, then ``exec``\ s uvicorn so the process becomes PID 1 and receives
signals directly.  All config arrives via the environment — no sidecars, no
rendered secret files.

worker
""""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Build context
     - ``..``
   * - Dockerfile
     - ``services/worker/Dockerfile``
   * - Image
     - ``ghcr.io/rohnsha0/openzync/worker:latest``
   * - Container name
     - ``openzync-worker``
   * - Depends on
     - ``redis: service_healthy``; ``falkordb``/``ollama``: ``service_started``
   * - Restart
     - ``unless-stopped``

.. list-table:: Resource limits
   :header-rows: 1

   * - Limit
     - Value
   * - CPU limit
     - 0.5 cores
   * - Memory limit
     - 1 GB

Same pattern as the api service: the entrypoint (``/entrypoint_worker.sh``)
fail-fasts on missing ``OZ_DATABASE_URL`` / ``OZ_SECRET_KEY``, then
``exec``\ s ``python -m services.worker.worker``.

redis
"""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Image
     - ``redis:7-alpine``
   * - Container name
     - ``openzync-redis``
   * - Ports
     - ``127.0.0.1:6379:6379``
   * - Restart
     - ``unless-stopped``

.. list-table:: Volumes
   :header-rows: 1

   * - Volume
     - Mount
   * - ``redis-data``
     - ``/data``

Healthcheck via ``redis-cli PING`` (interval 5s).

Services — LLM Profile
~~~~~~~~~~~~~~~~~~~~~~

ollama
""""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Profile
     - ``llm``
   * - Image
     - ``ollama/ollama:latest``
   * - Ports
     - ``11434:11434``
   * - Restart
     - ``unless-stopped``

Services — Observability Profile
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

prometheus
""""""""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Profile
     - ``observability``
   * - Image
     - ``prom/prometheus:v2.53.0``
   * - Ports
     - ``9090:9090``
   * - Restart
     - ``unless-stopped``

.. list-table:: Volumes
   :header-rows: 1

   * - Host/Volume
     - Mount
     - Mode
   * - ``./prometheus``
     - ``/etc/prometheus``
     - ro
   * - ``prometheus-data``
     - ``/prometheus``
     - rw

The ``extra_hosts`` entry ``host.docker.internal:host-gateway`` allows the
scrape target to reach the host's api port (``host.docker.internal:8000``).

grafana
"""""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Profile
     - ``observability``
   * - Image
     - ``grafana/grafana:11.0.0``
   * - Ports
     - ``127.0.0.1:3000:3000``
   * - Restart
     - ``unless-stopped``

.. list-table:: Environment
   :header-rows: 1

   * - Variable
     - Value
     - Purpose
   * - ``GF_AUTH_ANONYMOUS_ENABLED``
     - ``"true"``
     - Allow unauthenticated access (dev only)
   * - ``GF_AUTH_ANONYMOUS_ORG_ROLE``
     - ``"Viewer"``
     - Read-only role for anonymous users
   * - ``GF_SECURITY_ADMIN_PASSWORD``
     - ``admin``
     - Admin password (dev only)

.. list-table:: Volumes
   :header-rows: 1

   * - Host/Volume
     - Mount
     - Mode
   * - ``./grafana/datasources``
     - ``/etc/grafana/provisioning/datasources``
     - ro
   * - ``./grafana/dashboards``
     - ``/etc/grafana/provisioning/dashboards``
     - ro

alloy
"""""

.. list-table::
   :header-rows: 1

   * - Attribute
     - Value
   * - Profile
     - ``observability``
   * - Image
     - ``grafana/alloy:latest``
   * - Ports
     - ``4317:4317`` (OTLP gRPC), ``12345:12345`` (HTTP admin)
   * - Restart
     - ``unless-stopped``
   * - Command
     - ``run --server.http.listen-addr=0.0.0.0:12345 /etc/alloy/config.alloy``

.. list-table:: Volumes
   :header-rows: 1

   * - Host/Volume
     - Mount
     - Mode
   * - ``./alloy``
     - ``/etc/alloy``
     - ro

---

Environment Variables
---------------------

Bootstrap Environment
~~~~~~~~~~~~~~~~~~~~~

All runtime ``Settings`` are read from the deployment environment
(``OZ_*`` vars, ``.env`` via ``env_file``).  Per-user configuration lives in
``users.config_override`` — see :ref:`configuration-and-secrets`.

.. list-table:: Required environment variables
   :header-rows: 1

   * - Variable
     - Required
     - Purpose
     - Generation
   * - ``OZ_DATABASE_URL``
     - Yes
     - PostgreSQL connection string (``postgresql+asyncpg://``)
     - set in ``.env`` (see ``postgres-init`` export snippet)
   * - ``OZ_REDIS_URL``
     - Yes
     - Redis connection string
     - ``redis://redis:6379/0`` in compose
   * - ``POSTGRES_PASSWORD``
     - Yes (first boot)
     - Postgres superuser password for cluster init
     - ``openssl rand -base64 32``
   * - ``OZ_SECRET_KEY``
     - Yes
     - JWT signing and app crypto operations
     - ``python -c "import secrets; print(secrets.token_urlsafe(48))"``

.. list-table:: Optional environment variables
   :header-rows: 1

   * - Variable
     - Default
     - Purpose
   * - ``OZ_ENVIRONMENT``
     - ``development``
     - Deployment environment label
   * - ``OZ_CORS_ORIGINS``
     - ``http://localhost:3000``
     - Comma-separated CORS allowed origins
   * - ``OZ_LOG_LEVEL``
     - ``INFO``
     - Log verbosity (DEBUG, INFO, WARNING, ERROR)
   * - ``OZ_MAX_WORKERS``
     - ``4``
     - Uvicorn worker count
   * - ``OZ_JWT_ACCESS_TOKEN_TTL_MINUTES``
     - ``30``
     - JWT access token expiry
   * - ``OZ_JWT_REFRESH_TOKEN_TTL_DAYS``
     - ``7``
     - JWT refresh token expiry
   * - ``OZ_PROMETHEUS_URL``
     - ``http://prometheus:9090``
     - Prometheus remote write endpoint
   * - ``OZ_FALKORDB_URL``
     - ``redis://redis:6379``
     - FalkorDB connection string
   * - ``OZ_FALKORDB_MAX_CONNECTIONS``
     - ``20``
     - FalkorDB connection pool size
   * - ``OZ_FALKORDB_SOCKET_TIMEOUT``
     - ``30``
     - FalkorDB socket timeout (seconds)
   * - ``OZ_RATE_LIMIT_IP_MAX``
     - ``10``
     - Max requests per IP per window
   * - ``OZ_RATE_LIMIT_WINDOW_SEC``
     - ``60``
     - Rate limit time window (seconds)
   * - ``OZ_HOSTS_ALLOWED``
     - ``localhost:8000``
     - Space-separated allowed Host header values
   * - ``OZ_PROMPT_CACHING_ENABLED``
     - ``true``
     - Enable Anthropic prompt caching
   * - ``OZ_PROMPT_CACHING_ANTHROPIC_MIN_TOKENS``
     - ``1024``
     - Minimum tokens to trigger caching
   * - ``OZ_PROMPT_CACHING_ANTHROPIC_TTL``
     - ``5m``
     - Prompt cache TTL

Bootstrap Scripts
-----------------

``scripts/init_postgres.sh``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Idempotent one-shot bootstrap for PostgreSQL.  Triggered by the
``postgres-init`` Compose service.  Flow:

#. Waits for postgres to be reachable (``pg_isready``, max 60 attempts / 2s).
#. If ``POSTGRES_SUPERUSER_PASSWORD`` is set, uses it as-is (no rotation).
   Otherwise, auto-generates a 32-byte base64 password and rotates the
   postgres superuser.
#. Always generates fresh 32-byte base64 passwords for ``openzync_migrator``
   and ``openzync_app`` (rotation-friendly).
#. Checks if the ``openzync`` database already exists.
#. Rotates superuser password if auto-generated.
#. Creates the ``openzync`` database (first run only).
#. Creates or alters ``openzync_migrator`` and ``openzync_app`` roles.
#. Applies GRANTs:
   * Migrator: ``ALL ON DATABASE``, ``ALL ON SCHEMA public``, default
     privileges on tables and sequences.
   * App: ``CONNECT``, ``USAGE``, ``SELECT/INSERT/UPDATE/DELETE`` on all
     tables, ``USAGE/SELECT`` on all sequences, plus default privileges
     **for objects created by the migrator role**.
#. Writes a container-local credentials JSON (mode 0600, built safely via
   Python ``os.open`` with atomically-set mode) and prints an export
   snippet for ``.env``.
#. Clears all passwords from shell memory (``unset``).

``scripts/entrypoint_api.sh``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Runs as PID 1 in the ``api`` container.  All config arrives via the
environment (compose ``env_file: ../.env`` plus direct ``OZ_*`` entries) —
no sidecars, no rendered secret files.  Flow:

#. Fail-fasts when ``OZ_DATABASE_URL`` / ``OZ_SECRET_KEY`` are unset.
#. Logs a redacted ``DATABASE_URL`` summary.
#. ``exec``\ s ``uvicorn services.api.asgi:app`` — becomes PID 1.

``scripts/entrypoint_worker.sh``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Same pattern: fail-fasts on missing ``OZ_DATABASE_URL`` / ``OZ_SECRET_KEY``,
then ``exec``\ s ``python -m services.worker.worker`` as PID 1.

``scripts/entrypoint_migrate.sh``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Runs as PID 1 in the ``postgres-migrate`` container.  Reads
``DATABASE_URL`` / ``OZ_DATABASE_URL`` straight from the environment
(compose ``env_file: ../.env``) and fail-fasts when neither is set.  Use
the migrator URL here (DDL user), not the app URL.  ``exec``\ s the CMD
(typically ``alembic upgrade head``).

---

NGINX Configuration
-------------------

The ``infra/nginx/`` directory contains:

* ``nginx.conf`` — base configuration (tracked in git)
* ``templates/openzync.conf`` — HTTP reverse proxy **template** (tracked in git,
  must be manually copied to ``conf.d/`` to activate)
* ``templates/openzync.ssl.conf`` — HTTPS reverse proxy **template** with
  Cloudflare origin certificate (tracked in git, requires origin certs in
  ``/etc/nginx/certs/`` to activate)
* ``conf.d/`` — active site configs bind-mounted into the nginx container.
  **Not deployed by CI.**  Contents managed manually by the admin.

.. important::

   The ``templates/`` directory contains reference site configs.  CI never
   writes to ``conf.d/`` — doing so would recreate directory inodes and break
   the Docker bind mount (see :ref:`nginx-bind-mount-stale` below).  To
   activate a config for the first time::

      cp infra/nginx/templates/openzync.conf infra/nginx/conf.d/
      docker restart infra-nginx-1

Base Configuration (nginx.conf)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: nginx

   user nginx;
   worker_processes auto;
   worker_connections 1024;
   client_max_body_size 10M;

Features:

* ``worker_processes auto`` — lets nginx scale to available CPU cores.
* ``sendfile``, ``tcp_nopush``, ``tcp_nodelay`` — optimised file serving and
  latency.
* ``server_tokens off`` — hides nginx version from response headers.
* ``gzip`` enabled for text content types (JSON, JS, CSS, SVG) with
  compression level 6 and minimum length 256 bytes.
* Custom ``main_ext`` log format includes ``$http_x_forwarded_for`` and
  ``$request_id``.

HTTP Proxy (openzync.conf)
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: nginx

   server {
       listen 80;
       server_name _;   # Responds on any IP/domain

       set $api_upstream "http://api:8000";
       set $frontend_upstream "http://frontend:3000";

       location /v1/ { proxy_pass $api_upstream; ... }
       location /docs { proxy_pass $api_upstream/docs; ... }
       location /openapi.json { proxy_pass $api_upstream/openapi.json; ... }
       location /health { access_log off; proxy_pass $api_upstream; ... }
       location / { proxy_pass $frontend_upstream; ... }
   }

Routing:

* ``/v1/*``, ``/docs``, ``/openapi.json``, ``/health`` → FastAPI backend
  (api:8000)
* All other routes → Next.js frontend (frontend:3000)

Important: ``proxy_pass`` uses **variables** (``$api_upstream``,
``$frontend_upstream``) so nginx re-resolves DNS at runtime.  Fixed-string
``proxy_pass`` resolves once at startup and caches the IP forever — container
IP changes after redeploy would cause 502 errors.

The resolver is set to ``127.0.0.11`` (Docker's embedded DNS) with
``valid=10s``.

The ``/v1/`` location is configured for WebSocket upgrades (``proxy_http_version
1.1``, ``proxy_set_header Upgrade $http_upgrade``, ``Connection "upgrade"``)
to support SSE streaming from the API.

HTTPS Proxy (openzync.ssl.conf)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Same routing as the HTTP config, but:

* Listens on port 443 with SSL.
* Uses Cloudflare Origin Certificate from ``/etc/nginx/certs/``.
* TLSv1.2 and TLSv1.3 only, with a curated cipher suite.
* Includes ``Strict-Transport-Security`` header (max-age 31536000).

```{note}
The SSL server block is only activated when a domain name is configured
(currently ``app.openzync.tech``).  To use it, deploy the Cloudflare Origin CA
certificate and key to ``/etc/nginx/certs/`` on the host.
```

---

Observability Stack
-------------------

Prometheus
~~~~~~~~~~

Configuration: ``infra/prometheus/prometheus.yml``

.. code-block:: yaml

   global:
     scrape_interval: 15s
     evaluation_interval: 15s

   scrape_configs:
     - job_name: "openzync-api"
       metrics_path: /metrics
       static_configs:
         - targets: ["host.docker.internal:8000"]
           labels:
             job: "openzync-api"

Scrapes the API's ``/metrics`` endpoint (FastAPI + Prometheus metrics) every
15 seconds.  Uses ``host.docker.internal`` to reach the host from a container
on Docker Desktop (macOS/Windows).  On Linux, change the target to
``api:8000``.

Grafana
~~~~~~~

Datasource provisioning file: ``infra/grafana/datasources/alloy.yaml``

.. code-block:: yaml

   datasources:
     - name: Prometheus
       type: prometheus
       url: http://prometheus:9090
       access: proxy
       isDefault: true
       editable: false

Dashboard provisioning file: ``infra/grafana/dashboards/dashboards.yaml``

.. code-block:: yaml

   providers:
     - name: "OpenZync"
       folder: "OpenZync"
       type: file
       options:
         path: /etc/grafana/provisioning/dashboards

The auto-loaded dashboard is ``OpenZync-overview.json``
(``infra/grafana/dashboards/OpenZync-overview.json``), which includes:

.. list-table:: Dashboard panels
   :header-rows: 1

   * - Panel
     - Type
     - Description
   * - API Request Rate & Error Rate
     - Time series
     - HTTP request rate by status code, with a 5xx error rate overlay
   * - Context Latency Percentiles
     - Time series
     - p50, p95, p99 latency for warm/cold context retrieval
   * - Worker Queue Depth
     - Time series
     - High- and low-priority ARQ queue depths
   * - LLM Token Usage
     - Bar chart
     - Cumulative token consumption by model
   * - Graph Node Growth
     - Time series
     - Total knowledge graph node count
   * - Service Health
     - Row + Stat panels
     - Up/down status for API, Worker, MCP, PostgreSQL, Redis, FalkorDB

In production, point the Grafana datasource to Mimir (metrics), Tempo (traces),
and Loki (logs) instead of the local Prometheus.

Grafana Alloy
~~~~~~~~~~~~~

Configuration: ``infra/alloy/config.alloy``

Alloy runs as an OpenTelemetry collector.  In development mode, it scrapes
the API's ``/metrics`` endpoint and performs a Prometheus remote write to the
local Prometheus instance:

.. code-block:: alloy

   prometheus.scrape "openzync_api" {
     targets = [
       { __address__ = "host.docker.internal:8000", job = "openzync-api" },
     ]
     scrape_interval = "15s"
     metrics_path    = "/metrics"
     forward_to      = [prometheus.remote_write.default.receiver]
   }

   prometheus.remote_write "default" {
     endpoint {
       url = "http://prometheus:9090/api/v1/write"
     }
   }

In production, Alloy is the single ingestion point for:

* **Metrics** — scraped from api/worker and remote-written to Mimir.
* **Logs** — collected from container stdout and forwarded to Loki.
* **Traces** — received via OTLP gRPC on port 4317 and forwarded to Tempo.

Alloy exposes a health/administration interface on port 12345.

---

Helm Chart
----------

Structure
~~~~~~~~~

The Helm chart is at ``infra/helm/openzync/``::

   helm/openzync/
   ├── Chart.yaml
   ├── values.yaml
   └── templates/
       ├── _helpers.tpl
       ├── configmap.yaml
       ├── deployment-api.yaml
       ├── deployment-worker.yaml
       ├── hpa.yaml
       ├── ingress.yaml
       ├── pvc.yaml
       ├── secret.yaml
       └── service.yaml

Chart.yaml
~~~~~~~~~~

.. code-block:: yaml

   apiVersion: v2
   name: openzync
   description: OpenZync — Long-term memory for AI agents (Helm chart)
   type: application
   version: 0.1.0
   appVersion: "1.0.0"
   kubeVersion: ">=1.25.0-0"
   home: https://openzync.tech

values.yaml (Key Sections)
~~~~~~~~~~~~~~~~~~~~~~~~~~

API service
"""""""""""

.. code-block:: yaml

   api:
     replicaCount: 2
     image:
       repository: openzync-api
       tag: latest
     containerPort: 8000
     autoscaling:
       enabled: true
       minReplicas: 2
       maxReplicas: 10
       targetCPUUtilizationPercentage: 70
       targetMemoryUtilizationPercentage: 80
     ingress:
       enabled: false
       host: api.openzync.tech
       tls:
         enabled: true
         secretName: openzync-tls

Worker service
""""""""""""""

.. code-block:: yaml

   worker:
     replicaCount: 1
     image:
       repository: openzync-worker
       tag: latest
     autoscaling:
       enabled: true
       minReplicas: 1
       maxReplicas: 5
       targetCPUUtilizationPercentage: 75

PostgreSQL
""""""""""

.. code-block:: yaml

   postgresql:
     enabled: true
     image: pgvector/pgvector:pg15
     database: openzync
     persistence:
       enabled: true
       size: 20Gi

Redis
"""""

.. code-block:: yaml

   redis:
     enabled: true
     image: redis:7-alpine
     persistence:
       enabled: true
       size: 5Gi

Application config
""""""""""""""""""

.. code-block:: yaml

   config:
     llmBackend: "ollama"
     llmModel: "llama3.2:3b"
     embeddingDim: 768
     graphBackend: "postgres"
     otlpEndpoint: "http://alloy:4317"

Secrets
"""""""

.. code-block:: yaml

   secrets:
     databaseUrl: ""
     redisUrl: ""
     secretKey: ""
     openaiApiKey: ""
     # ...

Secrets are not inlined in values.yaml; they are injected via ``--set``, an
external values file, or the ``external-secrets`` operator.

Templates
~~~~~~~~~

``_helpers.tpl`` — defines ``openzync.name``, ``openzync.fullname``,
``openzync.labels``, and ``openzync.selectorLabels``.

``configmap.yaml`` — creates a ConfigMap with non-sensitive configuration:
``OZ_ENVIRONMENT``, ``OZ_LOG_LEVEL``, ``OZ_LLM_BACKEND``, ``OZ_LLM_MODEL``,
``OZ_EMBEDDING_DIM``, ``OZ_GRAPH_BACKEND``, JWT TTLs, rate limits, CORS
origins, and OTLP endpoint.

``secret.yaml`` — conditionally creates a Secret for sensitive values (set
via ``.Values.secrets.*``):
``OZ_DATABASE_URL``, ``OZ_REDIS_URL``, ``OZ_FALKORDB_URL``, ``OZ_SECRET_KEY``,
``OPENAI_API_KEY``, ``OPENROUTER_API_KEY``, ``ANTHROPIC_API_KEY``.

``deployment-api.yaml`` — api Deployment with:
* ConfigMap and optional Secret injected as environment.
* Liveness probe: ``GET /health`` on port 8000.
* Readiness probe: ``GET /ready`` on port 8000.

``deployment-worker.yaml`` — worker Deployment with:
* Liveness probe: Python command that pings Redis (``redis.from_url(...).ping()``).
* No readiness probe (worker is a queue consumer, not an HTTP service).

``hpa.yaml`` — HorizontalPodAutoscaler for api (CPU + memory) and worker
(CPU only).  Conditional on ``.Values.api.autoscaling.enabled`` /
``.Values.worker.autoscaling.enabled``.

``service.yaml`` — ClusterIP service on port 80 → ``api.containerPort``.

``ingress.yaml`` — Ingress resource with optional cert-manager TLS annotation.
Conditional on ``.Values.api.ingress.enabled``.

``pvc.yaml`` — PersistentVolumeClaim for PostgreSQL and Redis.  Conditional
on ``.Values.postgresql.persistence.enabled`` /
``.Values.redis.persistence.enabled``.

Deploying with Helm
~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   # Package the chart
   helm package infra/helm/openzync/

   # Deploy with inline secrets
   helm upgrade --install openzync infra/helm/openzync/ \
     --set secrets.databaseUrl="postgresql+asyncpg://..." \
     --set secrets.redisUrl="redis://..." \
     --set secrets.secretKey="<your-secret-key>" \
     --set secrets.openaiApiKey="<key>" \
     --set config.llmBackend="openai" \
     --set config.llmModel="gpt-4o"

   # Deploy with a custom values file
   helm upgrade --install openzync infra/helm/openzync/ \
     -f my-production-values.yaml

   # Enable ingress with TLS
   helm upgrade --install openzync infra/helm/openzync/ \
     --set api.ingress.enabled=true \
     --set api.ingress.host="api.openzync.tech"

---

Makefile Targets
----------------

The ``Makefile`` at the monolith root provides the following infrastructure-
related targets:

.. list-table:: Makefile infrastructure targets
   :header-rows: 1

   * - Target
     - Command
     - Purpose
   * - ``make dev``
     - ``uvicorn services.api.asgi:app --reload --port 8000``
     - Start the API server locally (hot-reload)
   * - ``make docker-up``
     - ``docker compose -f infra/docker-compose.backend.yml up -d``
     - Start all backend infrastructure containers
   * - ``make docker-down``
     - ``docker compose -f infra/docker-compose.backend.yml down``
     - Stop infrastructure containers
   * - ``make docker-logs``
     - ``docker compose -f infra/docker-compose.backend.yml logs -f``
     - Tail logs from all containers
   * - ``make docker-reset``
     - ``docker compose -f infra/docker-compose.backend.yml down -v && up -d``
     - Full reset (removes volumes, including Postgres data)
   * - ``make migrate``
     - ``alembic upgrade head``
     - Apply pending Alembic migrations (local, not inside Docker)
   * - ``make migrate-check``
     - ``alembic check``
     - Check if migrations are up-to-date
   * - ``make migrate-new``
     - ``alembic revision --autogenerate -m "<name>"``
     - Auto-generate a new migration revision
   * - ``make migrate-downgrade``
     - ``alembic downgrade -1``
     - Roll back the last migration
   * - ``make install``
     - ``pip install -e ".[dev]" && pre-commit install``
     - Install dev dependencies and pre-commit hooks
   * - ``make lint``
     - ``ruff check . && ruff format --check .``
     - Run ruff linter and formatter check
   * - ``make lint-fix``
     - ``ruff check --fix . && ruff format .``
     - Auto-fix lint issues and format
   * - ``make test``
     - ``pytest tests/unit/ -v``
     - Run unit tests only
   * - ``make test-all``
     - ``pytest tests/ -v``
     - Run all tests (unit + integration + security)
   * - ``make test-coverage``
     - ``pytest tests/unit/ --cov=... --cov-report=term --cov-report=html``
     - Run unit tests with coverage report
   * - ``make test-integration``
     - ``pytest tests/integration/ -v --timeout=60``
     - Run integration tests (requires running services)
   * - ``make benchmark``
     - ``pytest tests/benchmarks/ --run-benchmark -v``
     - Run LongMemEval benchmarks
   * - ``make docs-build``
     - ``sphinx-build -b html docs/ docs/_build/html``
     - Build Sphinx documentation
   * - ``make docs-watch``
     - ``sphinx-autobuild docs/ docs/_build/html --port 8600``
     - Serve docs with live-reload on port 8600
   * - ``make clean``
     - ``find ... -delete; rm -rf .pytest_cache ...``
     - Remove build artefacts and cache directories

---

Production Considerations
-------------------------

Secrets
~~~~~~~

* Treat ``.env`` as the secret: it carries ``OZ_SECRET_KEY`` and
  ``OZ_DATABASE_URL``.  Back it up; losing ``OZ_SECRET_KEY`` makes stored
  webhook secrets undecryptable (re-create the webhooks' secrets).
* Rotate ``OZ_SECRET_KEY`` via the decrypt-only ``OZ_SECRET_KEY_PREVIOUS``
  window — see :doc:`/guides/rotating-keys`.

Networking
~~~~~~~~~~

* Switch NGINX scrape target to ``api:8000`` (internal Docker DNS) instead of
  ``host.docker.internal``.
* Configure proper DNS and TLS certificates for the NGINX SSL server block.

Observability
~~~~~~~~~~~~~

* Replace the dev-mode Prometheus + Grafana with a production observability
  stack: **Mimir** (metrics), **Tempo** (traces), **Loki** (logs).
* Configure Alloy as the single OTLP ingestion point for all three signals.
* Set long-term retention policies and remote storage for Prometheus metrics.
* Enable Grafana authentication (disable anonymous access).

PostgreSQL
~~~~~~~~~~

* Use an external managed PostgreSQL instance (RDS, Cloud SQL) in production.
* Point ``OZ_DATABASE_URL`` at it in ``.env``; the ``postgres-init`` and
  ``postgres-migrate`` services are skipped (use the ``migrate`` profile
  one-shot for migrations instead).
* Set ``pool_recycle`` to 1 hour in the SQLAlchemy engine to handle
  connection expiration.

Disaster Recovery
~~~~~~~~~~~~~~~~~

Back up:

#. **``postgres-data`` volume** — all application data, including
   ``users.config_override`` (per-user config) and webhook endpoint rows
   (signing secrets encrypted under ``OZ_SECRET_KEY``).
#. **``.env``** — ``OZ_SECRET_KEY`` in particular.  Without it, stored
   webhook secrets are undecryptable and must be re-created.


---

Troubleshooting & Known Issues
-------------------------------

This section documents issues encountered during deployment and operation,
organized by subsystem.

Application Configuration
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1

   * - Issue
     - Root Cause
     - Fix

   * - SMTP email fails with "start_tls and use_tls not compatible"
     - Both ``SMTP_USE_TLS`` and ``SMTP_START_TLS`` defaulted to
       ``True``, but they are mutually exclusive options.
     - Changed ``SMTP_USE_TLS`` default to ``False`` (STARTTLS
       on port 587 is the modern default).

   * - Webhook signing fails after key rotation
     - A signing secret is still encrypted under the retired key.
     - Re-create the webhook secret under the current key (see
       :doc:`/guides/rotating-keys`), or keep ``OZ_SECRET_KEY_PREVIOUS``
       set during the rotation window.

   * - Resend email fails with "domain not verified"
     - Resend requires domain verification before sending to
       external recipients. The free tier only allows sending to
       the account email via ``resend.dev``.
     - Either verify the domain in the Resend dashboard
       (``resend.com/domains``), or use ``noreply@resend.dev``
       as the ``SMTP_FROM_ADDR`` during development.

Infrastructure & Deployment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1

   * - Issue
     - Root Cause
     - Fix

   * - Frontend admin API calls (``/admin/platform-config``) return 404
     - Nginx only routes ``/v1/*`` to the API backend.
       ``/admin/*`` hits the frontend (Next.js) which has no
       matching route.
     - Added ``location /admin/ { proxy_pass $api_upstream; ... }``
       to both ``openzync.conf`` and ``openzync.ssl.conf``.

   * - Docker HEALTHCHECK shows ``(unhealthy)`` on running containers
     - HEALTHCHECK uses ``wget --spider`` but ``wget`` is not
       installed in Python ``slim`` or Node ``alpine`` images.
     - Replaced with ``python3 -c "import urllib.request; ..."``
       (API) or use a ``node``-based healthcheck (frontend).

   * - Cloudflare returns ``521 Web Server Is Down``
     - nginx is stuck in a restart loop.  Common causes:

       * SSL config with ``listen 443 ssl`` referencing non-existent certs
         (``origin-cert.pem`` / ``origin-key.pem``).
       * CI deployment replaced ``conf.d/`` directory, breaking the Docker
         bind mount inode — container has an empty ``conf.d/`` with no
         server blocks (see :ref:`nginx-bind-mount-stale`).

     - Disable the SSL config (rename to ``.disabled``), remove and
       recreate the nginx container, and verify HTTP works.  Since the
       templates/ migration, CI no longer touches ``conf.d/``, so this
       should be a one-time recovery.

   * - .. _nginx-bind-mount-stale:

       nginx ``conf.d/`` is empty inside container despite files existing
       on the host
     - Docker bind mounts bind to the **inode** at container creation
       time.  If the host directory is deleted and recreated (e.g. a
       ``git pull`` that replaces it, or ``mv`` + ``mkdir``), the
       container still sees the old (now empty) directory.  This is a
       known Docker limitation with bind mounts — ``docker inspect``
       shows the correct source path but the content is stale.
     - Stop and remove the container (``docker rm -f``), then create a
       new one.  The new bind mount captures the current inode.
       Alternatively, use ``docker compose down && docker compose up -d``
       for services defined in a compose file.

Related Documentation
---------------------

* :doc:`/domains/core` — The Python ``core.config`` module (``Settings``)
  and the configuration/secrets model.
* :doc:`/domains/workers` — The ARQ background worker service.
* :doc:`/domains/api_layer` — The FastAPI application layer.
* :doc:`/guides/deployment` — Deployment guide and checklist.


