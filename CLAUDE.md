# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A cross-platform health/productivity monitoring system in two halves that only ever talk over HTTP:

- **`agent/`** — an end-device agent that runs in the background on a user's machine, passively
  observes keyboard/mouse intensity, the foreground app/window, and (via a companion browser
  extension) the active browser tab, buffers everything in an encrypted local SQLite file, and
  batch-uploads it. Offline-first: it must keep working and buffering with no network, and must
  never lose or duplicate events when connectivity returns.
- **`server/`** — a FastAPI ingest server (Postgres in production, SQLite for dev/test) that stores
  events, and runs an Orchestrator that decides when to generate an LLM-written nudge for a device
  and queues it for the agent to pop up as a native OS notification.

The agent never generates message text and never decides when to notify; the server never touches
the OS. All "should we say something, and what" logic lives server-side, so wording and thresholds
change without shipping a new agent.

Windows is the primary/validated agent target. The macOS and Linux platform backends
(`agent/platform/macos.py`, `agent/platform/linux.py`) are written to the same interface but
unverified — there is no machine to test them on in this environment.

## Common commands

```powershell
# Activate the venv (already created at .venv)
.venv\Scripts\Activate.ps1

# Install everything the test suite needs (server extras are NOT optional for tests/server/)
pip install -e ".[dev,server]"

# Lint + full test suite -- both are what CI runs (.github/workflows/tests.yml)
ruff check .
python -m pytest -q

# Run a single test file / test
python -m pytest tests/test_storage.py -q
python -m pytest tests/server -q
python -m pytest tests/test_uploader.py::test_batch_resumes_same_batch_id -q
```

### Agent

```powershell
# Run for real (dry-run = logs upload payloads instead of sending them)
python -m agent.main --dry-run --data-dir ./demo_run --no-tray
# then Ctrl+C to stop; `y` at the first-run consent prompt is required before any collector starts

# One-time explicit consent flow, required before capture_mode="detailed" is honored
python -m agent.main --enable-detailed-consent --data-dir ./demo_run

# Enroll against a running server (code comes from admin_cli mint-code, below)
python -m agent.main --enrollment-code <CODE> --data-dir ./demo_run

# Inspect a data-dir's captured events (both decrypt with the agent's own key)
python scripts/export_readable_csv.py --data-dir ./demo_run --out events_readable.csv
python scripts/generate_telemetry_html.py --data-dir ./demo_run --out telemetry.html

# Build a standalone Windows exe (PyInstaller)
pyinstaller health-agent.spec
```

`--no-tray` means wellbeing messages are only logged, never shown as a popup — don't use it when
testing the notification path end to end.

### Server

```powershell
# Run it. `python -m server.main` defaults to port 8001 (matches every device's configured
# server_url); `uvicorn server.main:app --reload` goes through uvicorn's CLI defaults (8000)
# because uvicorn never executes server/main.py's __main__ block.
python -m server.main

# Migrations (alembic.ini is at the repo root, script_location points at server/alembic)
alembic upgrade head
alembic revision --autogenerate -m "describe change"

# Enrollment / employee admin -- the only way to onboard a device; there is no dashboard
python -m server.admin_cli add-employee --name "Jane" --system-name "JANE-LAPTOP"
python -m server.admin_cli mint-code --issued-for "Jane"
python -m server.admin_cli list-employees
```

All server settings are environment variables read in `server/config.py` (no config file):
`DATABASE_URL` (defaults to `sqlite:///./server_dev.db`), `OLLAMA_URL`, `WELLBEING_MODEL`, the
per-agent `*_ENABLED` / `*_THRESHOLD_SECS` knobs, and the `POLICY_*` gates. Message generation
needs a reachable **Ollama** instance (`OLLAMA_URL`, default `http://127.0.0.1:11434`); without
one, every generator logs a warning and returns `None` rather than failing a tick.

Because collector threads write to the local SQLite buffer, avoid running two `agent.main`
instances against the same `--data-dir` at once (WAL mode tolerates concurrent readers, not
concurrent writer processes).

## Architecture

**Full pipeline:** collectors → `Storage` (encrypted SQLite buffer) → `Uploader` (paced, idempotent
batches) → `POST /v1/ingest` → server `events` table → Orchestrator tick (streak analysis → Policy
Engine gate → one agent's LLM call) → `messages` row → `GET /v1/messages/pending` → `MessagesPoller`
→ `TrayController.show_message()` → native OS toast.

`agent/main.py` is the client-side orchestrator — the one place wiring config → consent → secrets →
cipher → storage → collectors → tray → uploader/poller → scheduler. `server/main.py`'s `create_app`
+ `lifespan` is the server-side equivalent. Read those two first when tracing how a setting takes
effect.

### The wire contract lives in the client package

`agent/sync/api.py` holds the pydantic contract models (`IngestEvent`, `IngestRequest`,
`IngestResponse`, `EnrollRequest`, `EnrollResponse`, `PendingMessage`, `PendingMessagesResponse`,
`RateLimitResponse`). **`server/schemas.py` re-exports them rather than redefining them**, so the
server imports the agent package and the two sides cannot drift. Change a payload shape in
`agent/sync/api.py` and both halves move together — and update `docs/API.md`, which is the source of
truth for `/v1/ingest`, `/v1/enroll`, `/v1/messages/pending`, `/goal`, and the browser bridge's
`/pair` + `/tab-event`.

## Agent side

### Storage (`agent/storage.py`)

Single `events` table: `event_id, collector, ts, duration, data, synced, batch_id`. Only the `data`
JSON blob is encrypted (via `agent/crypto.py`'s `FieldCipher`, Fernet-based) — the other columns stay
plaintext so sync/dedup queries don't need decryption. `NullCipher` is a no-op passthrough used when
`privacy.encrypt_at_rest = false`.

`Storage` wraps **every** connection access in a single `threading.Lock` (`self._lock`). This is
load-bearing, not incidental: a bare `sqlite3.Connection` with `check_same_thread=False` is still
not safe under concurrent `execute()` from multiple threads (two threads can each trigger an
implicit `BEGIN` and collide with "cannot start a transaction within a transaction"). Every
collector runs on its own thread and writes through this same `Storage` instance — if you add a new
method, it must take the lock too.

### Collectors (`agent/collectors/`)

All implement a small `Collector` protocol (`base.py`) with `start()`/`stop()`. Each owns its own
thread; `main.py`'s per-collector `on_*` callbacks are what actually construct `Event` objects and
call `storage.append()` — collectors themselves know nothing about storage.

- **`input_watcher.py`**: `InputBucketAggregator` is pure logic (no `pynput` dependency),
  deliberately separated from `InputWatcherCollector` (the real `pynput` wrapper) so bucket-math is
  unit-testable without a real input backend. Fixed 30s buckets by default; `capture_mode` gates
  whether `key_codes` are ever recorded (never in `aggregate` mode — only counts).
- **`window_watcher.py`**: dispatches to `agent/platform/{windows,macos,linux}.py` via
  `_resolve_backend()` based on `platform.system()`. On Linux, `is_wayland()` is checked first and
  the collector disables itself with a warning rather than silently returning wrong data — Wayland
  foreground-window inspection is a known gap, don't try to work around it.
- **`afk.py`**: derives active/idle purely from `input_watcher`'s `aggregator.last_activity_ts`
  (passed in as a callback from `main.py`, not a shared object) — `afk` cannot run if
  `input_watcher` is disabled.
- **`coalescing.py`**: `CoalescingStatePoller` is shared, generic heartbeat logic used by both
  `window_watcher` and `afk`. Consecutive polls with an identical state key extend the current
  event's `duration` via `Storage.extend_duration` instead of inserting a new row; a changed state
  key finalizes the previous event and inserts a new one. `extend_duration` only succeeds while the
  row is `synced=0 AND batch_id IS NULL` — once a batch claims it, the row is frozen and the next
  poll starts a fresh event. **This is why the server has to sum streaks across consecutive rows**
  (see "Streak analysis" below); the two behaviors are coupled.
- **`browser_bridge.py`**: a stdlib `ThreadingHTTPServer` bound to `127.0.0.1` on a random port
  (any open browser tab can `fetch()` a localhost port, so this is deliberately hardened, not an
  oversight). Two independent gates on every POST: an Origin allowlist (`chrome-extension://`,
  `moz-extension://` — ordinary web pages can't spoof these schemes) as defense-in-depth, and a
  paired bearer token as the actual access control. Pairing (`/pair`) uses a random 6-digit code,
  5 min TTL, single-use, checked with `secrets.compare_digest`. If you touch this file, preserve
  both checks — neither is redundant with the other.

### Consent (`agent/consent.py`)

`basic_consent` (any monitoring at all) and `detailed_consent` (recording actual keys / more
sensitive detail) are tracked as separate flags in `consent.json`, not one combined toggle.
`resolve_capture_mode()` silently downgrades a configured `capture_mode="detailed"` back to
`"aggregate"` if detailed consent isn't on record — `main.py` logs a warning when this happens.
Detailed mode also writes an audit log line every session it's active. Don't bypass
`ensure_first_run_consent()` — it's the gate that must run before any collector starts.

### Secrets (`agent/secrets.py`)

Wraps the OS keychain (via `keyring`) for `data_encryption_key`, `local_device_id`, and
`browser_bridge_token`, plus `device_token` once enrolled, service name `"health-agent"`. Falls back
to a 0600-permissioned file under the given `fallback_dir` when `keyring.errors.KeyringError` is
raised (e.g. headless Linux with no D-Bus session) — this fallback is intentionally
quieter-but-not-silent; check `agent/secrets.py` before assuming a warning was logged for a given
call site.

Tests must never touch the real OS keychain. Existing tests monkeypatch
`agent.secrets.keyring.get_password`/`set_password` to raise `KeyringError` (see
`tests/test_secrets.py` and `tests/test_browser_bridge.py`) so each test run is isolated — follow
that pattern for any new test that constructs a `SecretStore`. If you run `agent.main` manually
against your own OS keychain (e.g. for a live smoke test), clean up the `data_encryption_key` /
`local_device_id` / `browser_bridge_token` / `device_token` entries under service `"health-agent"`
afterward via `keyring.delete_password("health-agent", key)`.

### Sync (`agent/sync/`)

`uploader.py`'s `Uploader.run_tick()` is the core loop, called on an APScheduler interval from
`main.py`. Idempotency is the central design constraint: `_next_batch()` always checks
`storage.pending_batch_ids()` (batches already assigned an id but not yet confirmed synced)
*before* minting a new batch, and retries that exact batch_id/event_id set. This is what makes a
crash between "server accepted" and "client marked synced" safe — the server sees the same
batch_id/event_ids again and returns them in the response's `duplicates` list, which `run_tick()`
treats the same as `accepted` for the purpose of marking rows synced locally. Backoff
(`BackoffState`) is exponential but a server-supplied `Retry-After` (on 429) always takes precedence
over the computed curve.

`enroll.py` exchanges a one-time enrollment code for a permanent `device_token` via `POST /v1/enroll`.
`maybe_enroll()` in `main.py` persists **both** the token and the server-assigned `device_id` —
skipping the `local_device_id` write pairs a real token with a stale local id, and the server's
`payload.device_id != device.device_id` check 401s every upload from then on.

`messages.py`'s `MessagesPoller` mirrors `Uploader`'s shape (same token_provider/http_client wiring)
but deliberately has no batching or backoff: a missed poll just means the message arrives next tick.

### Tray (`agent/tray.py`)

`pystray`-based, and it does two distinct jobs:

1. **Visible pause/resume/stop**, plus a `capture_mode` indicator (icon color: green=aggregate,
   orange=detailed, gray=paused). This is the actual mechanism satisfying the "visible pause/stop"
   consent requirement — don't treat it as optional UI chrome.
2. **`show_message()`** — surfaces a server-generated message as a native notification, with a
   three-step fallback chain: a real WinRT Toast (`windows-toasts`, lands in Action Center and
   persists until dismissed) → `pystray`'s `notify()` (legacy `Shell_NotifyIcon` balloon, the only
   option on macOS/Linux) → a log line. `_register_windows_app_identity()` must run before the icon
   is created: without an explicit AppUserModelID, Windows silently drops toasts from an unpackaged
   `python.exe`/`pythonw.exe` with no exception and nothing in Action Center.

### Browser extension (`browser-extension/`)

MV3, dual Chrome/Firefox support via `browser_specific_settings.gecko` in `manifest.json` (uses the
`chrome.*` namespace, which Firefox also implements under MV3). `options.js` is the pairing UI:
takes the port + 6-digit code shown in the agent's log/tray, POSTs to `/pair`, stores the returned
token. `background.js` listens on `chrome.tabs.onActivated`/`onUpdated` and POSTs
`{url, title, ts}` to `/tab-event` with the stored bearer token.

## Server side

### Orchestrator and Policy Engine (`server/orchestrator.py`, `server/policy.py`)

Three agents compete for the same device on every `run_orchestrator_tick()`, and **at most one
message is ever sent per device per tick**:

| Kind | Module | Fires when |
|---|---|---|
| `"distraction"` | `server/goals.py` | foreground window/tab matches a `DISTRACTION_KEYWORDS` entry for long enough |
| `"idle"` | `server/productivity.py` | `afk` state has been `"afk"` for long enough |
| `"break"` | `server/wellbeing.py` | `afk` state has been `"active"` with no break for long enough |

`_PRIORITY = (distraction, idle, break)` — **order matters**. Distraction and break can both be true
at once (being on YouTube still counts as "active" for afk purposes), and distraction wins because
"you're on YouTube" is more actionable than a generic break reminder. Idle is mutually exclusive with
the other two by construction but is still ranked in the same tuple so there is one explicit,
auditable priority order instead of special-casing.

The tick is deliberately cheap-first: `_candidate()` does DB-only streak lookups with **no LLM call**,
and the LLM is only invoked (via `_fire()`) for the single agent that wins routing *and* clears the
Policy Engine. Per-device `try/except` means one bad device or a slow/unreachable Ollama can't block
the tick for the rest.

`policy.is_allowed()` answers exactly one question — "may this device receive *any* message right
now" — and knows nothing about which agent wants to send or what it would say. It enforces only the
cross-agent rules (cooldown, daily limit, quiet hours). Per-agent "already notified about this
streak" dedup stays inside each agent, because it depends on agent-specific streak boundaries.
Quiet hours are **disabled when start == end** (the default `0, 0`), since a real value needs a
timezone/business-hours decision rather than a guess.

### Streak analysis (`wellbeing.py`, `productivity.py`, `goals.py`)

All three share the same walk-backward-and-sum shape and the same `_STREAK_GAP_BREAK_SECS` (600s)
rule, defined once in `wellbeing.py` and imported by the other two along with `call_llm`:

- A long real-world streak is **not one long row**. The agent's `extend_duration` freezes the
  in-progress row as soon as a batch claims it, so the server must sum a consecutive run of
  same-state rows. Changing the coalescing rule client-side changes what these functions see.
- A gap larger than `_STREAK_GAP_BREAK_SECS` between two same-state rows breaks the streak even
  though neither row says otherwise — a gap that large almost always means the agent wasn't running
  (machine off/asleep/restarted), not that someone worked continuously across it. Without it, a
  streak spanning multiple sessions reads as one unbroken stretch *and* permanently suppresses new
  messages once any message landed partway through it.

Each generator's dedup is "has a message of **my own `kind`** been created since this streak
started?" — which is why `Message.kind` exists. Without it, a `"break"` reminder would suppress a
later `"distraction"` reminder and vice versa, since they track unrelated streaks.

### Database (`server/db.py`, `server/models.py`)

- **All timestamps are Unix epoch floats, not `DateTime`** — matching the client-side convention, and
  sidestepping a real cross-dialect trap: SQLAlchemy's `DateTime(timezone=True)` round-trips as a
  naive datetime on SQLite, so tz-aware comparisons (e.g. enrollment-code expiry) raise `TypeError`
  there while working fine on Postgres.
- `insert_ignore_conflict()` picks the SQLite vs Postgres `ON CONFLICT` dialect at call time and
  returns the set of ids actually inserted. `/v1/ingest` derives `accepted` vs `duplicates` purely
  from that set — that's the server half of the uploader's idempotency contract.
- Production is Postgres and its schema is managed **exclusively by Alembic**. `create_app()` calls
  `Base.metadata.create_all` only when the dialect is SQLite, as a dev/test convenience.
- `session_scope()` (commits on exit) is for background jobs and the CLI; `get_session()` (the
  FastAPI dependency) deliberately does **not** commit — that's each route handler's job.

### Auth and limits (`server/auth.py`, `server/ratelimit.py`, `server/middleware.py`)

- Device tokens are generated once at enrollment and only their sha256 hash is persisted.
  `resolve_device_dependency` is the shared bearer-token dependency for every device-scoped route so
  they can't drift on 401 behavior.
- Enrollment has **two** gates: a valid single-use code, *and* the machine's hostname
  (`platform.node()`, sent as `device_name`) matching a registered `Employee.system_name`
  (case-insensitively — Windows hostnames are case-insensitive). A code alone can't onboard an
  unrecognized machine.
- Both `enroll_device` and `ratelimit.check_and_increment` use `select(...).with_for_update()` to
  close TOCTOU races (two concurrent requests both reading `used_at=None` and both minting a
  device). Rate-limit counters live in the same DB rather than in-process memory so they stay
  correct if the web service is scaled past one instance.
- `GzipAndSizeLimitMiddleware` enforces a real 413 from `Content-Length` before reading any body,
  and decompresses gzip requests with a **bounded** streaming decompressor — `Content-Length` only
  bounds the *compressed* size, so a small payload can still expand into a zip bomb that one-shot
  `gzip.decompress()` would happily materialize.

### Delivery semantics differ by endpoint — on purpose

`/v1/ingest` is exactly-once (strict event dedup; see above). `/v1/messages/pending` is
**at-most-once**: it returns undelivered messages and marks them delivered in the same request. A
missed or repeated notification is a UX annoyance, not a correctness bug, so it isn't worth an ack
round-trip.

### `/goal` form (`server/routes/goals.py`)

`GET /goal` serves a plain HTML form; `POST /goal` resolves the employee by system name (same
identity match as enrollment) and inserts a `Goal` row with `deadline_at = now + hours`. No login,
matching the project's existing no-auth convention for internal tools. A goal is never a
prerequisite for a distraction reminder — `current_goal()` returning `None` just selects a simpler
prompt. MVP scope deliberately has no completed flag or edit flow: "current goal" is just the latest
row whose `deadline_at` is still in the future.

## Testing conventions

- 145 tests, split into agent tests (`tests/`) and server tests (`tests/server/`). Both `dev` and
  `server` extras must be installed or `tests/server/` fails at import.
- **`tests/server/conftest.py` sets `DATABASE_URL` before importing `server.db`**, and the
  `# noqa: E402` on those imports marks that as intentional. `server/db.py` builds its `engine` at
  module import time, so any import that happens earlier binds the wrong database. Don't move those
  imports to the top of the file.
- It uses a temp-**file** SQLite DB, not in-memory, because each SQLAlchemy connection would
  otherwise get its own separate in-memory database.
- Postgres-only behavior is covered only through the dialect-aware branches in `server/db.py` and
  `server/ratelimit.py` — nothing runs against a live Postgres, because GitHub Actions service
  containers are Linux-only and the CI matrix is windows + ubuntu.
- `tests/mock_server.py` provides a FastAPI-based `MockIngestServer` fixture for `Uploader`
  integration tests. It implements the same `/v1/ingest` contract but deliberately **not** the
  request size limit — that's the one thing only the real `GzipAndSizeLimitMiddleware` enforces.
- `tests/test_integration.py` uses `fastapi.testclient.TestClient`, not
  `httpx.Client(transport=httpx.ASGITransport(...))` directly — `ASGITransport` doesn't support a
  sync `httpx.Client` (no `handle_request`).
- Any test constructing a `SecretStore` or exercising `browser_bridge`'s pairing must monkeypatch
  `keyring` to raise `KeyringError` (see above) or it will read/write real OS keychain state.
- `freezegun` is available for time-dependent tests (backoff, batch pacing, pairing-code TTL,
  policy cooldown/quiet hours).

## Key non-obvious invariants (don't casually change)

- `extend_duration` only succeeds while `synced=0 AND batch_id IS NULL` — this ordering (not a
  simple flag check) is what prevents a heartbeat-coalesced event from mutating after it's already
  been claimed by an in-flight batch. The server's streak-summing depends on this behavior.
- `next_run_time` must **not** be passed (not even `None`) to `scheduler.add_job(...)` in
  `main.py` — passing `next_run_time=None` silently disables the job entirely rather than using the
  default schedule. This was a real bug found via live testing, not a hypothetical.
- The browser bridge's Origin allowlist and bearer-token check are independent layers; the token is
  the actual access control, the Origin check is defense-in-depth against the specific threat of an
  arbitrary web page's `fetch()` reaching the localhost port. Don't consolidate them.
- `server/schemas.py` must keep re-exporting `agent/sync/api.py` rather than defining its own
  models — that import *is* the no-drift guarantee between the two halves.
- `_register_windows_app_identity()` must run before the tray icon is created, or Windows silently
  drops every toast with no error anywhere.
- `docs/API.md` is the source of truth for every wire contract. Update it alongside
  `agent/sync/api.py`, `server/routes/`, or `agent/collectors/browser_bridge.py`.

## Local-state gotchas

- **`config.toml` is gitignored** (only `config.example.toml` is tracked), so the working copy drifts
  from the code. The current file carries `[reports]` and `privacy.json_log_enabled` keys that
  `agent/config.py` does not model and `agent/main.py` never reads — pydantic silently ignores
  unknown keys, so they do nothing on this branch. The modules that implement them
  (`agent/json_log.py`, `agent/reports.py`) exist only on the `development` branch; stale
  `__pycache__/*.pyc` for them may linger here from a previous checkout. Use `scripts/` for
  readable exports instead.
- `config.toml` also has deliberately short local-testing intervals (`sync_interval_secs = 10`,
  `messages_poll_interval_secs = 15`) — nothing like production values.
- `docs/NOTIFICATION_BRANCH.md` documents the pre-Orchestrator design: it describes two independent
  `run_wellbeing_tick()` / `run_distraction_tick()` jobs in `server/main.py`. Those were replaced by
  the single `run_orchestrator_tick()` plus the Policy Engine, and the third (idle/productivity)
  agent isn't in that doc at all. Treat the code as authoritative.
- `server/main.py`'s docstring mentions a Dockerfile; there isn't one in the repo.
