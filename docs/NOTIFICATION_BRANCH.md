# `notification` branch — how a popup message reaches the user

This document explains, end to end, everything involved in turning raw
activity data into a real popup notification on the user's screen, as
implemented on this branch.

## 1. Big picture (pipeline)

```
Windows agent (collectors)
      |  writes activity events
      v
Local SQLite buffer (agent/storage.py)
      |  uploaded periodically
      v
Ingest server (server/routes/ingest.py) -- Postgres
      |  background schedulers analyse activity
      v
Message generators (server/wellbeing.py, server/goals.py)
      |  write a row to the "messages" table
      v
GET /v1/messages/pending  (server/routes/messages.py)
      |  polled periodically by the agent
      v
MessagesPoller (agent/sync/messages.py)
      |  hands text to a callback
      v
TrayController.show_message() (agent/tray.py)
      |
      v
Native Windows toast/balloon popup
```

Two machines are involved: **the agent** (this Windows PC, collects data and
shows popups) and **the server** (FastAPI + Postgres, decides *what* message
to send and *when*). They only ever talk over HTTP — the agent never
generates message text itself.

## 2. Feature 1 — Wellbeing ("take a break") messages

**File:** `server/wellbeing.py`

- Looks at each device's `afk` events (derived from keyboard/mouse activity)
  and sums up how long the person has been continuously "active" with no
  break (`continuous_active_streak`).
- A gap of more than 10 minutes (`_STREAK_GAP_BREAK_SECS`) between two
  active periods is treated as a real break, not one long streak — this
  stops "the agent was just off for a day" from reading as a 24-hour streak.
- Once the streak passes `WELLBEING_BREAK_THRESHOLD_SECS` (default 1800s /
  30 min), it builds a prompt naming the exact number of minutes and calls a
  local Ollama LLM (`call_llm`) to turn it into one warm sentence.
- The generated text is saved as a `Message` row with `kind="break"`.
- **Dedup:** won't message again for the *same* streak — only once a newer
  streak starts (checked by comparing the last "break" message's timestamp
  against the streak's start time).

## 3. Feature 2 — Distraction reminders (goal-aware, goal optional)

**Files:** `server/goals.py`, `server/routes/goals.py`, `server/models.py` (`Goal`)

This is independent of Feature 1 and fires whether or not the person has
set a goal — a goal only makes the wording more specific.

- `continuous_distraction_streak()` walks the device's most recent
  `window_watcher` / `browser_bridge` events backwards and sums how long the
  foreground app/tab title, URL, or app name has matched a keyword list
  (`DISTRACTION_KEYWORDS`, default: youtube, netflix, instagram, facebook,
  twitter, tiktok, twitch, reddit, hotstar, prime video). Same 10-minute
  gap-break rule as Feature 1.
- Once the streak passes `DISTRACTION_THRESHOLD_SECS` (default 300s / 5
  min):
  - `current_goal()` looks up the employee's latest still-active `Goal`
    (submitted via the `/goal` web form, `deadline_at` still in the
    future). It's fine for this to be `None`.
  - **Goal exists** → prompt mentions the distracting title, minutes spent,
    the goal text, and minutes remaining to the deadline.
  - **No goal** → simpler prompt: just the distracting title and minutes
    spent, nudging them back to work.
  - Either way, Ollama's reply is saved as a `Message` row with
    `kind="distraction"`.
- **Dedup:** scoped separately from `kind="break"` messages (see below), so
  a break reminder and a distraction reminder never suppress each other.

### The `/goal` form

`GET /goal` — serves a plain HTML form (system name, goal text, hours to
complete). `POST /goal` — looks up the employee by system name (same
identity match used at device enrollment), inserts a `Goal` row with
`deadline_at = now + hours`. No login — matches this project's existing
no-auth convention for internal tools.

### Why `Message.kind` matters

Both generators check "have I already messaged about this exact streak?"
by looking at the *last* message for that device. Without a `kind` column,
a "take a break" message would incorrectly suppress a later "stop watching
YouTube" message (and vice versa), since they'd look like the same
conversation. `kind` (`"break"` | `"distraction"`) keeps their dedup logic
independent.

## 4. Analyser / Digest / Orchestrator — how the two generators are structured

Both `server/wellbeing.py` and `server/goals.py` follow the same
three-role split:

| Role | What it does | Where |
|---|---|---|
| **Analyser** | Answers "has this actually been happening long enough, and since when?" — pure DB queries + math, no LLM involved. | `continuous_active_streak()` (wellbeing.py), `continuous_distraction_streak()` (goals.py) |
| **Digest** | Turns the analyser's raw numbers (minutes, title, goal text/deadline) into an actual LLM prompt string, then calls Ollama for the one-sentence message. | The `_PROMPT_TEMPLATE.format(...)` / `_PROMPT_WITH_GOAL.format(...)` / `_PROMPT_NO_GOAL.format(...)` step, followed by `call_llm()` |
| **Orchestrator** | Decides **when** to check and **who** to check — the scheduled loop that ties analyser + digest together per device, on a timer, with failure isolation. | `run_wellbeing_tick()` / `run_distraction_tick()` in `server/main.py` |

The orchestrator itself never decides message wording or reads activity
data directly — it just loops over every enrolled device on a fixed
interval and calls `generate_for_device()` / `generate_distraction_reminder_for_device()`
for each one inside a `try/except`, so one device with bad data or a
slow/unreachable Ollama can't take down the tick for everyone else. All the
"is this actually a streak" and "what should the message say" logic lives
one level down, inside the functions it calls (the analyser and digest
roles above) — the orchestrator is deliberately kept dumb.

## 5. Scheduling (server side)

**File:** `server/main.py`

On startup, `lifespan()` starts an APScheduler `BackgroundScheduler` with
two independent interval jobs — this is what actually drives the
orchestrator functions described above:

| Job | Interval env var | Default | Function |
|---|---|---|---|
| Wellbeing tick | `WELLBEING_INTERVAL_SECS` | 300s | `run_wellbeing_tick()` |
| Distraction tick | `DISTRACTION_CHECK_INTERVAL_SECS` | 300s | `run_distraction_tick()` |

Each tick loops over **every enrolled device** and calls the relevant
generator, wrapped in a per-device `try/except` — one broken device or a
slow/unreachable Ollama can't take down the tick for everyone else.

Toggle either feature entirely via `WELLBEING_ENABLED` /
`DISTRACTION_ENABLED` (both default `true`).

## 6. Delivery: server → agent

**File:** `server/routes/messages.py`

`GET /v1/messages/pending` (bearer-token authenticated, same token issued at
enrollment) returns every `Message` row for that device where
`delivered_at IS NULL`, and marks them delivered in the same request. This
is **at-most-once** delivery — a missed poll or a duplicate isn't a
correctness bug here (unlike event ingest, which has strict dedup), just a
UX inconvenience.

## 7. Delivery: agent polling + popup

**Files:** `agent/sync/messages.py`, `agent/main.py`, `agent/tray.py`

- `MessagesPoller.poll_once()` calls `GET /v1/messages/pending` and invokes
  a callback with each message's text.
- Wired up in `agent/main.py`: the callback (`on_wellbeing_message`) logs
  the text and calls `tray.show_message(text)`.
- Polling interval is `messages_poll_interval_secs` in `config.toml`
  (`agent.messages_poll_interval_secs`, default 300s) and runs on the
  agent's own `BackgroundScheduler` alongside the upload job.
- `TrayController.show_message()` (in `agent/tray.py`) calls the tray
  icon's `notify()`, which shows a native Windows toast/balloon. Two
  Windows-specific details make this actually work:
  - `_register_windows_app_identity()` sets an explicit
    `AppUserModelID` before the tray icon is created — without it, Windows
    can silently drop notifications from an unpackaged `python.exe`
    process with no error at all.
  - If there's no tray (`--no-tray`, or the tray backend failed to start),
    the message is just logged instead of shown — this is why running with
    `--no-tray` never produces a visible popup.

## 8. Underlying activity collectors (what feeds all of this)

- **`agent/collectors/input_watcher.py`** — keyboard/mouse intensity in 30s
  buckets → feeds `afk` (Feature 1).
- **`agent/collectors/window_watcher.py`** — foreground app/window title,
  polled from the OS → feeds distraction detection (Feature 2).
- **`agent/collectors/browser_bridge.py`** — the companion browser
  extension posts the active tab's URL/title to a local HTTP server the
  agent runs → also feeds distraction detection (Feature 2), so a
  YouTube tab is detected even if Chrome's window title doesn't clearly say
  so.
- **`agent/collectors/afk.py`** — derives active/idle purely from
  `input_watcher`'s last-activity timestamp.

None of these collectors know anything about messages or popups — they only
write raw `Event` rows. All the "should we say something, and what" logic
lives entirely on the server side (`server/wellbeing.py` /
`server/goals.py`), which is what makes it possible to change message
wording/thresholds without touching the agent at all.

## 9. Config knobs quick reference

**Agent (`config.toml`):**
- `agent.messages_poll_interval_secs` — how often the agent checks for new messages.
- `agent.sync_interval_secs` — how often it uploads buffered events (feeds the server's view of "recent activity").

**Server (environment variables):**
- `WELLBEING_ENABLED`, `WELLBEING_INTERVAL_SECS`, `WELLBEING_BREAK_THRESHOLD_SECS`, `OLLAMA_URL`, `WELLBEING_MODEL`
- `DISTRACTION_ENABLED`, `DISTRACTION_CHECK_INTERVAL_SECS`, `DISTRACTION_THRESHOLD_SECS`, `DISTRACTION_KEYWORDS`
