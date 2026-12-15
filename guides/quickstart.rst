Quickstart
==========

This guide takes you from zero to a running local OpenZync instance and your
first successful API call — using only the documentation.

If you already understand the architecture, this is all you need. For detailed
deployment options (production Docker Compose, Helm, observability stack), see
:doc:`/domains/infrastructure`.

.. contents:: Sections
   :local:
   :depth: 3
   :class: this-will-duplicate-information-and-it-is-still-useful-here

------------------
One-liner Install
------------------

Fastest path — one command downloads the installer, which self-clones
the backend and frontend repos, then prompts for options and brings the
stack up:

.. code-block:: bash

   curl -fsSL https://raw.githubusercontent.com/openzync/openzync-core/master/infra/install.sh -o install.sh && bash install.sh

Non-interactive variant (accepts defaults, for scripted hosts):

.. code-block:: bash

   curl -fsSL https://raw.githubusercontent.com/openzync/openzync-core/master/infra/install.sh -o install.sh && bash install.sh --yes

On first run the installer self-clones core+frontend into
``~/.openzync/src/``.

Alternative for review-first or air-gapped users — inspect the repos
before running anything:

.. code-block:: bash

   git clone https://github.com/openzync/openzync-core.git
   git clone https://github.com/openzync/openzync-frontend.git
   bash openzync-core/infra/install.sh

What the installer does:

* Installs distro-repo prerequisites (Docker + Compose v2 via apt/dnf/pacman/brew).
* Asks interactive prompts (frontend on/off, bundled vs external Postgres, CORS/hosts, ports).
* Writes runtime secrets to ``~/.openzync/.env`` and the backend compose env file (``openzync-core/.env``) with mode ``0600``.
* Pulls public GHCR images — no build step.
* Waits ``/health``-gated until the API is ready, then prints the URLs.

For preconditions, prompts, secrets backup, first login, and uninstall, see
the production runbook: :doc:`/guides/deployment`.

The manual flow below remains available step by step.

--------------
Prerequisites
--------------

Before you begin, ensure you have the following installed and available on your
``PATH``:

* **Docker** ``>=24.0`` and **Docker Compose** ``>=v2.20``
  (``docker compose`` plugin, not the standalone ``docker-compose``).
* **~3 GB** of free disk space for the backing containers (PostgreSQL, Redis)
  plus the Docker images.
* **OpenSSL** (``openssl``) and **Python 3.11+** (``python3``) — used to
  generate the required bootstrap secrets.
* **curl** for API smoke-testing (or any HTTP client of your choice).
* **Ports** ``8000`` (api), ``5432`` (Postgres — **Option A** local-db
  only; **Option B** with an external Postgres uses your host's Postgres
  port instead), ``6380`` (Redis — note: **not** ``6379``; the container's
  ``6379`` is published on host ``6380``), and ``6381`` (FalkorDB, the default
  graph backend — always on, no profile needed) free on ``127.0.0.1``. With ``--profile local-db`` also ``9000``/``9001``
  (MinIO); with ``--profile alt-graph`` also ``8001`` (SurrealDB). Profile
  ports ``11434`` (llm) and ``9090``/``3000``/``4317`` (observability) only
  apply when those profiles are enabled.

---------------------------
Clone and Bootstrap
---------------------------

Step 1 — Clone the repository
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   git clone https://github.com/rohnsha0/openzync.git
   cd openzync/openzync-core

Step 2 — Generate secrets in ``.env``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Runtime configuration lives in ``.env`` (``OZ_*`` env vars, read directly at
startup — there is no secret store and no sidecar).  Treat ``.env`` itself
as the secret and back up ``OZ_SECRET_KEY``: losing it makes stored webhook
secrets undecryptable (re-create those secrets).

.. code-block:: bash

   # Copy the template
   cp .env.example .env

   # Generate the required secrets
   sed -i "s|<replace-with-48+-char-url-safe-secret>|$(python3 -c "import secrets; print(secrets.token_urlsafe(48))")|" .env
   sed -i "s|<replace-with-32-byte-base64>|$(openssl rand -base64 32)|" .env

   # Verify the file has no remaining placeholders
   grep -c '<replace-with' .env && echo "ERROR: some secrets were not replaced" || echo "OK"

What each variable does:

.. list-table::
   :header-rows: 1

   * - Variable
     - Purpose
     - Generation
   * - ``OZ_SECRET_KEY``
     - JWT signing and webhook-secret encryption (Fernet subkeys via
       HKDF-SHA256). **Back this up** — if lost, stored webhook secrets are
       undecryptable and must be re-created. Min 32 chars.
     - ``python3 -c "import secrets; print(secrets.token_urlsafe(48))"``
   * - ``POSTGRES_PASSWORD`` **(Option A only)**
     - Postgres superuser password for first-boot cluster init — only when
       using ``--profile local-db``. Not needed for Option B (external
       Postgres).
     - ``openssl rand -base64 32``
   * - ``OZ_DATABASE_URL``
     - PostgreSQL connection string (``postgresql+asyncpg://``). Required;
       the api/worker entrypoints fail fast when it is unset. For
       Option A, ``postgres-init`` prints the app/migrator URLs to copy in.
     - set in ``.env``

.. note::

   If ``.env`` still holds ``<replace-with-*>`` placeholders or a required
   var is missing, the api/worker entrypoints refuse to boot with a FATAL
   naming the missing variable — fail-fast by design.  See
   :ref:`core-configuration-secrets` in :doc:`/domains/core`.

Step 3 — Start the stack
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Choose one of the two options:

**Option A — Local one-box (embedded Postgres, fastest for local dev):**

.. code-block:: bash

   docker compose --env-file .env -f infra/docker-compose.backend.yml --profile local-db up -d --build

This pulls the images and starts every service including the embedded
``postgres`` and **FalkorDB (default graph backend, host port 6381, always on
— no profile needed)** in the correct dependency order.
PostgreSQL graph backend is **deprecated** and will be removed in ``v1.1.0`` — new
deployments must use FalkorDB. No ``make migrate``, no manual secret copy-paste.

**Option B — External Postgres (host Postgres / production / CI):**

Add your host Postgres URL to ``.env`` (``host.docker.internal`` resolves
to the host gateway from inside containers —
``extra_hosts: ["host.docker.internal:host-gateway"]`` is already in the
compose file for ``api``/``worker``; do not use ``localhost`` inside the
container as it resolves to the container's own netns and will fail):

.. code-block:: bash

   # Append to .env — replace pass/host as needed
   echo 'OZ_DATABASE_URL=postgresql+asyncpg://openzync:pass@host.docker.internal:5432/openzync' >> .env

   # Ensure the host Postgres is reachable from containers:
   # Option 1 (no config change): socat 0.0.0.0:5432 → [::1]:5432
   #   socat TCP-LISTEN:5432,bind=0.0.0.0,fork TCP:[::1]:5432 &
   # Option 2: set listen_addresses='*' in postgresql.conf and restart Postgres

   docker compose --env-file .env -f infra/docker-compose.backend.yml up -d

No ``--profile local-db`` here — ``postgres``, ``postgres-init``, and
``postgres-migrate`` are skipped (FalkorDB is still always on as the default
graph backend, port 6381).  PostgreSQL graph backend is deprecated and will
be removed in ``v1.1.0``.  The api/worker read ``OZ_DATABASE_URL`` straight
from ``.env`` (``env_file``).

Step 4 — Tail the bootstrap logs (optional, but instructive)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   docker compose -f infra/docker-compose.backend.yml logs -f

Watch for each phase completing. Cold start takes longer on first image
pull.

-------------------------------------------
Boot Sequence — What Happens at Startup
-------------------------------------------

Docker Compose enforces the boot order via ``depends_on`` conditions:

**Option A (``--profile local-db``):**

.. code-block:: text

   postgres ─► postgres-init ─► postgres-migrate
   redis (healthy) ──┐
   falkordb, ollama (started) ──┼─► api, worker

**Option B (external Postgres, no profile):** the three ``postgres-*``
services are skipped; ``api``/``worker`` start once ``redis`` is healthy
(``falkordb``/``ollama`` are start-order only — outages degrade, never block
boot).  ``api`` and ``worker`` take plain ``.env`` via ``env_file`` and
fail fast on missing ``OZ_DATABASE_URL`` / ``OZ_SECRET_KEY`` — there are no
secret-rendering sidecars.

After either sequence, the API is available at ``http://localhost:8000`` and
the ARQ worker is listening on the Redis queue for enrichment jobs.

Verify the Installation
-------------------------

Once the bootstrap is complete, run the health and readiness checks:

.. code-block:: bash

   curl -s http://localhost:8000/health | python3 -m json.tool

Expected response:

.. code-block:: json

   {
     "status": "ok",
     "service": "openzync-api"
   }

Readiness probe (checks PostgreSQL and Redis):

.. code-block:: bash

   curl -s http://localhost:8000/ready | python3 -m json.tool

Expected response:

.. code-block:: json

   {
     "status": "ok",
     "checks": {
       "database": true,
       "redis": true
     }
   }

If you get a ``503`` with ``"database": false`` or ``"redis": false``, wait a
few more seconds and retry. See :ref:`quickstart-troubleshooting` below.

.. note::

   ``docker compose --env-file .env -f infra/docker-compose.backend.yml ps``
   for **Option B** shows no ``postgres`` / ``postgres-init`` /
   ``postgres-migrate`` services, but ``/health`` and ``/ready`` still
   return ``200`` with ``"database": true`` when the external Postgres is
   reachable.

-----------------
First API Calls
-----------------

Step 1 — Sign up and get JWT tokens
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The signup flow is two-step by design: the server sends a 6-digit OTP to the
registered email, and the client completes the flow by verifying it.  In a
development environment the OTP is printed to the server logs (no email
infrastructure is configured by default).

.. code-block:: bash

   # (a) Create organization + admin user
   curl -s -X POST http://localhost:8000/v1/auth/signup \
     -H "Content-Type: application/json" \
     -d '{
       "email": "alice@example.com",
       "password": "SecurePass123!",
       "organization_name": "Acme Corp"
     }' | python3 -m json.tool

Expected response:

.. code-block:: json

   {
     "message": "Verification code sent to email",
     "email": "alice@example.com"
   }

.. code-block:: bash

   # (b) Retrieve the OTP from the docker logs
   docker compose -f infra/docker-compose.backend.yml logs api 2>&1 \
     | grep -oP '(?<=OTP: )\d{6}'

   # If the grep finds nothing, try the worker logs or a broader search:
   docker compose -f infra/docker-compose.backend.yml logs 2>&1 \
     | grep -i "verification.*code\|otp.*code\|[Oo][Tt][Pp]"

   # (c) Verify email with the OTP to receive JWT tokens
   curl -s -X POST http://localhost:8000/v1/auth/verify-email \
     -H "Content-Type: application/json" \
     -d '{
       "email": "alice@example.com",
       "otp": "483926"
     }' | python3 -m json.tool

Expected response:

.. code-block:: json

   {
     "access_token": "eyJhbGciOiJIUzI1NiIs...",
     "refresh_token": "oz_ref_xxxxxxxxxx",
     "expires_in": 1800,
     "token_type": "Bearer"
   }

Set the access token in a shell variable for the subsequent calls:

.. code-block:: bash

   TOKEN="eyJhbGciOiJIUzI1NiIs..."    # ← paste your access_token here

Step 2 — Create a project
~~~~~~~~~~~~~~~~~~~~~~~~~~~

All memory operations are scoped to a project. Create one:

.. code-block:: bash

   curl -s -X POST http://localhost:8000/v1/projects \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer $TOKEN" \
     -d '{
       "name": "My First Project",
       "description": "Trying out OpenZync"
     }' | python3 -m json.tool

Expected response (abbreviated):

.. code-block:: json

   {
     "id": "a1b2c3d4-...",
     "name": "My First Project",
     "description": "Trying out OpenZync",
     ...
   }

Save the project ID:

.. code-block:: bash

   PROJECT_ID="a1b2c3d4-..."    # ← paste your project id here

Step 3 — Ingest a message
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ingest a conversation message. The API returns immediately (HTTP 202) and an
ARQ worker enriches the message asynchronously — extracting entities, facts,
and embeddings.

.. code-block:: bash

   curl -s -X POST "http://localhost:8000/v1/projects/${PROJECT_ID}/memory" \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer $TOKEN" \
     -d '{
       "session_id": "conv-001",
       "messages": [
         {"role": "user", "content": "Hi, my name is Alice and I work at Acme Corp in San Francisco."},
         {"role": "assistant", "content": "Nice to meet you, Alice! How can I help you today?"}
       ]
     }' | python3 -m json.tool

Expected response:

.. code-block:: json

   {
     "job_id": "e5f6g7h8-...",
     "episode_count": 2,
     "status": "accepted",
     "message": "Messages accepted for enrichment"
   }

The ``job_id`` can be used to poll the enrichment status at
``/v1/projects/{project_id}/memory/jobs/{job_id}``.

.. note::

   The same endpoint accepts **file attachments** (images, PDFs, documents)
   via ``multipart/form-data`` — see :ref:`Blob Attachments
   <memory-blob-attachments>` in the memory domain reference for the
   multipart contract, limits, and the SDK ``blobs`` parameter.

Step 4 — Retrieve context
~~~~~~~~~~~~~~~~~~~~~~~~~~~

After enrichment completes (typically 5–20 seconds), query OpenZync for an
assembled context block ready for LLM injection:

.. code-block:: bash

   curl -s "http://localhost:8000/v1/projects/${PROJECT_ID}/context?query=What+does+Alice+do&limit=5" \
     -H "Authorization: Bearer $TOKEN" | python3 -m json.tool

Expected response:

.. code-block:: json

   {
     "context": "---\nEpisodes:\n  [user] Hi, my name is Alice and I work at Acme Corp in San Francisco.\n  [assistant] Nice to meet you, Alice! How can I help you today?\n\nFacts:\n  - Alice works_for Acme Corp\n  - Alice located_in San Francisco\n\nEntities:\n  - Alice (person)\n  - Acme Corp (organization)\n  - San Francisco (location)\n",
     "metadata": {
       "cache_hit": false,
       "total_episodes": 2,
       "total_facts": 2,
       "total_entities": 3
     }
   }

Step 5 — Search
~~~~~~~~~~~~~~~~

Perform a hybrid search across the project's memory:

.. code-block:: bash

   curl -s "http://localhost:8000/v1/projects/${PROJECT_ID}/search?q=Acme+Corp+San+Francisco&limit=10" \
     -H "Authorization: Bearer $TOKEN" | python3 -m json.tool

Expected response (abbreviated):

.. code-block:: json

   {
     "query": "Acme Corp San Francisco",
     "results": [
       {
         "type": "episode",
         "content": "Hi, my name is Alice and I work at Acme Corp in San Francisco.",
         "score": 0.89,
         ...
       }
     ],
     "total": 1
   }

---------------
Using the SDK
---------------

The OpenZync Python SDK wraps the REST API in typed, async-first client
classes.  Install it from PyPI:

.. code-block:: bash

   pip install openzync

The SDK requires Python ``>=3.11``.  For LangChain integration, install with:

.. code-block:: bash

   pip install openzync[langchain]

Quick-start example:

.. code-block:: python

   import asyncio
   from openzync import AsyncOpenZync

   async def main() -> None:
       async with AsyncOpenZync(
           api_key="oz_live_xxxxxxxxxxxxxxxx",
           base_url="http://localhost:8000",
       ) as client:
           # 1. Ingest messages
           resp = await client.memory.ingest(
               messages=[
                   {"role": "user", "content": "My name is Bob and I work at Initech."},
                   {"role": "assistant", "content": "Hello Bob!"},
               ],
               session_id="conv-001",
           )
           print(f"Ingested {resp.episode_count} episode(s)")

           # 2. Retrieve context for an LLM prompt
           ctx = await client.memory.get_context(
               query="What does Bob do?",
               limit=5,
           )
           print(ctx.context)

           # 3. List graph entities
           async for node in await client.graph.nodes():
               print(f"Entity: {node.name} ({node.type})")

   asyncio.run(main())

For the full SDK reference, see :doc:`/domains/sdk_python`.

Authentication with the SDK
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SDK authenticates using an **API key**, not the JWT from the dashboard
signup flow.  Generate an API key after signing in to the dashboard:

.. code-block:: bash

   # Using the JWT from signup, create an API key scoped to your project
   curl -s -X POST "http://localhost:8000/v1/projects/${PROJECT_ID}/api-keys" \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "dev-key", "permissions": ["read", "write"]}' \
     | python3 -m json.tool

The response contains the ``key`` value — use it as ``api_key`` in the SDK.

.. note::

   The SDK's ``AsyncOpenZync`` client is a context manager.  It manages the
   HTTP connection pool and automatically authenticates every request with the
   ``Bearer`` token derived from your API key.  You never need to pass the key
   on individual calls.

-----------------------
Using the Dashboard
-----------------------

The OpenZync frontend provides a web dashboard for graph exploration, tenant
management, and configuration.  It runs separately from the backend stack.

Start the frontend:

.. code-block:: bash

   cd ../openzync-frontend
   docker compose -f deploy/docker-compose.yml up -d

The dashboard is available at ``http://localhost:3000``.

Login using the email and password from the signup step above.  After login,
the dashboard shows:

* **Overview** — user-level usage stats and health indicators.
* **Projects** — list of projects with member management.
* **Graph Explorer** — interactive knowledge graph visualisation with entity
  nodes, relationship edges, and community clusters.
* **Users** — user management within the organisation.
* **Settings** — LLM provider configuration, extraction schemas, classification
  templates, webhook endpoints, and prompt template manager.

.. note::

   For the dashboard to work, the backend API must be reachable at
   ``http://localhost:8000``.  The frontend proxy routes ``/v1/*`` requests
   to the API automatically.  See :doc:`/domains/frontend` for the full
   frontend documentation.

-----------------------
Development Setup
-----------------------

For local development with hot-reload (code changes trigger an automatic server
restart), run only the infrastructure in Docker and start the API locally:

.. code-block:: bash

   # Start only the supporting containers (Postgres, Redis, FalkorDB, worker)
   # — Option A (local-db):
   docker compose --env-file .env -f infra/docker-compose.backend.yml --profile local-db up -d \
     postgres redis falkordb worker

   # For Option B (external Postgres), omit postgres and the profile:
   # docker compose --env-file .env -f infra/docker-compose.backend.yml up -d \
   #   redis falkordb worker

   # Then start the API with hot-reload (sources .env itself)
   make dev

   # The API is now running at http://localhost:8000 with live reload.
   # Any change to a .py file triggers an automatic restart.

The local API process reads configuration from ``.env`` (``OZ_*`` env vars)
— the same values the containerised API gets via ``env_file``.  No
additional configuration is needed.

.. warning::

   ``make dev`` binds host port ``8000`` — stop the Compose ``api`` service
   first (``docker compose --env-file .env -f infra/docker-compose.backend.yml
   [--profile local-db] stop api``) before ``make dev``, and vice versa.

Useful Makefile targets for development:

.. list-table::
   :header-rows: 1

   * - Command
     - What it does
   * - ``make test``
     - Run unit tests only
   * - ``make test-all``
     - Run all tests (unit + integration + security)
   * - ``make lint``
     - Ruff check + format verification
   * - ``make lint-fix``
     - Auto-fix lint issues
   * - ``make migrate``
     - Apply pending Alembic migrations
   * - ``make migrate-new``
     - Auto-generate a new migration revision
   * - ``make docker-up``
     - Start the full backend stack
   * - ``make docker-down``
     - Stop the backend stack
   * - ``make docker-logs``
     - Tail logs from all containers
   * - ``make docker-reset``
     - Full reset — removes all volumes (Postgres data, etc.)
   * - ``make docs-build``
     - Build the Sphinx documentation
   * - ``make docs-watch``
     - Serve documentation with live-reload on port 8600

.. code-block:: bash

   # Install development dependencies
   make install

   # Run a specific test by name
   make test ARGS="-k test_memory_ingest"

-----------------
.. _quickstart-troubleshooting:

Troubleshooting
-----------------

Issue: Port already in use
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If port 8000 (or 5432, 6380, 6381) is already allocated:

.. code-block:: bash

   # Check which service is using the port
   sudo lsof -i :8000

   # Stop the conflicting service, or update the port mapping in
   # infra/docker-compose.backend.yml and the API entrypoint.

Issue: Docker Compose fails with "required variable is unset"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The ``:?`` modifier in the compose file means every required env var must be
set.  Common causes:

* ``.env`` has placeholder values (``<replace-with-*>``) instead of
  generated secrets.
* ``.env`` is missing a required variable (``OZ_SECRET_KEY``,
  ``OZ_DATABASE_URL``).

Fix:

.. code-block:: bash

   # Regenerate secrets for any placeholder values still present
   grep -n '<replace-with' .env
   # Replace as shown in Step 2 of Clone and Bootstrap

Issue: Lost ``OZ_SECRET_KEY``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If ``OZ_SECRET_KEY`` is lost, stored webhook signing secrets are
undecryptable — re-create each webhook's secret under the current key.
There is no recovery for the old ciphertexts.  (Legacy
``vault:``-prefixed ciphertexts are likewise rejected on decrypt.)

.. warning::

   ``make docker-reset`` deletes **all data**.  There is no recovery path.
   Back up ``.env`` (especially ``OZ_SECRET_KEY``) in a password manager.

Issue: Stale ``.env`` after ``postgres-init`` password rotation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``postgres-init`` rotates the migrator/app passwords on each run (unless
``POSTGRES_MIGRATOR_PASSWORD`` / ``POSTGRES_APP_PASSWORD`` are pinned), so
``OZ_DATABASE_URL`` in ``.env`` can go stale.  Refresh it from the export
snippet ``postgres-init`` printed, then restart:

.. code-block:: bash

   docker compose --env-file .env -f infra/docker-compose.backend.yml \
     --profile local-db up -d --build

(omit ``--profile local-db`` for Option B / external Postgres.)

Issue: API returns 503 on /ready
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The readiness probe checks PostgreSQL and Redis connectivity.  If one or both
report ``false``:

.. code-block:: bash

   # Check the api logs for startup errors
   docker compose -f infra/docker-compose.backend.yml logs api

   docker compose -f infra/docker-compose.backend.yml ps

Issue: Signup returns 429 (rate limited)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Auth endpoints are rate-limited per IP.  Wait 60 seconds before retrying.

Issue: Migration failures
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: bash

   # Check migration logs
   docker compose -f infra/docker-compose.backend.yml logs postgres-migrate

   # If the migration failed (e.g., Alembic revision conflict), the
   # bootstrap chain stops.  Fix the migration, then run:
   make docker-reset

   # Migrations can also be run manually against the bootstrapped database:
   make migrate

----------
Next Steps
----------

* :doc:`/domains/infrastructure` — detailed deployment configuration (Helm
  chart, NGINX, observability stack).
* :doc:`/domains/auth` — authentication architecture, JWT and API key flows.
* :doc:`/domains/memory_context` — memory ingestion, context assembly, hybrid
  retrieval pipeline.
* :doc:`/domains/sdk_python` — Python SDK reference with all domain clients.
* :doc:`/domains/frontend` — dashboard setup, routes, and features.
* :doc:`/domains/graph_backends` — pluggable graph backends (FalkorDB is the
  default; SurrealDB is optional via ``--profile alt-graph``; PostgreSQL-native
  is deprecated and will be removed in ``v1.1.0``).
* :doc:`/domains/workers` — ARQ worker architecture, enrichment pipeline,
  job lifecycle.
* ``/docs`` endpoint on your running API — interactive Swagger UI for every
  endpoint.
