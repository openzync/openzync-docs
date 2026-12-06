Release Notes
=============

Operator-facing changes for each OpenZync release. Entries start at v1.0.1;
v1.0.0 is not backfilled here.

v1.1.0 (2026-12-06)
-------------------

Breaking changes
~~~~~~~~~~~~~~~~

* **Organizations are removed.** The singleton/root org is dropped and all
  data is re-keyed from ``org_id`` to ``user_id`` (migration ``0069`` drops
  org FKs/columns and rewires RLS to ``user_isolation``, ``0070`` drops the
  org lookup policies; destructive drop-and-replace — org-scoped rows are
  not migrated). Per-user overrides replace org config:
  ``GET/PATCH /v1/me/config`` is canonical, returning
  ``{override, effective}``, ``PATCH`` takes a ``{config}`` envelope, and
  the ``/v1/auth/me/config`` alias is gone. ``GET /v1/admin/stats`` no
  longer accepts or returns org scope, and the SDK ``UserResponse`` is now
  ``id``-only — all org fields are removed.

* **Project member invites are email-only and require approval.**
  ``POST /v1/projects/{project_id}/members`` now takes ``{email, role}``
  only (sending ``user_id`` is a ``422``), normalizes with
  ``strip().lower()``, and always creates a ``pending`` invite (``201``,
  ``ProjectMemberResponse.status``). New
  ``POST .../members/approve|reject`` (body ``{user_id?}``, defaults to the
  caller; invitee-self or superadmin only) and
  ``GET /v1/me/project-approvals`` (own pendings) handle the approval flow;
  ``GET /members`` returns all statuses, and
  ``DELETE .../members/{user_id}`` revokes a pending invite or removes an
  active member. Membership gates and counts are active-only (migration
  ``0079`` backfills ``status=active``). Unknown emails branch on
  ``registration_mode``: ``open`` invites and adds (``201``), ``invite_only``
  returns ``403``.

* **Platform-config writes are removed.** Both
  ``PATCH /admin/platform-config`` and ``PUT /admin/platform-config`` are
  gone — per-user configuration writes now go exclusively through
  ``PATCH /v1/me/config``. ``GET /admin/platform-config``,
  ``GET /admin/platform-config/defaults``, and
  ``POST /admin/platform-config/test`` are unchanged, except that
  ``GET /admin/platform-config`` and ``GET/PATCH /v1/me/config`` no longer
  return ``system_managed_fields``. The
  ``GET /admin/system/settings`` and
  ``POST /admin/system/settings/{key}/reveal`` endpoints are also removed.

* **System-level config keys are removed.** The system config surface no
  longer accepts or returns the ``llm_*`` / ``reranker_*`` / ``graph_*`` /
  ``context_cache_ttl`` keys, the system ``enrichment`` block, or
  ``enrichment_gate`` — unknown keys are rejected. LLM, reranker, graph,
  and cache defaults now live in per-user config only. The enrichment gate
  moves to per-user config as ``enrichment_gate{enabled, threshold 0-1}``
  with the model fixed to ``OpenZync/enrichment-gating-v1`` (a ``model``
  subkey is stripped, never honored; legacy ``true``/``false`` values are
  still accepted and coerced). Stored root values for the removed keys are
  stripped by migration.

* **The ``approval`` registration mode is removed.** ``registration_mode``
  is now only ``open`` or ``invite_only`` (requesting ``approval`` is a
  ``422``, and the check constraint no longer allows it). Signup no longer
  returns a pending-approval response — it returns ``SignupResponse`` — and
  a stored ``registration_mode='approval'`` is migrated to
  ``'invite_only'`` by migration ``0094``. Project-member invite approval
  (above) is unaffected.

* **Fresh instances no longer get an automatic root superadmin.** Boot-time
  platform-root seeding is removed. Bootstrap is now one-time via the
  public ``POST /v1/auth/setup`` ``{password}`` (``201`` on first call,
  ``403`` thereafter, throttled), and ``GET /ready`` reports
  ``needs_setup`` (``503``) until setup completes. Existing instances are
  unaffected.

* **The Postgres graph backend and its tables are dropped.** Any config
  with ``graph_backend=postgres`` is rejected with ``410 Gone`` directing
  migration to FalkorDB — only ``surrealdb`` and ``falkordb`` remain — and
  migration ``0093`` drops the Postgres ``graph_entities``,
  ``graph_episode_entities``, ``graph_observations``, and
  ``graph_relationships`` tables. Fact entity columns are now plain UUID
  references with no DB FK, ``GET /ready`` no longer reports
  ``pending_edge_sync``, and the edge-reconcile cron scans the graph
  backend instead of the dropped tables.

* **Prompt templates are disk-only.** The
  ``GET/PUT/POST/DELETE /v1/admin/org/prompts*`` endpoints are removed and
  the ``prompt_templates`` table is dropped (migration ``0061``) — custom
  per-org template edits are lost. Prompts now resolve from
  ``services/worker/prompts/manifest.yaml`` plus ``.jinja2`` files cached at
  startup; change defaults via git. The custom-instructions endpoints are
  unaffected.

* **Per-org blob storage config is removed.** The ``backend``,
  ``s3_endpoint_url``/``region``/``access_key``/``secret_key``/``bucket``,
  ``max_blob_size_mb``, and ``image_extraction`` keys no longer exist in
  org config (``to_blob_storage_config()`` is deleted) and are configured
  globally via ``OZ_S3_*``/``OZ_BLOB_*`` env vars. Migration ``0077``
  strips the keys from stored config JSONB, and the org-config test
  endpoint's domains are now ``llm|graph``.

* **API keys are restricted to the ``project:*`` permission vocabulary**
  and the ``api_keys.user_id`` column is dropped — ``created_by`` is now
  the single owner column (``NOT NULL``, ``ON DELETE CASCADE``, RLS owner,
  tenant scope, and API-key request identity). ``POST
  /v1/projects/{project_id}/api-keys`` rejects any non-project permission
  (e.g. ``members:write``, ``platform:manage``) with a ``422`` instead of
  silently dropping it; the grant is still capped to the creator's own
  permission set, and ``ApiKeyResponse.created_by`` is now required
  (migration ``0092``).

* **The ``organizations.plan`` column is removed** (migration ``0063``).
  The ``plan`` field is gone from ``POST /admin/organizations``; stale
  callers that still send it get a silent-ignore ``201``. The column never
  gated any behavior, so nothing else changes.

* **Auth cookie behavior changed.** ``POST /v1/auth/logout`` is now public
  and idempotent: it clears the ``rt`` cookie and revokes the token family
  when present. ``POST /v1/auth/refresh`` accepts the ``rt`` HttpOnly
  cookie as a fallback (the ``refresh_token`` body field is now optional),
  and all token issuers now set the ``rt`` HttpOnly ``SameSite=Lax``
  ``Path=/v1/auth`` cookie alongside the body token — login must set it.

* **Corrupt idempotency entries now return ``503``** with a metric instead
  of being treated as new.

* Internal: ``resolve_enrichment`` drops from 4 args to 3 (callers pass
  user-effective config only), and the enrichment bit constants move to
  ``core/enrichment_bits.py`` (workers re-export them, so existing import
  paths keep working). A duplicate ``admin_schemas`` router include was
  removed with no API change.

Upgrade steps
~~~~~~~~~~~~~

1. Back up before upgrading: the ``0069``/``0070`` org removal is a
   destructive drop-and-replace and org-scoped rows are not migrated.
2. Apply migrations ``0061`` through ``0095`` in order — every revision
   added since v1.0.1: ``0061_drop_prompt_templates``,
   ``0062_custom_instructions_unique_name_guard``,
   ``0063_drop_organizations_plan``, ``0064_addon_states``,
   ``0065_singleton_root_org``, ``0066_instance_settings``,
   ``0067_restrict_user_org_fk``, ``0068_restrict_org_fks``,
   ``0069_drop_org_add_user``, ``0070_drop_lookup_policies``,
   ``0071_dialog_classifications_user_episode_unique``,
   ``0072_drop_addon_tables``, ``0073_strip_llm_reranker_root_config``,
   ``0074_strip_graph_cache_root_config``,
   ``0075_strip_enrichment_root_config``, ``0076_org_enrichment_gate``,
   ``0077_strip_blob_storage_org_config``,
   ``0078_drop_organization_llm_config``, ``0079_project_member_status``,
   ``0080_collapse_to_admin_member``, ``0081_drop_org_legacy_columns``,
   ``0082_platform_manage_backfill``, ``0083_unify_llm_provider_fields``,
   ``0084_merge_azure_endpoint_into_llm_base_url``,
   ``0085_strip_graph_connection_platform_config``,
   ``0086_drop_custom_instruction_target_id``,
   ``0087_custom_instructions_scope_check``,
   ``0088_user_verified_hybrid_permissions_subset``,
   ``0089_rewrite_graph_backend_none_to_null``,
   ``0090_root_full_permissions_backfill``, ``0091_denom_episode_blobs``,
   ``0092_api_keys_created_by_owner``, ``0093_drop_pg_graph_tables``,
   ``0094_remove_registration_approval``, and
   ``0095_add_users_invited_by_id``.
3. Move any Postgres graph backend to FalkorDB/SurrealDB before applying
   migration ``0093``. Configs still selecting ``postgres`` are rejected
   with ``410 Gone``; on current deployments the PG graph tables are empty.
4. Move blob storage settings into ``OZ_S3_*``/``OZ_BLOB_*`` env vars —
   per-org blob config no longer exists and migration ``0077`` strips the
   stored keys.
5. Move LLM, reranker, graph, cache, and enrichment settings into
   per-user config via ``PATCH /v1/me/config`` with the ``{config}``
   envelope. Delete callers of ``PATCH``/``PUT /admin/platform-config``,
   the system config keys, and ``GET``/``POST /admin/system/settings``;
   stop reading ``system_managed_fields``.
6. Update member flows to email-only invites and handle the new pending
   approval flow (``approve``/``reject``, ``GET /v1/me/project-approvals``).
   Audit webhook URLs (``https`` only now) and blob uploads
   (``svg``/``html``/``xml`` now rejected; see Security fixes).
7. Fresh instances only: bootstrap once with ``POST /v1/auth/setup``
   ``{password}`` — there is no automatic root superadmin any more.
8. Bump companion clients to their 1.1.0 releases (Python SDK, MCP server)
   so the email-only member, user-config, and org-removal contracts match
   the server.

Security fixes
~~~~~~~~~~~~~~

* **Webhook endpoints must use ``https``.** Plain-http URLs are rejected
  at create/update (SSRF + credential leakage over cleartext) and
  re-checked at delivery: DNS names are resolved and refused when any IP
  is private/loopback/link-local/multicast/reserved/unspecified (nip.io
  wildcards, rebinding), with manual redirect following (max 3 hops)
  re-checking every hop before fetching.
* **Blob uploads enforce a strict allowlist** (pdf, doc, docx,
  octet-stream, png, jpeg, plain text). ``svg``/``html``/``xml`` and any
  ``+xml`` type are rejected at the boundary (``422``) since stored blobs
  are served back to browsers and active content executes in the app
  origin.
* **API keys can no longer escalate beyond their creator.** Keys are
  restricted to the ``project:*`` vocabulary with non-project permissions
  rejected (``422``) instead of silently dropped, grants stay capped to
  the creator's own effective permissions, and ``created_by`` is the
  single owner column for RLS and tenant scope (migration ``0092``).

v1.0.1 (2026-11-05)
-------------------

Breaking changes
~~~~~~~~~~~~~~~~

* **The project memory wipe is now organization-gated.** The wipe endpoint
  (``DELETE /v1/projects/{project_id}/memory``) resolves the project inside
  the caller's organization before deleting anything. Wiping a project that
  belongs to another organization, or that is archived or missing, returns
  ``404`` instead of deleting by the bare ``project_id``. Callers that cached
  project IDs across organizations must re-resolve them through an org-scoped
  listing.

* **Episode and fact ``UPDATE`` statements carry an ``organization_id``
  predicate.** Every episode and fact update is now filtered by the caller's
  organization, so a row belonging to another tenant can no longer be matched
  or updated by row ID alone.

* **A wildcard CORS origin is a startup error.** A ``CORS_ORIGINS`` value
  containing ``*`` now aborts startup instead of being accepted. The API
  always serves ``allow_credentials=True``, which a wildcard cannot legally
  combine with — browsers reject the pair, and tolerating it leaks
  credentials. List explicit origins only.

Upgrade steps
~~~~~~~~~~~~~

1. Apply migration ``0060`` (``0060_force_rls_all_org_tables``), which sets
   ``FORCE ROW LEVEL SECURITY`` on every table carrying an
   ``organization_id`` column. The migration **raises** and names any such
   table that has no ``org_isolation_*`` policy — add that policy first. There
   is no fallback: forcing RLS onto a policyless table denies every row, so
   the upgrade refuses to continue and the table stays fail-closed.
2. Set explicit ``OZ_CORS_ORIGINS`` (comma-separated origins, no ``*``) before
   restarting. A wildcard now prevents the API from starting.
3. Bump companion clients to their 1.0.1 releases (Python SDK, MCP server,
   dashboard) so the new wipe semantics and org-scoped behavior match the
   server.
4. No re-embedding is required — the embedder is the same frozen model as
   v1.0.0, so stored vectors remain compatible.

Security fixes
~~~~~~~~~~~~~~

* **MFA is bound to the login session's email.** Verification uses the email
  recorded when the session was created, not caller-supplied input, closing a
  session-fixation path where an attacker could verify their own OTP against a
  victim's login. Sessions minted before the binding existed fail closed and
  require a fresh login.
* **Deactivated and soft-deleted accounts are nonexistent across every OTP
  flow** — verify, password reset, send, and login-OTP. Codes can no longer be
  issued for or verified against a disabled account, and responses stay
  indistinguishable from an unknown email.
* **API keys are capped at their creator's permissions** and restricted to the
  ``project:*`` permission vocabulary, so a key can never escalate beyond the
  user who created it. Creation with no in-scope permission is rejected.
* **Self-permission changes are rejected.** A member can no longer change
  their own permission set, non-admin grants are capped at the actor's own
  effective permissions, and permission changes fail loudly while the
  authorization cache is unavailable.
* **The hardcoded admin root password is gone.** An unset root password now
  gets a random one-time password, and the seed still forces a change at first
  login.
* **Webhook signing secrets are encrypted at rest** with Fernet
  (``core.crypto``, AAD = endpoint ID): encrypted before create, rotate, or
  update, decrypted only at sign time. Crypto failures surface as a
  fail-loud ``502`` with no plaintext fallback, and a missing
  ``OZ_SECRET_KEY`` fails startup.
* **RBAC cache keys are scoped per ``(user_id, org_id)``** for roles,
  permission sets, and the must-change-password flag, so a user with roles in
  two organizations can no longer read one organization's cached role from the
  other's lookup.
* **RLS bypass reset is hardened** with a nested rollback, so a failed reset
  always releases the transaction instead of leaving tenant bypass enabled.
* Blob uploads verified with libmagic before dispatch, with generic
  ``application/octet-stream`` claims resolved by content detection instead of
  trusted as-is.

Reliability and performance
~~~~~~~~~~~~~~~~~~~~~~~~~~~

* **HNSW index usage restored** on episode and fact vector search: results are
  ordered by the raw ``<=>`` operator instead of the ``score`` SELECT alias,
  which previously forced a sequential scan plus full sort. Result sets are
  unchanged — only the query plan.
* **Hybrid retrieval degrades per leg.** A failing leg reports ``degraded``
  with the offending ``failed_legs`` instead of failing the whole query; legs
  run concurrently on sibling RLS-bound sessions and fall back to sequential
  execution when no sibling-session factory is available.
* **Ingest deduplication is atomic.** The dedupe claim is a single
  ``SET NX EX`` with token-checked release, accepted batches return ``202``
  with a ``Location`` header, and dedupe entries expire after 48 hours.
* **Post-commit failures keep the ``202``.** Context-cache purge and webhook
  emission failures no longer turn a committed ingest into a ``500``; the
  failure is logged and the response contract is preserved.
* **Uploads are capped at 10 files and 200 MB per request.**
* **Degraded startup is explicit.** ``/health`` returns ``200`` for liveness
  while ``/ready`` returns ``503`` with ``pending_edge_sync`` until graph edge
  sync catches up.
* **Leader-guarded scheduled work.** Cron jobs, cache prewarm, and seeding run
  on a single replica instead of every replica.
* **Pool budgets are explicit** — 4 + 1 for the database, 10 for FalkorDB.
* **Batch ingest latency work** removes per-item round trips from the batch
  path, so large writes no longer pay call overhead per record.

Companion releases
~~~~~~~~~~~~~~~~~~

* **openzync-core 1.0.1** — organization-gated wipes, org-scoped update
  predicates, the CORS wildcard startup guard, and the security and retrieval
  fixes above.
* **Python SDK 1.0.1** — unified retry loops across JSON and multipart
  requests, pagination that stops on a null cursor, a 60-second project-ID
  cache TTL, and a loud failure when version metadata is missing instead of a
  fabricated version.
* **MCP server 1.0.1** — added a ``/health`` route with a matching container
  probe, returned per-type memory results unsliced, and respected the
  ``get_user_graph`` limit with null-safe search scores.
* **Dashboard 1.0.1** — token access centralized behind ``tokenStorage`` with
  a bounded GET cache and security headers, plus sessions that survive reloads
  and cross-tab token rotation.
