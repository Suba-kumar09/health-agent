# health-agent

An employee wellbeing and activity system. A background agent on each machine watches how the
person is working — keyboard/mouse intensity, the foreground window, whether the workstation is
locked, and the active browser tab — and a server turns that into short, well-timed nudges:
take a break, you've been idle a while, you've been on YouTube for ten minutes.

Reminders are written by an LLM from the person's *real* numbers, spoken aloud by a small robot
assistant called Buddy, and summarised on a web dashboard.

## The three parts

| Part | Stack | What it does |
|---|---|---|
| **Agent** (`agent/`) | Python, runs on each machine | Collects activity, buffers it encrypted in local SQLite, uploads in batches, shows and speaks reminders |
| **Server** (`server/`) | FastAPI + SQLAlchemy + Postgres | Ingests events, enrolls devices, decides when to nudge and generates the text, serves the dashboard API |
| **Dashboard** (`dashboard/`) | React 19 + TypeScript + Vite | Admins see the whole organization; employees see only their own day |

The agent never decides *when* to interrupt and never writes the message text; the server never
touches the OS. That split means wording and thresholds change without shipping a new agent.

## How a reminder happens

```
collectors ──► encrypted SQLite buffer ──► POST /v1/ingest ──► Postgres
(keyboard, window,                                                │
 afk/lock, browser tab)                                           ▼
                                                      orchestrator tick (60s)
                                                      ├─ streak analysis (DB only)
                                                      ├─ policy gate (cooldown,
                                                      │   daily cap, quiet hours)
                                                      └─ ONE agent calls the LLM
                                                                  │
                                                                  ▼
                                                           messages table
                                                                  │
   Buddy speaks it  ◄── agent polls /v1/messages/pending ◄────────┘
   (or a Windows toast)
            │
            └──► POST /v1/messages/ack   (only once actually shown)
```

Three reminder agents compete each tick and **at most one wins per device**, in priority order:

1. **Distraction** (`server/goals.py`) — on a keyword-matching site/app too long. Pulls in the
   person's stated goal and deadline when they have one, and skips educational content via an
   exempt-keyword list.
2. **Idle** (`server/productivity.py`) — no input for too long.
3. **Break** (`server/wellbeing.py`) — continuously active with no break.

## Requirements

- Python 3.10+ (Windows is the primary, validated target)
- PostgreSQL for anything real; SQLite is the zero-setup dev/test default
- Node 20+ for the dashboard
- An OpenAI API key — without it the orchestrator runs but every reminder fails to generate
- Reminder text comes from the **OpenAI API** (`gpt-4o-mini` by default). The first version ran a
  local **Ollama** model instead; that was replaced in `6e08f67` (2026-09-09), so `OLLAMA_URL` and
  anything still referring to a local model — older branches, `docs/NOTIFICATION_BRANCH.md` — is
  out of date

## Quick start

```powershell
# 1. Install
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev,server,windows]"      # drop "windows" off-Windows (no SAPI voice there)

# 2. Configure
copy config.example.toml config.toml        # agent settings
#   .env  -- server settings; at minimum:
#     DATABASE_URL=postgresql+psycopg://user:pass@127.0.0.1:5432/health_agent
#     OPENAI_API_KEY=sk-...

# 3. Create the schema (Postgres only; SQLite builds itself)
alembic upgrade head

# 4. Register this machine and give yourself a dashboard login.
#    --system-name must equal the agent's hostname: python -c "import platform;print(platform.node())"
python -m server.admin_cli add-employee --name "Your Name" --system-name YOUR-PC
python -m server.admin_cli set-login --system-name YOUR-PC --role admin   # prompts for a password
python -m server.admin_cli mint-code                                      # prints an enrollment code

# 5. Run everything
.\start.ps1                                 # server + dashboard + agent, each in its own window
```

Then open <http://localhost:5173> and sign in. On its first run the agent asks for monitoring
consent in the terminal — nothing is collected until you answer `y`.

To enroll the agent against the server, pass the code once:

```powershell
.venv\Scripts\python.exe -m agent.main --enrollment-code <CODE>
```

Enrollment needs both a valid code *and* a hostname matching a registered employee. The device
token is stored in the OS keychain and reused forever after.

### Running the pieces separately

```powershell
.venv\Scripts\python.exe -m server.main      # :8001  (uvicorn's own CLI would default to :8000)
cd dashboard; npm install; npm run dev       # :5173, fails loudly if the port is taken
.venv\Scripts\python.exe -m agent.main       # add --dry-run to log uploads instead of sending
```

## Configuration

- **Agent** — `config.toml` (see `config.example.toml`). Server URL, sync interval, capture
  mode, collector toggles, and a `[voice]` section for Buddy (`enabled`, `robot`, rate, pitch,
  volume, voice).
- **Server** — environment variables, loaded from `.env` automatically. `DATABASE_URL`,
  `OPENAI_API_KEY`, `WELLBEING_MODEL`, the `*_THRESHOLD_SECS` timings, `POLICY_*` limits,
  `DISTRACTION_KEYWORDS` / `DISTRACTION_EXEMPT_KEYWORDS`, and `ADMIN_SHOW_WINDOW_TITLES`.
- **Dashboard** — optional `dashboard/.env` (`VITE_ORG_NAME`); see `dashboard/.env.example`.

## API

`docs/API.md` is the source of truth for every wire contract.

| Endpoint | Purpose |
|---|---|
| `POST /v1/enroll` | Exchange a one-time code for a device token |
| `POST /v1/ingest` | Upload a batch of events (idempotent — duplicates are reported, not rejected) |
| `GET /v1/messages/pending` | Fetch undelivered reminders |
| `POST /v1/messages/ack` | Confirm a reminder was actually shown |
| `GET`/`POST /goal` | Plain HTML form for setting today's goal |
| `POST /v1/auth/login`, `/logout`, `GET /me` | Dashboard login |
| `GET /v1/me/today`, `/week`, `/goal` | The signed-in employee's own data |
| `GET /v1/admin/overview`, `/employees/{id}` | Admin only |

## Privacy

This software watches people work, so the guardrails are part of the design, not an add-on:

- **Consent is a gate, not a setting.** No collector starts until basic consent is on record.
  Recording actual keystrokes needs a *separate* explicit opt-in; without it a configured
  `capture_mode = "detailed"` is silently downgraded to aggregate counts.
- **Buffered data is encrypted at rest** — the event payload is Fernet-encrypted with a key
  from the OS keychain.
- **The agent is visible and stoppable.** A tray icon shows the capture mode and offers
  pause/resume/stop; it is not optional UI.
- **Admins can be blinded to titles.** With `ADMIN_SHOW_WINDOW_TITLES` off, admin views carry
  no window titles and no distraction text. Employees always see their own.
- Local run artifacts (`data/`, `*.db`, `consent.json`, exports) contain real captured activity
  and are gitignored. Keep them that way.

## Development

```powershell
python -m pytest -q            # 242 tests
python -m ruff check .         # lint; CI runs both on windows + ubuntu
cd dashboard; npm run build    # type-check + production build
```

Tests never touch the real OS keychain, never make a sound, and never open a Tk window — see
the conventions in `CLAUDE.md` before adding tests that touch secrets, the voice or the robot.

## Repo layout

```
agent/            collectors, encrypted storage, uploader, tray, Buddy (voice + robot)
  platform/       per-OS window/lock backends (windows validated; macos/linux unverified)
server/           FastAPI app, orchestrator, policy engine, the three reminder agents, Alembic
dashboard/        React dashboard (Vite dev server proxies /v1 to :8001)
browser-extension/  MV3 extension that reports the active tab to the agent
scripts/          offline report generators for a local event buffer
docs/API.md       wire contracts
CLAUDE.md         architecture notes and non-obvious invariants
```

## Platform support

Windows is the validated target: SAPI voice, WinRT toasts, and the window/lock backends are all
exercised there. The macOS and Linux backends implement the same interface but have not been run
on real hardware. On Linux under Wayland the window watcher disables itself rather than report
wrong data, and Buddy falls back to a no-op speaker that only logs.
