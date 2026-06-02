---
name: orbit-design
description: Design spec for orbit — a Rust CLI for secret provisioning, rotation, and revocation
metadata:
  type: project
---

# Orbit Design Spec

**orbit** is a Rust CLI for secret provisioning, rotation, and revocation. It uses a declarative config model (`orbit.json`) and a trait-based adapter system that makes adding new secret types trivial.

**Why:** Grafana's oncall and federal teams have experienced multiple security incidents requiring manual secret rotation across 5+ environments and 8+ secret types. An existing runbook and partial scripts exist, but no unified tool ties them together for incident response.

**Why not Terraform:** Rotation is a procedure (create → store → revoke), not desired state. Terraform is appropriate for provisioning Vault paths and ExternalSecrets CRDs — not for "rotate this right now."

---

## Design Philosophy

**Make the Right way the Easy way.** Orbit should default to the safest operational behavior we know how to provide, so a normal operator does not have to remember every guardrail during an incident. Config should only need to specify what is unique about a secret. Safety policy, verification gates, redaction, journaling, and sane retry behavior should be built in by default and overridable only through explicit config or CLI flags that show up in dry-run output and operation journals.

---

## Commands

```
orbit generate                                           # interactive wizard → writes orbit.json
orbit list      [file|path]                              # list secrets, read-only, no side effects
orbit validate  [file|path]                              # schema check only, no side effects
orbit provision [file|path] [--secret <name>] [--force-create] [--skip-verification] [--dry-run]  # idempotent bootstrap
orbit rotate    [file|path] [--secret <name>] [--grace <duration>] [--skip-verification] [--dry-run]  # create new + store + verify + revoke old
orbit revoke    [file|path] [--secret <name>] [--value <val>] [--revoke-ref <id>] [--dry-run]  # revoke at source + remove from storage
orbit status    [operation-id]                           # inspect in-progress/failed operations
orbit resume    <operation-id> [--dry-run]               # continue a failed operation from its safe checkpoint
orbit list-types                                         # show all registered adapter types
```

**Path resolution:** if given a directory, orbit recursively finds all `orbit.json` files and processes each. `--secret <name>` filters the discovered secrets by name for both file and directory inputs. If no matching secret is found, orbit exits non-zero. If multiple files contain the same secret name, orbit processes all matching entries and shows the full file/name pair in the plan before mutating anything.

**`--dry-run`:** runs all read/check operations (`exists()`, `fetch()`) but never calls `create()`, `store()`, `revoke()`, or `delete()`. Prints what would change, which verification gates would run, and whether the operation would wait for a grace period before revocation.

**Path defaults:** read-only commands (`list`, `validate`) default to the current directory when no path is supplied. Mutating commands default to `./orbit.json` only when that exact file exists in the current directory; otherwise they require an explicit file or directory path. This keeps the common local case easy without accidentally rotating an entire tree.

**Safety defaults:** `provision` verifies existing stored secrets when the adapter supports verification. `rotate` uses `grace_seconds = 300` and `require_verification = true` when a secret omits the `rotation` block. `--grace <duration>` overrides the grace period for one command. `--skip-verification` overrides required verification for one command, but the override is printed in dry-run output and recorded in the operation journal.

---

## Config Format

A single `orbit.json` can define one or many secrets. This allows related secrets (e.g., all secrets for a Tanka environment) to be co-located and managed as a batch while still being individually addressable via `--secret <name>`.

```json
{
  "secrets": [
    {
      "name": "loki-writer-token",
      "type": "grafana-access-policy-token",
      "url": "https://grafana.example.com/api/v1/",
      "options": {
        "policy_name": "loki-writer",
        "expiry_days": 90
      },
      "storage": {
        "type": "vault",
        "path": "loki/dev-us-gov-east-1/federal-loki/amcreds/token"
      }
    },
    {
      "name": "traces-access-token",
      "type": "grafana-access-policy-token",
      "url": "https://traces.example.com/admin/api",
      "auth": {
        "type": "vault",
        "path": "traces/dev-us-gov-east-1/admin/token",
        "field": "token"
      },
      "options": {
        "policy_name": "traces-writer",
        "expiry_days": 90
      },
      "storage": {
        "type": "vault",
        "path": "traces/dev-us-gov-east-1/amcreds/token"
      }
    }
  ]
}
```

**Auth resolution order** (per secret):

1. If an `auth` block is present — fetch credentials from the specified backend before calling the adapter. Uses ambient backend auth (e.g. `VAULT_TOKEN`) to perform the lookup.
2. Otherwise — resolve from environment variables (`GRAFANA_API_TOKEN`, `GRAFANA_COM_TOKEN`, etc.)
3. Otherwise — prompt interactively

**`auth` block — shorthand (single credential):**

```json
"auth": {
  "type": "vault",
  "path": "traces/dev/admin/token",
  "field": "token"
}
```

Equivalent to a single-entry `credentials` list with `key` defaulting to the `field` name.

**`auth` block — full form (multiple credentials):**

```json
"auth": {
  "type": "vault",
  "credentials": [
    { "key": "client_id",     "path": "app/oauth/creds", "field": "client_id" },
    { "key": "client_secret", "path": "app/oauth/creds", "field": "client_secret" }
  ]
}
```

Each entry in `credentials` fetches one value and names it. All resolved values are collected into an `authMap` (`HashMap<String, String>`) and passed to the adapter. The adapter extracts whichever keys it needs — orbit does not prescribe how the credentials are used.

**`credentials` entry fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `key` | yes | Name used to reference this credential in the adapter (`authMap` key) |
| `path` | yes | Path to the secret in the backend |
| `field` | no | Specific field within that secret. If omitted, the entire secret value is used. |

The adapter declares expected auth keys, environment fallbacks, and prompt labels via `auth_schema()`. The config does not need to specify how credentials are presented to the target API — that is the adapter's responsibility.

**`rotation` block — optional safety override:**

Most configs should omit `rotation` and inherit the defaults:

```json
"rotation": {
  "grace_seconds": 300,
  "require_verification": true
}
```

Use the block only when a secret needs a different policy:

```json
"rotation": {
  "grace_seconds": 900,
  "require_verification": true
}
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `grace_seconds` | no | `300` | Minimum time to wait after storing a new secret before revoking the old one. Allows Vault sync, ExternalSecrets reconciliation, pod reloads, and client caches to observe the new value. Can be overridden for one run with `--grace`. |
| `require_verification` | no | `true` | When true, `rotate` must verify the new secret at the source and verify storage read-back before revoking the old secret. Can be disabled in config or for one run with `--skip-verification`, but the override is logged. |

If the adapter or storage backend cannot verify a required step, orbit stops before revocation and reports the missing capability. Operators can either add the missing check or explicitly set `require_verification` to false after externally verifying propagation.

**Default resolution:** orbit resolves each secret into an effective config before any command runs:

1. Start with built-in defaults (`grace_seconds = 300`, `require_verification = true`).
2. Apply any values from the secret's `rotation` block.
3. Apply one-run CLI overrides such as `--grace` and `--skip-verification`.
4. Print the effective policy in `--dry-run` and record it in the operation journal.

---

## Traits

Three traits, separated by operation so adapters can implement only what they support.

### `Secret` — stored value plus revoke identity

```rust
struct Secret {
    /// Sensitive value written to the storage backend. Must redact in logs/debug output.
    value: SecretString,

    /// Stable non-secret reference used for revocation when APIs revoke by ID/key/version
    /// rather than by raw value. Examples: Grafana token id, AWS access key id, GCP key id.
    revoke_ref: Option<String>,

    /// Adapter-specific non-secret metadata that helps operators audit and resume operations.
    metadata: BTreeMap<String, String>,

    created_at: Option<DateTime<Utc>>,
    expires_at: Option<DateTime<Utc>>,
}
```

Storage backends must persist the value and enough non-secret metadata to revoke or audit later. If an adapter requires `revoke_ref` and a stored secret does not have it, `revoke` fails with an actionable error instead of guessing from the raw value.

### `ProvisionSecret` — used by `provision`

```rust
trait ProvisionSecret {
    fn type_name() -> &'static str;

    /// Fields this adapter needs in "options" — drives the `generate` wizard
    fn options_schema() -> Vec<OptionField>;

    /// Credentials this adapter needs — drives auth resolution and the `generate` wizard
    fn auth_schema() -> AuthSchema;

    /// Check whether the secret exists in the source system
    fn exists(&self, config: &AdapterConfig, auth: &AuthContext) -> Result<bool>;

    /// Fetch the current secret value from the source system.
    /// Returns None if the API doesn't support value retrieval after creation.
    fn fetch_current(&self, config: &AdapterConfig, auth: &AuthContext) -> Result<Option<Secret>>;

    /// Create a new secret in the source system
    fn create(&self, config: &AdapterConfig, auth: &AuthContext) -> Result<Secret>;

    /// Verify that a secret exists and is usable at the source system.
    /// Defaults to Unknown for APIs that cannot validate without using the secret.
    fn verify(&self, secret: &Secret, config: &AdapterConfig, auth: &AuthContext) -> Result<VerificationStatus>;
}
```

### `RotateSecret: ProvisionSecret` — used by `rotate` and `revoke`

```rust
trait RotateSecret: ProvisionSecret {
    /// Revoke/invalidate a secret in the source system.
    /// Uses Secret.revoke_ref when the API revokes by id/key/version.
    fn revoke(&self, secret: &Secret, config: &AdapterConfig, auth: &AuthContext) -> Result<()>;

    /// Verify that a previously revoked secret is no longer usable.
    /// Defaults to Unknown when the source API cannot verify revocation.
    fn verify_revoked(&self, secret: &Secret, config: &AdapterConfig, auth: &AuthContext) -> Result<VerificationStatus>;
}
```

An adapter that only supports creation (e.g., a write-once token with no revocation API) implements `ProvisionSecret` alone and works with `provision`. Full-rotation adapters implement `RotateSecret`.

### `StoreSecret` — used by all mutating commands

```rust
trait StoreSecret {
    fn type_name() -> &'static str;
    fn exists(&self, config: &StorageConfig, auth: &AuthContext) -> Result<bool>;
    fn store(&self, secret: &Secret, config: &StorageConfig, auth: &AuthContext) -> Result<()>;
    fn fetch(&self, config: &StorageConfig, auth: &AuthContext) -> Result<Option<Secret>>;
    fn delete(&self, config: &StorageConfig, auth: &AuthContext) -> Result<()>;
}
```

### `AuthContext` — resolved credentials map

```rust
struct AuthContext {
    /// Named credentials resolved from the auth block (or env/prompt fallback).
    /// Adapters extract the keys they need: auth.get("client_id"), auth.get("token"), etc.
    credentials: HashMap<String, String>,
}
```

### `AuthSchema` — for auth resolution and the `generate` wizard

```rust
struct AuthSchema {
    fields: Vec<AuthField>,
}

struct AuthField {
    key: &'static str,
    description: &'static str,
    required: bool,
    env_vars: Vec<&'static str>,
    prompt: PromptKind,  // Secret | Text | Confirm
}
```

`auth_schema()` is separate from `options_schema()` because auth controls how orbit authenticates to the source API, while options control what orbit creates there.

### `VerificationStatus` — source/storage check result

```rust
enum VerificationStatus {
    Verified,
    NotVerified(String),
    Unknown(String),
}
```

`Unknown` is acceptable for dry-run and optional checks. It blocks revocation when the effective `require_verification` policy requires a positive verification.

### `OptionField` — for the `generate` wizard

```rust
struct OptionField {
    name: &'static str,
    description: &'static str,
    required: bool,
    kind: FieldKind,  // Text | Url | Integer | Bool | Select(Vec<&'static str>)
}
```

---

## Operational Safety and Recovery

Rotation is treated as a resumable operation, not a single best-effort script. Every mutating command creates a redacted operation journal before its first side effect and updates the journal after each step.

**Journal contents:**

| Field | Description |
|-------|-------------|
| `operation_id` | Stable ID printed in command output and accepted by `orbit status` / `orbit resume` |
| `config_path`, `secret_name`, `secret_type` | Human-readable scope of the operation |
| `phase` | Last completed phase: `locked`, `old_fetched`, `new_created`, `new_stored`, `storage_verified`, `propagation_verified`, `old_revoked`, `complete` |
| `old_revoke_ref`, `new_revoke_ref` | Non-secret IDs needed to audit or clean up source-system credentials |
| `storage_ref` | Backend and path/key where the new secret was stored |
| `error` | Last error, if the operation stopped before completion |

Journals never contain raw secret values. If `create()` succeeds but `store()` cannot complete after retries, orbit attempts to revoke the newly-created secret before exiting. If that cleanup also fails, the journal records the new `revoke_ref` as an orphaned source credential and `orbit resume` retries cleanup.

**Locking:** before any mutating command, orbit acquires a per-secret lock keyed by `(config_path, secret_name, storage_ref)`. Concurrent attempts to mutate the same secret fail fast and point to the active operation ID. Directory operations acquire locks one secret at a time and release each lock after that secret reaches a terminal state.

**Propagation:** `rotate` must not revoke the old secret until:

1. The new secret has been created successfully.
2. The adapter verifies the new secret when verification is supported or required.
3. The new secret has been stored.
4. The storage backend can read back the same secret metadata/value shape that was just written.
5. The effective grace period has elapsed, or an adapter/storage-specific propagation check has succeeded.

If any required safety check cannot be performed, orbit stops before revocation and leaves the old secret valid.

## Command Behaviors

### `orbit provision` — idempotent bootstrap

```
                    ┌─ exists in storage? ──YES──→ verify source if supported + report
config loaded ──────┤
                    └─ NO ──→ exists in source? ──YES──→ fetch_current* + store + verify read-back
                                                └─ NO ──→ create + store

* If fetch_current returns None: fail with "source secret exists but value cannot be fetched".
  Use --force-create to create a replacement intentionally, leaving an audit trail in the journal.
```

By default, provision checks that a stored secret still exists and is usable in the source system when the adapter supports verification. If verification fails, orbit exits non-zero and recommends `rotate` or manual cleanup. `--skip-verification` skips this source check for one run and records the override in the journal.

### `orbit rotate` — creates new, verifies propagation, then revokes old

1. Load + validate config
2. Resolve auth: fetch from backend (`auth` block) → env var → prompt
3. Acquire per-secret lock and create operation journal
4. `storage.fetch()` → retrieve current secret value and `revoke_ref` for old-secret cleanup
5. `adapter.create()` → create new secret and capture its `revoke_ref`
6. `adapter.verify(new)` → confirm the new secret exists/is usable when effective policy requires it
7. `storage.store(new)` → write new secret to backend
8. `storage.fetch()` → verify read-back from backend
9. Wait for the effective grace period or an adapter/storage propagation check
10. `adapter.revoke(old)` → invalidate old secret
    - If step 4 returned nothing: warn "no existing secret found to revoke, proceeding with create + store only" and mark the operation as first-time bootstrap.
11. `adapter.verify_revoked(old)` → confirm old secret is rejected when supported
12. Mark journal complete and release lock

If any step fails, orbit prints the operation ID and the next safe action. `orbit resume <operation-id>` continues from the last safe checkpoint rather than repeating completed side effects.

### `orbit revoke` — kill a secret without replacement

```
config loaded → storage.fetch()
                    │
                    ├─ found → adapter.revoke() → verify revoked → storage.delete() → report
                    │
                    └─ not found → warn "nothing stored"
                                   (--value and --revoke-ref allow direct input as fallback)
```

`--value` supplies a raw secret when the adapter can revoke by value. `--revoke-ref` supplies a non-secret ID/key/version when the adapter revokes by reference. If an adapter requires a reference and neither storage nor CLI input provides one, revoke fails before deleting anything from storage.

### `orbit status` and `orbit resume` — inspect and continue safe checkpoints

`orbit status` lists active, failed, and recently completed journals without printing raw secrets. Given an operation ID, it shows the secret scope, last completed phase, recorded revoke refs, current error, and recommended next command.

`orbit resume <operation-id>` reloads the journal and continues only from phases that can be safely retried:

| Last phase | Resume behavior |
|------------|-----------------|
| `new_created` | Revoke the new source credential as orphan cleanup, unless the adapter can re-fetch the created value by `new_revoke_ref` |
| `new_stored` | Read back storage, then continue propagation verification |
| `storage_verified` | Continue propagation wait/check, then revoke old |
| `old_revoked` | Retry storage delete or final verification |
| `complete` | Report already complete and exit 0 |

Resume never repeats `create()` for the same operation ID.

### `orbit generate` — wizard flow

1. Select secret type (from registered adapters via `list-types`)
2. Prompt for each field in `adapter.options_schema()`
3. Prompt for each auth field in `adapter.auth_schema()`:
   - Offer env var fallback names
   - Offer backend-backed credential lookup for sensitive fields
4. If the operator chooses backend-backed auth:
   - Select backend type (`vault`, `1password`)
   - Prompt for path and field name for each required credential
5. Select storage backend
6. Prompt for storage path/key
7. Show rotation safety defaults (`grace_seconds = 300`, `require_verification = true`) and ask only if the operator wants to override them
8. Write `orbit.json`, omitting default-valued safety settings unless an override was chosen

### `orbit list` — read-only summary

```
FILE                              NAME                  TYPE                          STORAGE
environments/dev/orbit.json       loki-writer-token     grafana-access-policy-token  vault:loki/dev/.../token
environments/dev/orbit.json       mimir-writer-token    grafana-access-policy-token  vault:mimir/dev/.../token
```

### `--dry-run` output example

```
[dry-run] orbit rotate ./environments/

  environments/dev/orbit.json  loki-writer-token    grafana-access-policy-token  → ROTATE
    checks: source verify, storage read-back, 300s grace, revoke old
  environments/dev/orbit.json  mimir-writer-token   grafana-access-policy-token  → ROTATE
    checks: source verify, storage read-back, 300s grace, revoke old
  environments/prod/orbit.json slack-oncall-token   slack-token                  → ROTATE
    checks: source verify unknown, storage read-back, 300s grace → BLOCKED if verification is required

2 secrets are ready to rotate. 1 secret is blocked until verification policy is resolved.
```

---

## Project Structure

```
orbit/
├── Cargo.toml
├── src/
│   ├── main.rs
│   ├── cli.rs                        # clap command definitions
│   ├── config.rs                     # orbit.json loading, validation, path walking
│   ├── journal.rs                    # redacted operation journal + resume checkpoints
│   ├── locks.rs                      # per-secret mutation locks
│   ├── adapters/
│   │   ├── mod.rs                    # ProvisionSecret + RotateSecret traits + registry
│   │   ├── grafana_access_policy.rs  # type: grafana-access-policy-token
│   │   ├── gcom_token.rs             # type: gcom-api-token
│   │   ├── aws_iam_key.rs            # type: aws-iam-access-key
│   │   ├── gcp_service_account.rs    # type: gcp-service-account-key
│   │   └── slack_token.rs            # type: slack-token
│   ├── store/
│   │   ├── mod.rs                    # StoreSecret trait + backend registry
│   │   ├── vault.rs                  # type: vault (KV v2)
│   │   └── onepassword.rs            # type: 1password
│   ├── commands/
│   │   ├── provision.rs
│   │   ├── rotate.rs
│   │   ├── revoke.rs
│   │   ├── status.rs
│   │   ├── resume.rs
│   │   ├── generate.rs
│   │   ├── list.rs
│   │   └── validate.rs
│   └── auth/
│       └── mod.rs                    # resolution chain: auth block (backend fetch) → env var → prompt
├── examples/
│   ├── grafana-access-policy-token.orbit.json
│   ├── gcom-api-token.orbit.json
│   └── aws-iam-key.orbit.json
└── README.md
```

---

## v1 Adapters

| Type | Auth | Notes |
|------|------|-------|
| `grafana-access-policy-token` | `GRAFANA_API_TOKEN` env | Grafana Cloud API |
| `gcom-api-token` | `GRAFANA_COM_TOKEN` env | 3-step create/swap/delete |
| `aws-iam-access-key` | ambient AWS credentials | `irm/dev/scripts/aws_email_credentials/rotate.sh` maps this out |
| `gcp-service-account-key` | ambient gcloud auth | GCP SA key JSON |
| `slack-token` | prompted | 1Password → Vault |

## v1 Storage Backends

| Type | Auth |
|------|------|
| `vault` | `VAULT_TOKEN` or ambient vault login |
| `1password` | `op` CLI ambient / `OP_SERVICE_ACCOUNT_TOKEN` |

---

## Verification

- `cargo test` — unit tests per adapter (mock HTTP, assert secret shape)
- Unit tests assert `Secret` debug/log output redacts `value` and preserves `revoke_ref`
- Unit tests for journal serialization prove raw secret values are never written to disk
- Command tests cover failure checkpoints: create succeeds/store fails, store succeeds/revoke fails, revoke succeeds/delete fails
- Command tests prove omitted `rotation` config resolves to `grace_seconds = 300` and `require_verification = true`
- Command tests prove `--grace` and `--skip-verification` override the effective policy and are recorded in dry-run output/journals
- Command tests prove `rotate` stops before revocation when required verification is unavailable or fails
- Command tests prove `provision` verifies existing stored secrets by default when supported
- Command tests prove `provision` fails when source exists but `fetch_current()` returns `None`, unless `--force-create` is explicit
- Command tests prove directory `--secret <name>` filters matching entries and errors on no match
- Generate tests prove default-valued safety settings are omitted from `orbit.json`, while non-default overrides are written
- `orbit validate examples/` — all example configs pass schema check
- `orbit list examples/` — all adapters listed correctly
- `orbit provision --dry-run examples/grafana-access-policy-token.orbit.json` — prints expected state and default verification checks without calling mutating APIs
- `orbit rotate --dry-run examples/grafana-access-policy-token.orbit.json` — prints verification gates and grace policy without calling mutating APIs
- End-to-end: `orbit rotate` against dev Loki instance, verify new token written to Vault, storage read-back succeeds, workloads have time to observe the new value, old token is rejected by API, and `orbit status <operation-id>` reports `complete`
