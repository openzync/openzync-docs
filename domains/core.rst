Core Infrastructure
===================

.. note::

   This document covers the internal ``openzync-core/core/`` package **within
   the OpenZync monolith** — not a separately distributed ``openzync-core``
   library.  Code examples assume the package is importable as ``from core
   import ...`` from the monolith's Python path.

   The ``core/`` package provides shared infrastructure: configuration loading
   (from ``OZ_*`` environment variables and per-user database rows), async
   database sessions, Redis connections, ARQ background workers, a domain
   exception hierarchy, structured logging, local symmetric encryption of
   webhook secrets, cursor-based pagination, prompt template manifests, and
   per-user configuration resolution.

   **Design principle**: runtime ``Settings`` fail fast on missing required
   ``OZ_*`` env vars; per-user/platform config fields have no env-var
   fallback and live in the database.  Infrastructure failures always
   propagate as HTTP 503 — no silent degradation.  See
   :ref:`core-configuration-secrets`.

.. contents:: Sections
   :local:
   :depth: 2
   :class: this-will-duplicate-information-and-it-is-still-useful-here


.. _core-configuration-secrets:

Configuration System
--------------------

Module: ``core.config``

:class:`Settings` is a Pydantic ``BaseSettings`` read from ``OZ_*``
environment variables (``.env`` via ``env_file``).  The singleton is created
lazily on the first :func:`get_settings` call and fails fast when a required
var such as ``OZ_SECRET_KEY`` (min 32 chars) or ``OZ_DATABASE_URL`` is
missing.  ``from core.config import settings`` is resolved lazily via
``__getattr__``.  See :ref:`configuration-and-secrets` for the full model
(local encryption, per-user/system config resolution).


Settings
~~~~~~~~

.. class:: Settings()

   Single source of truth for all OpenZync system configuration.  Values are
   read from ``OZ_*`` environment variables.  ``DATABASE_URL``, ``REDIS_URL``
   and ``SECRET_KEY`` have **no defaults** — the process fails fast at
   startup when they are missing.  Non-sensitive tunables have sensible
   defaults overridable via env.

   Per-user configuration (LLM, embeddings, graph, behaviour) is **not** stored
   here — use :func:`core.platform_config.get_platform_config` for those values.

   .. rubric:: Database

   .. attribute:: DATABASE_URL

      :type: str
      :required: True

      PostgreSQL connection string used by SQLAlchemy async engine.
      Must use the ``postgresql+asyncpg://`` scheme.

   .. rubric:: Redis / Caching

   .. attribute:: REDIS_URL

      :type: str
      :required: True

      Redis connection string for caching, pub/sub, and RQ/ARQ.

   .. rubric:: Secrets

   .. attribute:: SECRET_KEY

      :type: str
      :required: True
      :min_length: 32

      Secret key used for signing JWTs and deriving encryption subkeys
      (see ``core.crypto``).  Must be at least 32 characters.

   .. attribute:: SECRET_KEY_PREVIOUS

      :type: str | None
      :default: ``None``

      Previous ``OZ_SECRET_KEY`` value — decrypt-only, for the rotation
      window.  Never used for encryption.

   .. rubric:: Metrics / Observability

   .. attribute:: PROMETHEUS_URL

      :type: str
      :default: ``"http://localhost:9090"``

      Prometheus server URL.  Used by the admin ``/metrics/summary``
      endpoint.

   .. rubric:: HTTP / Server

   .. attribute:: CORS_ORIGINS

      :type: str
      :default: ``"http://localhost:3000"``

      Comma-separated list of allowed CORS origins.

   .. attribute:: HOSTS_ALLOWED

      :type: str
      :default: ``"localhost:8000"``

      Comma-separated list of allowed Host header values for
      ``TrustedHostMiddleware`` in production
      (e.g. ``"api.openzync.tech,localhost:3000"``).  Accepts ``"*"`` in
      development.

   .. rubric:: Environment & Observability

   .. attribute:: ENVIRONMENT

      :type: str
      :default: ``"development"``

      Deployment environment.  Controls logging format, etc.

   .. attribute:: LOG_LEVEL

      :type: str
      :default: ``"INFO"``

      Minimum log level (``DEBUG``, ``INFO``, ``WARNING``, ``ERROR``,
      ``CRITICAL``).

   .. rubric:: Concurrency

   .. attribute:: MAX_WORKERS

      :type: int
      :default: ``4``
      :constraints: ``1 <= value <= 64``

      Maximum number of worker threads/processes.

   .. rubric:: JWT

   .. attribute:: JWT_ACCESS_TOKEN_TTL_MINUTES

      :type: int
      :default: ``30``
      :constraints: ``1 <= value <= 1440``

      Access token TTL in minutes.

   .. attribute:: JWT_REFRESH_TOKEN_TTL_DAYS

      :type: int
      :default: ``7``
      :constraints: ``1 <= value <= 90``

      Refresh token TTL in days.

   .. rubric:: FalkorDB (graph backend)

   .. attribute:: FALKORDB_URL

      :type: str
      :default: ``"redis://localhost:6379"``

      FalkorDB connection URL (Redis RESP protocol).

   .. attribute:: FALKORDB_MAX_CONNECTIONS

      :type: int
      :default: ``20``
      :constraints: ``1 <= value <= 100``

      Max connections in the FalkorDB connection pool.

   .. attribute:: FALKORDB_SOCKET_TIMEOUT

      :type: int
      :default: ``30``
      :constraints: ``>= 1``

      Socket timeout in seconds for FalkorDB connections.

   .. rubric:: Prompt Caching

   .. attribute:: PROMPT_CACHING_ENABLED

      :type: bool
      :default: ``True``

      Master switch for provider-side prompt caching.  When ``True``,
      Anthropic gets ``cache_control`` markers on system prompts,
      OpenAI/Azure get automatic prefix caching, and OpenRouter gets
      ``session_id`` for sticky routing.  Read from ``OZ_PROMPT_CACHING_ENABLED``.

   .. attribute:: PROMPT_CACHING_ANTHROPIC_MIN_TOKENS

      :type: int
      :default: ``1024``
      :constraints: ``>= 512``

      Minimum estimated token count for the system prompt before
      ``cache_control`` is applied to Anthropic calls.  Approximated as
      ``len(text) // 4``.  Read from ``OZ_PROMPT_CACHING_ANTHROPIC_MIN_TOKENS``.

   .. attribute:: PROMPT_CACHING_ANTHROPIC_TTL

      :type: str
      :default: ``"5m"``

      Anthropic cache TTL: ``"5m"`` (1.25x write cost) or ``"1h"`` (2x write
      cost).  Cache reads are always 0.1x.  Invalid values fall back to
      ``"5m"`` via a ``@field_validator``.  Read from
      ``OZ_PROMPT_CACHING_ANTHROPIC_TTL``.

   .. rubric:: Email / SMTP

   .. attribute:: SMTP_HOST

      :type: str
      :default: ``"localhost"``

      SMTP server hostname for sending transactional emails.

   .. attribute:: SMTP_PORT

      :type: int
      :default: ``587``
      :constraints: ``1 <= value <= 65535``

      SMTP server port.

   .. attribute:: SMTP_USERNAME

      :type: str
      :default: ``""``

      SMTP username (empty string = no auth).

   .. attribute:: SMTP_PASSWORD

      :type: str
      :default: ``""``

      SMTP password (empty string = no auth).

   .. attribute:: SMTP_FROM_ADDR

      :type: str
      :default: ``"noreply@openzync.tech"``

      ``From:`` address for outgoing emails.

   .. attribute:: SMTP_USE_TLS

      :type: bool
      :default: ``True``

      Use implicit TLS (SMTPS) on connect.

   .. attribute:: SMTP_START_TLS

      :type: bool
      :default: ``True``

      Use STARTTLS to upgrade to TLS after connect.

   .. rubric:: Rate Limiting

   .. attribute:: RATE_LIMIT_IP_MAX

      :type: int
      :default: ``10``
      :constraints: ``>= 1``

      Max requests per IP within the rate-limit window.

   .. attribute:: RATE_LIMIT_WINDOW_SEC

      :type: int
      :default: ``60``
      :constraints: ``>= 1``

      Rate-limit window in seconds.

   .. rubric:: Validators

   .. method:: _validate_cache_ttl(v)

      :classmethod: ``@field_validator("PROMPT_CACHING_ANTHROPIC_TTL", mode="before")``
      :type v: str
      :rtype: str

      Validate cache TTL, falling back to ``"5m"`` on invalid input — env
      values arrive as unvalidated strings, so a typo degrades to the
      default instead of crashing boot on a ``ValidationError``.


Singleton accessors
~~~~~~~~~~~~~~~~~~~

.. function:: get_settings()

   :rtype: Settings
   :raises ValidationError: If required ``OZ_*`` env vars are missing or
       invalid (fail-fast at startup).

   Return the ``Settings`` singleton, creating it from env on first call.

.. function:: __getattr__(name)

   :param name: The attribute name being looked up.
   :type name: str
   :rtype: Any
   :raises AttributeError: If the name is not recognised.

   Resolve ``settings`` lazily through the singleton accessor.  Enables the
   ``from core.config import settings`` pattern without instantiation at
   import time.

Real-world usage example::

    from core.config import get_settings

    settings = get_settings()  # created from OZ_* env on first call; fails fast
    db_url = settings.DATABASE_URL       # postgresql+asyncpg://...
    secret_key = settings.SECRET_KEY     # min 32 chars

Database Layer
--------------

Module: ``core.db``

Provides async SQLAlchemy engine initialisation, session factory creation, a
FastAPI dependency for request-scoped sessions, and a health-check helper.

.. function:: init_db_engine(database_url, **kwargs)

   :param str database_url: PostgreSQL connection string.  **Must** use the
       ``postgresql+asyncpg://`` scheme.
   :param \\**kwargs: Additional engine arguments (override the defaults below).
   :type kwargs: Any
   :rtype: AsyncEngine
   :raises ValueError: If ``database_url`` does not use the asyncpg driver.

   Default engine arguments::

       pool_pre_ping=True
       pool_size=20
       max_overflow=10
       pool_recycle=3600
       echo=False
       connect_args={"statement_cache_size": 0}

   Usage::

       engine = init_db_engine(str(settings.DATABASE_URL))

.. function:: close_db_engine(engine)

   :param AsyncEngine engine: The async engine to shut down.
   :rtype: None

   Dispose of the engine and all connections in its pool::

       await close_db_engine(engine)

.. function:: get_async_session(engine)

   :param AsyncEngine engine: An initialised engine.
   :rtype: async_sessionmaker[AsyncSession]

   Create a session factory bound to the given engine with
   ``expire_on_commit=False`` (required to avoid lazy-load errors in async
   context)::

       session_factory = get_async_session(engine)
       app.state.db_session_factory = session_factory

.. function:: get_db(request)

   :param Request request: FastAPI request.
   :type request: fastapi.Request
   :yields: :class:`AsyncSession` from the application's engine.
   :raises RuntimeError: If ``db_session_factory`` was not initialised on
       ``app.state``.

   FastAPI dependency that yields an :class:`AsyncSession`.  The session is
   read from the session factory attached to
   ``request.app.state.db_session_factory`` during the application lifespan::

       @router.get("/items")
       async def list_items(db: AsyncSession = Depends(get_db)):
           ...

.. function:: check_db_health(engine)

   :param AsyncEngine engine: The application's engine.
   :rtype: bool

   Check database connectivity by running ``SELECT 1``.  Returns ``True`` if
   the database is reachable, ``False`` otherwise::

       healthy = await check_db_health(engine)

Real-world usage — FastAPI lifespan::

    from contextlib import asynccontextmanager
    from fastapi import FastAPI
    from core.config import get_settings
    from core.db import init_db_engine, close_db_engine, get_async_session

    @asynccontextmanager
    async def lifespan(app: FastAPI):
        engine = init_db_engine(str(get_settings().DATABASE_URL))
        app.state.db_engine = engine
        app.state.db_session_factory = get_async_session(engine)
        yield
        await close_db_engine(engine)

    app = FastAPI(lifespan=lifespan)

Router dependency::

    from fastapi import Depends
    from sqlalchemy.ext.asyncio import AsyncSession
    from core.db import get_db

    @router.get("/items")
    async def list_items(db: AsyncSession = Depends(get_db)):
        result = await db.execute(select(Item))
        return result.scalars().all()


Redis Connection
----------------

Module: ``core.redis``

Provides async Redis client initialisation with connection pooling, a FastAPI
dependency, and a health-check helper.

.. function:: init_redis(redis_url)

   :param str redis_url: Redis connection string (e.g. ``redis://localhost:6379/0``).
   :rtype: redis.asyncio.Redis
   :raises ValueError: If the URL scheme is not supported.

   Create and return an async Redis client with connection pooling.
   Default pool settings::

       encoding="utf-8"
       decode_responses=True
       socket_connect_timeout=5
       socket_timeout=10
       retry_on_timeout=True
       health_check_interval=30
       max_connections=50

   Usage::

       redis_client = init_redis(str(settings.REDIS_URL))

.. function:: close_redis(client)

   :param redis.asyncio.Redis client: The async Redis client to shut down.
   :rtype: None

   Gracefully close the Redis connection and its pool::

       await close_redis(redis_client)

.. function:: get_redis(request)

   :param Request request: FastAPI request.
   :type request: fastapi.Request
   :rtype: redis.asyncio.Redis
   :raises RuntimeError: If the client is not available on ``app.state``.

   FastAPI dependency that returns an async Redis client.  The client is read
    from ``request.app.state.redis``::

        import redis.asyncio as aioredis

        @router.get("/cache")
        async def get_cache(redis: aioredis.Redis = Depends(get_redis)):
           value = await redis.get("my-key")

.. function:: check_redis_health(client)

   :param redis.asyncio.Redis client: An async Redis client.
   :rtype: bool

   Check whether the Redis server is reachable via ``PING``.  Returns
   ``True`` if ``PONG`` was received, ``False`` otherwise::

       healthy = await check_redis_health(redis_client)

Real-world usage — FastAPI lifespan::

    from contextlib import asynccontextmanager
    from fastapi import FastAPI
    from core.config import get_settings
    from core.redis import init_redis, close_redis

    @asynccontextmanager
    async def lifespan(app: FastAPI):
        redis_client = init_redis(str(get_settings().REDIS_URL))
        app.state.redis = redis_client
        yield
        await close_redis(redis_client)

    app = FastAPI(lifespan=lifespan)


ARQ Worker Integration
----------------------

Module: ``core.arq``

Provides a module-level :class:`ARQPool` singleton for Async Redis Queue
backround job management, compatible with FastAPI's lifespan.

.. class:: ARQPool(redis_url=None)

   :param redis_url: Redis connection string.  Falls back to
       ``settings.REDIS_URL``.
   :type redis_url: str | None

   Manages the ARQ worker connection pool lifecycle.  Wraps
   ``arq.create_pool`` and provides a convenience :meth:`enqueue` method.

   .. note::

      ``ARQPool.__init__`` does **not** connect.  Call :meth:`initialize`
      explicitly (typically from FastAPI's lifespan startup).

   .. method:: initialize()

      :rtype: None
      :raises ConnectionError: If the Redis server is unreachable.

      Create the ARQ connection pool.  Intended to be called once during
      application startup::

          await pool.initialize()

   .. method:: close()

      :rtype: None

      Close the connection pool gracefully.  Safe to call multiple times::

          await pool.close()

   .. attribute:: pool

      :type: Any (``arq.connections.ArqRedis``)

      Access the underlying ARQ pool.  Raises :class:`RuntimeError` if
      :meth:`initialize` has not been called::

          raw_pool = arq_pool.pool

   .. method:: enqueue(task_name, queue_name=None, **kwargs)

      :param str task_name: Name of the registered worker function.
      :param queue_name: Optional queue name (e.g. ``"high"`` or ``"low"``).
          Passed as ``_queue`` to ARQ's ``enqueue_job``.
      :type queue_name: str | None
      :param \\**kwargs: Keyword arguments forwarded to the worker function.
      :rtype: str | None

      Enqueue a background job.  Returns the enqueued job ID, or ``None`` if
      the pool is not available::

          job_id = await arq_pool.enqueue("send_notification", user_id=42)

Module-level singleton helpers:

.. function:: init_arq(redis_url=None)

   :param redis_url: Redis connection string (defaults to ``settings.REDIS_URL``).
   :type redis_url: str | None
   :rtype: ARQPool
   :raises ConnectionError: If Redis is unreachable.

   Initialise the global ARQ pool singleton.  Intended to be called from
   FastAPI's ``lifespan`` startup context.  If a pool already exists, it is
   closed before re-initialisation::

       arq_pool = await init_arq()

.. function:: close_arq()

   :rtype: None

   Shut down the global ARQ pool singleton.  Safe to call multiple times::

       await close_arq()

.. function:: get_arq()

   :rtype: ARQPool
   :raises RuntimeError: If :func:`init_arq()` has not been called.

   Retrieve the global ARQ pool singleton::

       pool = get_arq()
       job_id = await pool.enqueue("process_file", file_id=42)

.. data:: Job

   Re-exported from ``arq.jobs`` for convenience::

       from core.arq import Job

   This is the ARQ :class:`arq.jobs.Job` class, useful for status queries::

       job = await Job(job_id, _pool)
       status = await job.status()

Real-world usage — FastAPI lifespan::

    from contextlib import asynccontextmanager
    from fastapi import FastAPI
    from core.arq import init_arq, close_arq

    @asynccontextmanager
    async def lifespan(app: FastAPI):
        app.state.arq_pool = await init_arq()
        yield
        await close_arq()

    app = FastAPI(lifespan=lifespan)

Inside a router::

    from core.arq import get_arq

    @router.post("/notify")
    async def send_notification(user_id: int):
        job_id = await get_arq().enqueue("send_email", user_id=user_id)
        return {"job_id": job_id}


Exception Hierarchy
-------------------

Module: ``core.exceptions``

Every custom exception inherits from :class:`AppError` and carries:

* ``status_code`` — HTTP status code.
* ``code`` — machine-readable error-code string.
* ``message`` — human-readable description.
* ``detail`` — optional dict for additional context.

Design philosophy: **zero fallback** — infrastructure errors always propagate
as 503.  Never silently swallow an exception to serve stale or degraded data.

Exception classes
~~~~~~~~~~~~~~~~~

.. class:: AppError(message="An unexpected error occurred.", detail=None)

   Base exception for all OpenZync application errors.  Subclass this to
   create domain-specific errors; every subclass **must** set ``status_code``
   and ``code``.

   :param str message: Human-readable error description.
   :param detail: Optional dict for additional context.
   :type detail: dict[str, Any] | None

   .. attribute:: status_code

      :type: int
      :default: ``500``

      HTTP status code returned to the client.

   .. attribute:: code

      :type: str
      :default: ``"internal_error"``

      Machine-readable error-code string.

.. class:: NotFoundError(message="The requested resource was not found.", detail=None)

   :status_code: 404
   :code: ``"not_found"``

   Requested resource does not exist.

.. class:: ValidationError(message="The request payload is invalid.", detail=None)

   :status_code: 422
   :code: ``"validation_error"``

   Request payload failed business-rule validation.

.. class:: AuthenticationError(message="Authentication is required.", detail=None)

   :status_code: 401
   :code: ``"authentication_error"``

   Missing or invalid authentication credentials.

.. class:: AuthorizationError(message="You do not have permission to perform this action.", detail=None)

   :status_code: 403
   :code: ``"authorization_error"``

   Authenticated but insufficient permissions.

.. class:: ConflictError(message="The request conflicts with the current state of the resource.", detail=None)

   :status_code: 409
   :code: ``"conflict"``

   Resource already exists or is in a conflicting state.

.. class:: RateLimitError(message="Too many requests.  Please slow down.", detail=None)

   :status_code: 429
   :code: ``"rate_limit_exceeded"``

   Client exceeded rate-limit allowance.

.. class:: InsufficientCreditsError(message="Insufficient credits to complete this request.", detail=None)

   :status_code: 402
   :code: ``"insufficient_credits"``

   Account balance too low to perform the requested operation.

.. class:: ExternalServiceError(message="An external service error occurred.", detail=None)

   :status_code: 502
   :code: ``"external_service_error"``

   External dependency (LLM, DB, S3, etc.) returned an error or timed out.

.. class:: LLMConfigurationError(message="No LLM backend configured.", detail=None)

   :status_code: 502
   :code: ``"llm_configuration_error"``

   LLM backend cannot be resolved due to missing or invalid configuration.

.. class:: PayloadTooLargeError(message="The request body is too large.", detail=None)

   :status_code: 413
   :code: ``"payload_too_large"``

   Request body exceeds the maximum allowed size.

.. class:: EntityNotFoundError(message="The requested entity was not found in the knowledge graph.", detail=None)

   :status_code: 404
   :code: ``"entity_not_found"``

   Requested graph entity node does not exist.

.. class:: EdgeNotFoundError(message="The requested edge was not found in the knowledge graph.", detail=None)

   :status_code: 404
   :code: ``"edge_not_found"``

   Requested graph edge does not exist.

.. class:: EpisodeNotFoundError(message="The requested episode was not found.", detail=None)

   :status_code: 404
   :code: ``"episode_not_found"``

   Requested episode does not exist.  Raised by ARQ workers when an episode is
   not yet visible due to transaction visibility races; the ``@with_retry``
   decorator re-raises this so the worker can retry.

.. class:: GraphTimeoutError(message="The graph database operation timed out.", detail=None)

   :status_code: 504
   :code: ``"graph_timeout"``

   Graph database operation exceeded the configured timeout.

.. class:: LLMStructuredOutputError(message="LLM output failed to match the expected schema.", \*, model_name="", content_preview="", validation_error="")

   Extends :class:`ExternalServiceError`.

   :status_code: 502 (inherited)
   :code: ``"llm_structured_output_error"``

   LLM output failed validation against the expected Pydantic model.  Raised
   when ``LLMBackend.chat()`` is called with a ``response_model`` and the
   response cannot be parsed after exhausting all validation retries.

Infrastructure failures (all inherit from :class:`ServiceUnavailableError`,
status 503):

.. class:: ServiceUnavailableError(message="A service dependency is unavailable.", detail=None)

   :status_code: 503
   :code: ``"service_unavailable"``

   A shared infrastructure component is unavailable.  Never silently
   swallowed — propagates as HTTP 503 so load-balancers and orchestrators
   react appropriately.

.. class:: CacheUnavailableError

   :code: ``"cache_unavailable"``

   Cache service (Redis/Memcached) cannot be reached.

.. class:: GraphBackendUnavailableError

   :code: ``"graph_backend_unavailable"``

   Graph database backend cannot be reached.

.. class:: RateLimitUnavailableError

   :code: ``"rate_limit_unavailable"``

   Rate-limiting infrastructure cannot be reached.

.. class:: MetricsUnavailableError

   :code: ``"metrics_unavailable"``

   Metrics collection backend cannot be reached.

.. class:: DatabaseUnavailableError

   :code: ``"database_unavailable"``

   Primary or replica database cannot be reached.

.. class:: SearchLegFailedError(leg_name, message=None, original_error="")

   :code: ``"search_leg_failed"``

   A single search retrieval leg (vector, keyword, graph, etc.) failed.
   Carries the leg name and the original error detail so callers can decide
   whether to fail the entire multi-leg search or proceed with degraded
   results (the default is to fail — **zero fallback**).


Exception handler registration
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. function:: register_exception_handlers(app)

   :param FastAPI app: The FastAPI application instance.

   Register exception handlers for the complete :class:`AppError` hierarchy.
   Every mapped exception returns a response body conforming to **RFC 7807**
   (Problem Details for HTTP APIs)::

       {
         "type": "https://errors.openzync.tech/not_found",
         "title": "Not Found",
         "status": 404,
         "detail": "The requested resource was not found.",
         "instance": "/api/v1/sessions/abc-123"
       }

   Usage — called once during app creation::

       from core.exceptions import register_exception_handlers

       app = FastAPI()
       register_exception_handlers(app)

   .. note::

      The registration uses closures to correctly dispatch subclass
      exceptions.  A catch-all :class:`AppError` handler is also registered
      so that any future subclasses are handled without code changes.


Real-world usage — raising in service code::

    from core.exceptions import (
        NotFoundError,
        InsufficientCreditsError,
        ExternalServiceError,
    )

    async def process_session(session_id: str, user_id: str) -> Session:
        session = await repo.get_by_id(session_id)
        if session is None:
            raise NotFoundError(f"Session {session_id} not found")
        if session.user_credits <= 0:
            raise InsufficientCreditsError(
                detail={"session_id": session_id, "credits": session.user_credits},
            )
        try:
            result = await llm_client.chat(...)
        except ConnectionError as e:
            raise ExternalServiceError(
                "LLM service unreachable",
                detail={"original_error": str(e)},
            ) from e
        return result


Structured Logging
------------------

Module: ``core.logging``

Structured logging configuration built on ``structlog``.  Provides PII
redaction, request-context binding via ``contextvars``, and automatic
standard-library logging integration.

.. function:: setup_logging(environment, log_level)

   :param str environment: One of ``"development"``, ``"staging"``,
       ``"production"``.  Controls the output renderer.
   :param str log_level: Minimum log level string (e.g. ``"INFO"``,
       ``"DEBUG"``).

   Configure structlog and standard-library logging once at startup::

       from core.logging import setup_logging
       from core.config import get_settings

       setup_logging(
           environment=get_settings().ENVIRONMENT,
           log_level=get_settings().LOG_LEVEL,
       )

   * In **production/staging**: structured JSON output via ``JSONRenderer``.
   * In **development**: coloured human-readable output via ``ConsoleRenderer``.

   Standard-library logging is routed through structlog via
   ``structlog.stdlib.LoggerFactory`` and ``logging.basicConfig`` so that
   third-party libraries (uvicorn, SQLAlchemy, httpx, etc.) also produce
   structured output.  ``logging.captureWarnings(True)`` is called to
   capture Python warnings.

.. function:: add_pii_redaction(logger, method_name, event_dict)

   :param structlog.types.WrappedLogger logger: The wrapped logger instance
       (unused).
   :param str method_name: The log method called (unused).
   :param structlog.types.EventDict event_dict: The mutable event dictionary.
   :rtype: structlog.types.EventDict

   Redact sensitive fields from log events before rendering.  Any key whose
   name contains a recognised sensitive fragment (``"key"``, ``"secret"``,
   ``"password"``, ``"token"``, ``"auth"``, ``"authorization"``,
   ``"api_key"``, ``"api_key_name"``, ``"access_token"``,
   ``"refresh_token"``, ``"client_secret"``, ``"private_key"``) will have
   its value replaced with ``"***REDACTED***"``.

   Registered as a processor — callers do not invoke this directly.

.. function:: bind_request_context(request_id, user_id=None, user_id=None)

   :param str request_id: Unique identifier for the current request.
   :param user_id: Organisation identifier (optional).
   :type user_id: str | None
   :param user_id: Authenticated user identifier (optional).
   :type user_id: str | None

   Bind global request-scoped context variables.  These values are
   automatically included in every log entry emitted during the request::

       from core.logging import bind_request_context

       bind_request_context(
           request_id="abc-123",
           user_id="org-42",
           user_id="usr-7",
       )

   Subsequent log entries will include ``request_id``, ``user_id``, and
   ``user_id`` automatically.

Processors applied in order:

1. ``structlog.processors.filter_by_level`` — drops log entries below the configured minimum level before any processing.
2. ``structlog.contextvars.merge_contextvars``
3. :func:`add_pii_redaction`
4. :func:`_add_context_from_vars` (internal — injects contextvars)
5. ``structlog.stdlib.add_log_level``
6. ``structlog.stdlib.add_logger_name``
7. ``structlog.processors.TimeStamper(fmt="iso", utc=True)``
8. ``structlog.processors.StackInfoRenderer``
9. ``structlog.dev.set_exc_info``
10. ``structlog.processors.format_exc_info``
11. ``structlog.processors.UnicodeDecoder``
12. ``structlog.stdlib.PositionalArgumentsFormatter`` — formats positional ``%s``-style arguments passed to log calls.
13. ``JSONRenderer`` or ``ConsoleRenderer`` (based on environment)

Real-world usage — middleware::

    from starlette.middleware.base import BaseHTTPMiddleware
    from core.logging import bind_request_context
    import uuid

    class RequestLoggingMiddleware(BaseHTTPMiddleware):
        async def dispatch(self, request, call_next):
            request_id = str(uuid.uuid4())
            bind_request_context(
                request_id=request_id,
                user_id=getattr(request.state, "user_id", None),
                user_id=getattr(request.state, "user_id", None),
            )
            response = await call_next(request)
            response.headers["X-Request-ID"] = request_id
            return response

    import structlog
    logger = structlog.get_logger(__name__)
    logger.info("request.started", path="/api/v1/sessions")
    # → {"event": "request.started", "path": "/api/v1/sessions",
    #    "request_id": "abc-123", "user_id": "org-42", "user_id": "usr-7",
    #    "level": "info", "timestamp": "2026-07-15T10:30:00Z"}



.. _configuration-and-secrets:

Configuration and secrets
-------------------------

Runtime settings come from the environment.  :class:`Settings`
(``core.config``) is a Pydantic ``BaseSettings`` bound to ``OZ_*`` env vars
(``.env`` via ``env_file``); :func:`get_settings` builds the singleton lazily
on first call and fails fast when ``OZ_SECRET_KEY`` (min 32 chars) or
``OZ_DATABASE_URL`` is missing.  ``OZ_SECRET_KEY_PREVIOUS`` is decrypt-only,
providing the rotation window — new ciphertexts always use the current key.
Losing ``OZ_SECRET_KEY`` makes stored webhook secrets undecryptable.

Only one encryption purpose exists in the codebase: ``core.crypto`` encrypts
webhook signing secrets with Fernet under per-purpose subkeys derived via
HKDF-SHA256 from ``OZ_SECRET_KEY``.  Token format is
``v1:<purpose>:<token>`` with purpose ``"webhook-secret"`` and AAD = endpoint
id.  Ciphertexts in the legacy ``vault:``-prefixed format are rejected on
decrypt — re-create those secrets.

Per-user configuration (LLM, embeddings, graph, behaviour, provider API
keys) is **not** in ``Settings`` and is **not** encrypted at rest by any code
path.  ``core.platform_config.get_platform_config(user_id, redis, db)``
reads the user's ``users.config_override`` JSONB row cache-first (Redis,
300s TTL) then DB-authoritative, with no env-var fallback for those fields.
The admin HTTP read (``GET /admin/platform-config``) is gated by
``configuration:read``; ``GET /v1/me/config`` requires the user's own JWT;
internal dependency/worker reads are ungated.
``core.system_config.get_system_config`` reads only the non-secret
``SYSTEM_CONFIG_WHITELIST`` keys from the platform root row.
``services.user_config_service.UserConfigService.get_effective_config``
merges system ⊕ platform ⊕ user layers.  Writes go through
``UserConfigService.update_override``, which deep-merges a patch into
``config_override`` and invalidates the cache inline.

Event System
------------

Module: ``core.events``

Webhook event type registry and typed payload definitions.  Every meaningful
action in the system maps to an event type constant.  Services call
``WebhookService.emit()`` with an event type and payload dict; the webhook
service enqueues an ARQ job to deliver the webhook asynchronously.

.. class:: EventType(str)

   A webhook event type constant.  Event type strings follow the pattern
   ``{domain}.{action}``::

       event = EventType.SESSION_CREATED
       assert event == "session.created"

   .. attribute:: SESSION_CREATED

      :type: ClassVar[str]
      :value: ``"session.created"``

   .. attribute:: SESSION_CLOSED

      :type: ClassVar[str]
      :value: ``"session.closed"``

   .. attribute:: MESSAGE_ADDED

      :type: ClassVar[str]
      :value: ``"message.added"``

   .. attribute:: EPISODE_PROCESSED

      :type: ClassVar[str]
      :value: ``"episode.processed"``

   .. attribute:: INGEST_BATCH_COMPLETED

      :type: ClassVar[str]
      :value: ``"ingest.batch.completed"``

   .. attribute:: INGEST_EPISODE_COMPLETED

      :type: ClassVar[str]
      :value: ``"ingest.episode.completed"``

   .. attribute:: GRAPH_ENTITY_CREATED

      :type: ClassVar[str]
      :value: ``"graph.entity.created"``

   .. attribute:: GRAPH_ENTITY_UPDATED

      :type: ClassVar[str]
      :value: ``"graph.entity.updated"``

   .. attribute:: GRAPH_EDGE_CREATED

      :type: ClassVar[str]
      :value: ``"graph.edge.created"``

   .. attribute:: FACT_EXTRACTED

      :type: ClassVar[str]
      :value: ``"fact.extracted"``

   .. attribute:: FACT_DELETED

      :type: ClassVar[str]
      :value: ``"fact.deleted"``

   .. attribute:: CLASSIFICATION_CREATED

      :type: ClassVar[str]
      :value: ``"classification.created"``

   .. attribute:: EXTRACTION_CREATED

      :type: ClassVar[str]
      :value: ``"extraction.created"``

   .. attribute:: USER_CREATED

      :type: ClassVar[str]
      :value: ``"user.created"``

.. class:: EventMeta(type, label, category, description)

   A :class:`NamedTuple` holding metadata about a registered event type.

   :param str type: Event type string (e.g. ``"session.created"``).
   :param str label: Human-readable label.
   :param str category: Category grouping.
   :param str description: Description of when the event fires.

.. data:: EVENT_REGISTRY

   :type: list[EventMeta]

   An ordered registry of all known events, used by the create-webhook UI and
   the event registry.  Contains one :class:`EventMeta` entry per event type.

.. function:: event_type_labels()

   :rtype: Mapping[str, str]

   Return a mapping of event type → human-readable label::

       labels = event_type_labels()
       # {"session.created": "Session Created", ...}

.. function:: event_categories()

   :rtype: Mapping[str, list[EventMeta]]

   Return event registry grouped by category::

       categories = event_categories()
       # {"Session": [EventMeta(...), ...], "Graph": [...], "Fact": [...]}

Real-world usage::

    from core.events import EventType, event_type_labels
    from services.webhook_service import WebhookService

    # Display available events in a dropdown
    for event_type, label in event_type_labels().items():
        print(f"{label} ({event_type})")

    # Emit an event
    await webhook_service.emit(
        user_id=org.id,
        event_type=EventType.SESSION_CREATED,
        payload={"session_id": str(session.id), "user_id": str(user.id)},
    )


Cursor Pagination
-----------------

Module: ``core.cursor``

Base64 encoding/decoding primitives for cursor-based pagination.  Each
repository defines its own cursor payload format; this module provides only
the encode/decode primitives.

.. function:: encode_cursor(value)

   :param str value: The raw cursor string to encode.
   :rtype: str

   Encode a cursor value as a URL-safe base64 string without padding::

       cursor = encode_cursor("2026-07-15T10:30:00Z_session_123")
       # "MjAyNi0wNy0xNVQxMDozMDowMFpfc2Vzc2lvbl8xMjM"

.. function:: decode_cursor(cursor)

   :param str cursor: The base64-encoded cursor string (with or without
       padding).
   :rtype: str
   :raises ValueError: If the cursor is malformed.

   Decode a URL-safe base64 cursor string::

       raw = decode_cursor("MjAyNi0wNy0xNVQxMDozMDowMFpfc2Vzc2lvbl8xMjM")
       # "2026-07-15T10:30:00Z_session_123"

Real-world usage in a repository::

    from core.cursor import encode_cursor, decode_cursor

    class SessionRepository:
        async def list_paginated(
            self, *, limit: int = 20, cursor: str | None = None
        ) -> tuple[list[Session], str | None]:
            query = select(Session).order_by(Session.created_at.desc()).limit(limit + 1)

            if cursor:
                decoded = decode_cursor(cursor)
                # Parse cursor value into a filter condition
                cursor_value = datetime.fromisoformat(decoded)
                query = query.where(Session.created_at < cursor_value)

            result = await self._db.execute(query)
            rows = result.scalars().all()

            next_cursor = None
            if len(rows) > limit:
                rows = rows[:limit]
                last = rows[-1]
                next_cursor = encode_cursor(last.created_at.isoformat())

            return list(rows), next_cursor


Prompt Manifest
---------------

Module: ``core.prompt_manifest``

Loads system-default prompt templates from a ``manifest.yaml`` and ``.jinja2``
files on disk.  Provides a caching loader and lookup helpers so the rest of
the system never needs to know about the file layout.

.. data:: PROMPTS_DIR

   :type: pathlib.Path

   Absolute path to the directory containing ``manifest.yaml`` and ``.jinja2``
   files.  Resolved as ``services/worker/prompts/`` relative to the module
   location::

       PROMPTS_DIR = Path(__file__).resolve().parent.parent / "services" / "worker" / "prompts"

.. data:: MANIFEST_FILENAME

   :type: str
   :value: ``"manifest.yaml"``

.. class:: PromptManifest(data)

   :param dict data: The parsed YAML content.

   Parsed manifest data with efficient lookup helpers.

   .. attribute:: version

      :type: int
      :default: ``1``

      Manifest schema version from the YAML.

   .. attribute:: templates

      :type: list[dict]

      Raw list of template dicts from the manifest.

   .. attribute:: by_name

      :type: dict[str, dict]

      Mapping of ``template_name → entry``.

   .. attribute:: by_type

      :type: dict[str, list[dict]]

      Mapping of ``type → [entries]``.

   .. method:: get_by_name(name)

      :param str name: Template name.
      :rtype: dict | None

      Return the manifest entry for a template name, or ``None``.

   .. method:: get_default_for_type(type)

      :param str type: Template type (e.g. ``"fact_extraction"``).
      :rtype: dict | None

      Return the manifest entry marked as type default, or ``None``.  Only
      one entry per type should have ``is_default_for_type: true``; if
      multiple are accidentally marked, the first match wins.

   .. method:: get_default_names()

      :rtype: list[str]

      Return the template names of all type-default entries.

   .. method:: get_template_text(file_name)

      :param str file_name: Relative filename from the manifest
          (e.g. ``"extract_facts_v4.jinja2"``).
      :rtype: str
      :raises FileNotFoundError: If the file does not exist inside
          :data:`PROMPTS_DIR`.

      Read the actual prompt template text from disk.

.. function:: load_manifest(*, reload=False)

   :param bool reload: If ``True``, bypass the cache and re-read from disk.
   :rtype: PromptManifest
   :raises FileNotFoundError: If ``manifest.yaml`` does not exist.
   :raises yaml.YAMLError: If the manifest file is malformed.

   Load and return the parsed prompt manifest.  Results are cached
   module-globally across calls::

       manifest = load_manifest()
       entry = manifest.get_default_for_type("fact_extraction")
       if entry:
           text = manifest.get_template_text(entry["file"])

.. function:: invalidate_manifest_cache()

   :rtype: None

   Clear the module-level manifest cache.  The next call to
   :func:`load_manifest` will re-read from disk (useful in tests or after
   deploys)::

       invalidate_manifest_cache()
       new_manifest = load_manifest()  # forces re-read



Org Config
----------

Module: ``core.platform_config``

Per-user configuration resolution — cache-first, DB-authoritative.  Every
request path and background worker that needs user-level settings (LLM,
embeddings, graph, behaviour) should resolve them through this module.
See :ref:`configuration-and-secrets` for the full model.

**Resolution order:**

1. **Redis cache** (key ``platform_config:{user_id}``, TTL 300s) —
   performance only.  Cache failures are logged at ERROR and the read
   continues to the DB.
2. **``users.config_override`` JSONB** — the authoritative store.  DB
   failures propagate as hard errors.

There is **no** env-var fallback — if a field is not set in the DB it is
returned as ``None`` and the caller decides what to do.

.. data:: PLATFORM_CONFIG_CACHE_TTL

   :type: int
   :value: ``300``

   TTL in seconds for cached platform config (5 minutes).

.. data:: CACHE_KEY_PREFIX

   :type: str
   :value: ``"platform_config"``

   Redis key prefix for cached platform config.

.. function:: get_platform_config(user_id, redis=None, db=None, *, skip_cache=False)

   :param UUID user_id: The user UUID.
   :param redis: An optional async Redis client.  When ``None``, caching is
       skipped.
   :type redis: redis.asyncio.Redis | None
   :param db: Async DB session for the ``users.config_override`` read.
       Required on a cache miss.
   :type db: AsyncSession | None
   :param bool skip_cache: If ``True``, bypass cache and always fetch from
       the DB.
   :rtype: PlatformConfigBase
   :raises RuntimeError: If *db* is ``None`` on a cache miss.

   Fetch the stored config for a user: cache → DB.  There is no env-var
   fallback — every field is returned as stored in ``users.config_override``.
   Unset fields are ``None`` (except ``graph_backend``, which defaults to
   ``"falkordb"`` when absent)::

       config = await get_platform_config(user_id=user.id, redis=redis_client, db=db)
       api_key = config.llm_api_key  # str | None

Writes go through ``UserConfigService.update_override`` (deep-merge patch
into ``config_override``; cache invalidation failure aborts the save) —
see :ref:`configuration-and-secrets`.

Additional Core Infrastructure
------------------------------

The following modules are part of ``core/`` but are documented separately due
to their scope and domain-specific nature.


Graph Backend Dispatcher (`core.graph_backend`)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Module: ``core.graph_backend``

Provides :class:`GraphBackendDispatcher` — a registry of backend **classes**
(not instances) and a :meth:`resolve_and_create` factory that selects and
instantiates the per-user graph backend based on ``platform_config.graph_backend``.

* Registered backends: ``"surrealdb"``, ``"postgres"``, ``"falkordb"``.
* ``graph_backend="none"`` or ``None`` → graph features disabled, returns
  ``None``.
* :func:`init_dispatcher()` creates and populates the dispatcher — call once
  during the application lifespan.

See ``packages/graph_backend/`` for the ``GraphBackend`` ABC and concrete
implementations.


Email Configuration (`core.email`)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Module: ``core.email``

Typed SMTP configuration extracted from runtime :class:`Settings`.

.. class:: EmailConfig

   :param str host: SMTP server hostname.
   :param int port: SMTP server port.
   :param str username: SMTP username (empty = no auth).
   :param str password: SMTP password (empty = no auth).
   :param str from_addr: ``From:`` address.
   :param bool use_tls: Use implicit TLS on connect.
   :param bool start_tls: Use STARTTLS.

   Has :attr:`__slots__` for memory efficiency.

   .. classmethod:: from_settings(settings)

      :param Settings settings: The initialised ``Settings`` instance.
      :rtype: EmailConfig

   Usage::

       from core.email import EmailConfig
       from core.config import get_settings

       email_cfg = EmailConfig.from_settings(get_settings())
       # email_cfg.HOST == settings.SMTP_HOST

.. function:: build_email_message(to, subject, html_body, text_body=None, from_addr="noreply@openzync.tech")

   :param str to: Recipient email address.
   :param str subject: Email subject line.
   :param str html_body: HTML body content.
   :param text_body: Optional plain-text fallback.  If ``None``, a crude
       HTML-stripped version is used.
   :type text_body: str | None
   :param str from_addr: Sender address.
   :rtype: email.message.EmailMessage

   Build a multi-part email message with HTML and plain-text alternatives::

       msg = build_email_message(
           to="user@example.com",
           subject="Your OTP code",
           html_body="<p>Your code is 123456</p>",
       )


LLM Abstraction (`core.llm` and `core.llm_backends`)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Module: ``core.llm`` defines the :class:`LLMBackend` ABC, the
:class:`LLMBackendRegistry`, the :class:`LLMProvider` enum, and the
:func:`resolve_backend` factory.

Module: ``core.llm_backends`` provides concrete implementations:
:class:`OllamaBackend`, :class:`OpenAIBackend`, :class:`AzureBackend`,
:class:`AnthropicBackend`.

These modules are documented in the ``LLM Infrastructure`` domain document
(:doc:`llm`).


SurrealDB Connection Pool (`core.surreal_pool`)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Module: ``core.surreal_pool``

Per-user SurrealDB connection pool created lazily and cached by ``user_id``.
Each org gets its own :class:`AsyncSurreal` connection using credentials from
:class:`PlatformConfigBase`.  Thread safety via per-user ``asyncio.Lock``.

.. class:: SurrealConnectionPool

   .. method:: get_or_create(user_id, platform_config)

      :param UUID user_id: Organisation UUID.
      :param PlatformConfigBase platform_config: Platform config with SurrealDB credentials.

   .. method:: close_all()

      Close all pooled connections on shutdown.

See the ``SurrealDB`` domain documentation for full details.


Design Principles
-----------------

The ``core/`` package enforces these non-negotiable design rules:

1. **Fail-fast runtime settings.**  Missing required ``OZ_*`` env vars
   (``OZ_SECRET_KEY``, ``OZ_DATABASE_URL``) abort startup via
   :func:`get_settings` — never a silent default.

2. **No silent degradation.**  Infrastructure errors
   (:class:`CacheUnavailableError`, :class:`DatabaseUnavailableError`, ...)
   always propagate as HTTP 503 — never swallowed, never served stale data.

3. **Two config planes, no mixing.**  System settings come from ``OZ_*``
   env vars; per-user/platform fields live in ``users.config_override``
   (DB-authoritative, Redis-cached) with no env-var fallback.  See
   :ref:`configuration-and-secrets`.

4. **One-time initialisation.**  :class:`Settings`, :class:`ARQPool`, and
   the :class:`PromptManifest` cache are populated once at startup and
   accessed through singleton accessors thereafter.
