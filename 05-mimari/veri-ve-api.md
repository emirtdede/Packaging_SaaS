# Veri modeli ve API sözleşmesi

## PostgreSQL logical schema
IDs UUID/ULID; timestamps UTC; foreign keys and tenant scoping; soft-delete where required, retention explicit. Table names indicative; migrations needed. unique constraints included.

| Entity | Essential fields / constraints |
|---|---|
| users | id, email normalized unique, display_name, locale, auth_subject unique, status |
| workspaces | id, owner_ref, slug, locale, defaults |
| memberships | workspace_id,user_id,role; unique pair |
| invites | workspace_id, email, role, token_hash unique, expires_at, used_at |
| templates | id, stable_code unique, category, slug, status |
| template_versions | id, template_id, version, schema_json, source_ref, rights_id, algorithm_version, qa_status, published_at; unique template/version; immutable publish |
| material_profiles | id, workspace nullable for public, family, revision, thickness/allowance schema, grain, provenance |
| projects | id, workspace_id, owner_id, type, title, current_revision, archived_at, lock_version |
| project_revisions | id, project_id, parent_id, template_version_id, material_profile_id, params_json, geometry_hash, artwork_scene_json, created_by, created_at; immutable |
| assets | id, workspace_id, storage_key unique, mime, bytes, sha256, scan_state, license_ref, retention |
| revision_assets | revision_id, asset_id, purpose; reference integrity |
| jobs | id, workspace_id, revision_id, kind, input_hash, status, attempt, lease_until, error_code, idempotency_key, timestamps; unique workspace/key |
| artifacts | id, job_id, storage_key, format, size, checksum, expires_at |
| shares | id, workspace_id, revision_id, token_hash unique, rights_json, expires_at, revoked_at |
| subscriptions | workspace_id, provider_ref unique, plan_id, status, current_period_end |
| entitlements | workspace_id, plan_revision, capabilities, limits |
| usage_ledger | workspace_id, operation_id, type reserve/commit/release, units, period, created_at; unique operation/type |
| api_keys | id, workspace_id, prefix, hash, scopes, expires_at, revoked_at |
| production_lines | id, workspace_id, version, constraints_json, rates_json, currency |
| quotes | id, workspace_id, revision_id, nesting_snapshot, price_version, amount_decimal, currency, assumptions |
| audit_events | id, tenant, actor, action, resource, sanitized_diff, timestamp |
| outbox | id, type, payload, created_at, published_at; durable |
| billing_events | provider_event_id unique, verified_at, processing_status, safe payload ref |
| content_revisions | slug, locale, version, body, status, reviewer, published_at |

## API principles
REST `/v1`, JSON for metadata; authenticated cookie session with CSRF for web or scoped bearer keys for API. Never accept workspace from untrusted header without membership. Pagination opaque cursor stable sort; limit capped. Version pin on model geometry requests; response geometryHash. Error RFC 9457 style or equivalent: status, code, detail safe, requestId, issues[path,code,min,max]. `If-Match` project mutation, 409 conflict; Idempotency-Key for job, checkout and AI. 429 + Retry-After. Async 202 job id and status URL, signed download generated after authorization. API version separate from model version.

| Method / path | Purpose | Guard |
|---|---|---|
| GET /v1/templates | Search/filter/facets | public rate limit |
| GET /v1/templates/{id}/versions/{version} | Parameter schema, capabilities | published/read |
| POST /v1/geometry/preview | Canonical params → geometry | demo budget or project permission |
| POST /v1/geometry/dimensions | Part bbox, area and lengths | scoped API/plan |
| GET/POST /v1/projects | List/create | membership/editor |
| GET/PATCH /v1/projects/{id} | Read/rename/archive | resource role + ETag |
| POST /v1/projects/{id}/revisions | Save snapshot | editor + If-Match |
| GET /v1/projects/{id}/revisions | History | viewer |
| POST /v1/assets/uploads | Initiate presigned upload | editor, size limit |
| POST /v1/assets/{id}/complete | Verify/scan upload | resource owner |
| POST /v1/jobs | Export/render/nesting/AI | editor + entitlement + idempotency |
| GET /v1/jobs/{id} | Status | resource permission |
| POST /v1/jobs/{id}/cancel | Cancel | owner/editor |
| GET /v1/artifacts/{id}/download | Signed URL | resource permission |
| POST /v1/shares | Create scoped snapshot | share permission |
| DELETE /v1/shares/{id} | Revoke | owner/editor |
| GET /v1/public-shares/{token} | Read allowed snapshot | token expiry and scope |
| POST /v1/checkout | Provider checkout | billing role |
| POST /v1/webhooks/billing | Subscription event | verified signature/raw body |
| GET/POST /v1/api-keys | List/create | owner, reauth |
| DELETE /v1/api-keys/{id} | Revoke | owner, reauth |
| GET/POST /v1/production/lines | Rates | production role |
| POST /v1/quotes | Versioned estimate | project + production role |

## Contract examples (proposed, not live)
```json
{"templateVersionId":"demo-box-v1","unit":"mm","dimensionMode":"internal","parameters":{"length":200,"width":100,"height":40,"thickness":0.5}}
```
No universal model formula in API examples. `geometryHash` only returned after compile. Example error `{"status":422,"code":"PARAMETER_INVALID","issues":[{"path":"parameters.width","code":"OUT_OF_RANGE"}],"requestId":"example"}`. Job states QUEUED→RUNNING→SUCCEEDED/FAILED/CANCELED; separate CANCEL_REQUESTED; retry bounded. Reservation state independent; background reconciler verifies once. User API public contracts and internal API should be separated when features diverge.

## V2 güncellemesi
V2: `v2-hak-kota-api.md`; quota/rate/concurrency ayrı, binary version headers, import API ve review state `v2-harici-dieline-import.md`.
