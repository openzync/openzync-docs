.. Source of truth: openzync-core/core/exceptions.py, middleware/auth.py,
   middleware/rate_limit.py, dependencies/*.py. Regenerate via grep for
   ``code: str =`` (exceptions) and ``title=`` (auth.py).

=================
API Error Catalog
=================

API errors are RFC 7807 ``problem+json`` responses. The ``type`` field is
``https://errors.openzync.tech/{code}`` and resolves to the matching section on
this page; look up your code here when debugging. Infrastructure failures are
never silently swallowed.

.. _cursor_expired:

--------------
cursor_expired
--------------

.. raw:: html

   <span id="cursor_expired"></span>

**HTTP 400 — Cursor Expired.** Pagination cursor is malformed, stale, or from
an older cursor version. Restart pagination from the first page; do not retry
with the same cursor.

.. _api_key_expired:

---------------
api_key_expired
---------------

.. raw:: html

   <span id="api_key_expired"></span>

**HTTP 401 — API Key Expired.** The API key is past its expiry. Use a valid,
unexpired key; create a new key if this one cannot be renewed.

.. _api_key_revoked:

---------------
api_key_revoked
---------------

.. raw:: html

   <span id="api_key_revoked"></span>

**HTTP 401 — API Key Revoked.** The API key has been revoked. Use a different
valid key; a revoked key will not become valid again.

.. _authentication_error:

--------------------
authentication_error
--------------------

.. raw:: html

   <span id="authentication_error"></span>

**HTTP 401 — Authentication Error.** Authentication credentials are missing or
invalid. Provide valid credentials and retry; do not retry unchanged.

.. _authentication_required:

-----------------------
authentication_required
-----------------------

.. raw:: html

   <span id="authentication_required"></span>

**HTTP 401 — Authentication Required.** No Authorization header was sent. Send
``Authorization: Bearer <api_key or jwt>``.

.. _empty_credentials:

-----------------
empty_credentials
-----------------

.. raw:: html

   <span id="empty_credentials"></span>

**HTTP 401 — Empty Credentials.** The Authorization header has no credentials
after the ``Bearer`` scheme. Send a non-empty API key or JWT.

.. _invalid_api_key:

---------------
invalid_api_key
---------------

.. raw:: html

   <span id="invalid_api_key"></span>

**HTTP 401 — Invalid API Key.** The provided API key is not valid. Check the
key is complete and correct; do not blind-retry the same key.

.. _invalid_authorization_scheme:

----------------------------
invalid_authorization_scheme
----------------------------

.. raw:: html

   <span id="invalid_authorization_scheme"></span>

**HTTP 401 — Invalid Authorization Scheme.** The Authorization header does not
use the ``Bearer`` scheme. Resend it using the Bearer scheme.

.. _invalid_token:

-------------
invalid_token
-------------

.. raw:: html

   <span id="invalid_token"></span>

**HTTP 401 — Invalid Token.** JWT verification failed: the token is invalid or
expired. Obtain a fresh valid token and retry.

.. _invalid_token_claims:

--------------------
invalid_token_claims
--------------------

.. raw:: html

   <span id="invalid_token_claims"></span>

**HTTP 401 — Invalid Token Claims.** The JWT does not contain the required
``sub`` (user_id) claim. Use a properly minted token containing ``sub``.

.. _invalid_token_type:

------------------
invalid_token_type
------------------

.. raw:: html

   <span id="invalid_token_type"></span>

**HTTP 401 — Invalid Token Type.** The JWT ``type`` claim is not ``access``.
Only access tokens are accepted; present an access token.

.. _authorization_error:

-------------------
authorization_error
-------------------

.. raw:: html

   <span id="authorization_error"></span>

**HTTP 403 — Authorization Error.** Authenticated, but you do not have
permission for this action (also: JWT password-change-required gate). Fix
permissions or complete the required password change; do not blind-retry.

.. _edge_not_found:

--------------
edge_not_found
--------------

.. raw:: html

   <span id="edge_not_found"></span>

**HTTP 404 — Edge Not Found.** The requested edge was not found in the
knowledge graph. Verify the edge exists and the identifier is correct.

.. _entity_not_found:

----------------
entity_not_found
----------------

.. raw:: html

   <span id="entity_not_found"></span>

**HTTP 404 — Entity Not Found.** The requested entity was not found in the
knowledge graph. Verify the entity exists and the identifier is correct.

.. _episode_not_found:

-----------------
episode_not_found
-----------------

.. raw:: html

   <span id="episode_not_found"></span>

**HTTP 404 — Episode Not Found.** The requested episode was not found. Verify
the episode identifier; a just-committed episode may not yet be visible.

.. _not_found:

---------
not_found
---------

.. raw:: html

   <span id="not_found"></span>

**HTTP 404 — Not Found.** The requested resource does not exist. Verify the
path and identifier; do not blind-retry the same request.

.. _conflict:

--------
conflict
--------

**HTTP 409 — Conflict.** The request conflicts with the current state of the
resource, or the resource already exists. Reconcile the current state before
retrying.

.. _gone:

----
gone
----

**HTTP 410 — Gone.** The requested resource is gone (hard-removed backend).
Stop using it and use a supported alternative; do not retry.

.. _payload_too_large:

-----------------
payload_too_large
-----------------

.. raw:: html

   <span id="payload_too_large"></span>

**HTTP 413 — Payload Too Large.** The request body exceeds the maximum allowed
size. Reduce the payload size and retry.

.. _validation_error:

----------------
validation_error
----------------

.. raw:: html

   <span id="validation_error"></span>

**HTTP 422 — Validation Error.** The request payload is invalid (business-rule
validation). Correct the payload from the error detail; do not retry unchanged.

.. _rate_limit_exceeded:

-------------------
rate_limit_exceeded
-------------------

.. raw:: html

   <span id="rate_limit_exceeded"></span>

**HTTP 429 — Rate Limit Exceeded.** You have exceeded the rate-limit allowance.
Respect the ``Retry-After`` header and slow down before retrying.

.. _too_many_requests:

-----------------
too_many_requests
-----------------

.. raw:: html

   <span id="too_many_requests"></span>

**HTTP 429 — Too Many Requests.** Too many authentication attempts. Wait before
retrying and respect ``Retry-After`` if the response provides one.

.. _internal_error:

--------------
internal_error
--------------

.. raw:: html

   <span id="internal_error"></span>

**HTTP 500 — Internal Error.** An unexpected server error occurred, with no
more specific mapping. There is no client fix; treat it as a server fault.

.. _internal_server_error:

---------------------
internal_server_error
---------------------

.. raw:: html

   <span id="internal_server_error"></span>

**HTTP 500 — Internal Server Error.** The authentication service is
misconfigured or temporarily unavailable (auth middleware). There is no client
fix; treat it as a server fault.

.. _external_service_error:

----------------------
external_service_error
----------------------

.. raw:: html

   <span id="external_service_error"></span>

**HTTP 502 — External Service Error.** An external dependency (LLM, DB, S3,
etc.) returned an error or timed out. Generally transient: retry later.

.. _llm_configuration_error:

-----------------------
llm_configuration_error
-----------------------

.. raw:: html

   <span id="llm_configuration_error"></span>

**HTTP 502 — LLM Configuration Error.** No LLM backend could be resolved
because the per-user LLM configuration is missing or invalid (keys, model
names, endpoints). Fix the configuration; retrying unchanged will fail the same
way.

.. _llm_structured_output_error:

---------------------------
llm_structured_output_error
---------------------------

.. raw:: html

   <span id="llm_structured_output_error"></span>

**HTTP 502 — LLM Structured Output Error.** LLM output failed validation
against the expected schema after all validation retries. Inspect the
``validation_error`` detail; generally transient, so a later retry may succeed.

.. _cache_unavailable:

-----------------
cache_unavailable
-----------------

.. raw:: html

   <span id="cache_unavailable"></span>

**HTTP 503 — Cache Unavailable.** The cache service (Redis/Memcached) cannot be
reached. Generally transient: retry later.

.. _database_unavailable:

--------------------
database_unavailable
--------------------

.. raw:: html

   <span id="database_unavailable"></span>

**HTTP 503 — Database Unavailable.** The primary or replica database cannot be
reached. Generally transient: retry later.

.. _graph_backend_unavailable:

-------------------------
graph_backend_unavailable
-------------------------

.. raw:: html

   <span id="graph_backend_unavailable"></span>

**HTTP 503 — Graph Backend Unavailable.** The graph database backend cannot be
reached. Generally transient: retry later.

.. _metrics_unavailable:

-------------------
metrics_unavailable
-------------------

.. raw:: html

   <span id="metrics_unavailable"></span>

**HTTP 503 — Metrics Unavailable.** The metrics collection backend cannot be
reached. Generally transient: retry later.

.. _pii_unavailable:

---------------
pii_unavailable
---------------

.. raw:: html

   <span id="pii_unavailable"></span>

**HTTP 503 — PII Unavailable.** The PII policy or redaction backend could not
be reached (fail-closed). Retry after 30 seconds (``Retry-After: 30``); do not
assume content was safely redacted.

.. _rate_limit_unavailable:

----------------------
rate_limit_unavailable
----------------------

.. raw:: html

   <span id="rate_limit_unavailable"></span>

**HTTP 503 — Rate Limit Unavailable.** Rate-limiting infrastructure
(Redis/backend) cannot be reached; the request is rejected fail-closed.
Generally transient: retry later.

.. _search_leg_failed:

-----------------
search_leg_failed
-----------------

.. raw:: html

   <span id="search_leg_failed"></span>

**HTTP 503 — Search Leg Failed.** A single search retrieval leg (vector,
keyword, graph, etc.) failed; the detail names the leg. Generally transient:
retry later.

.. _service_unavailable:

-------------------
service_unavailable
-------------------

.. raw:: html

   <span id="service_unavailable"></span>

**HTTP 503 — Service Unavailable.** A shared infrastructure component (cache,
database, rate-limiter, metrics, graph store, or the authentication service) is
unavailable. Generally transient: retry later.

.. _graph_timeout:

-------------
graph_timeout
-------------

.. raw:: html

   <span id="graph_timeout"></span>

**HTTP 504 — Graph Timeout.** The graph database operation exceeded the
configured timeout. Generally transient: retry later.
