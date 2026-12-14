# Supervisor Usage Guide

A unified service manager for Python/FastAPI projects with process supervision, cron job scheduling, resource monitoring, an error-sluice diagnosis/auto-fix pipeline, Telegram notifications, and Caddy reverse proxy integration.

## Quick Start

```bash
# Install supervisor
cd /path/to/supervisor
pip install -e .
pip install -r requirements.txt

# Start the server (dashboard at http://localhost:9900)
supervisor
```

Register and inspect a service using the CLI:

```bash
supervisor add myapp "python /path/to/app.py" --dir /path/to --port 8000
supervisor status
supervisor logs myapp --limit 50
```

## Installation

### Local Install

```bash
cd /path/to/supervisor
pip install -e .
pip install -r requirements.txt
```

`requirements.txt` includes `croniter>=2.0.0`, which is required for cron schedule parsing and execution.

### Systemd Service

```bash
sudo cp supervisor.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable supervisor
sudo systemctl start supervisor
sudo systemctl status supervisor
```

### Enable Cron Job Scheduling

Add a minute-level system cron entry to trigger due jobs:

```bash
(crontab -l 2>/dev/null; echo "* * * * * curl -s -X POST http://localhost:9900/api/cron/tick > /dev/null") | crontab -
```

## CLI Reference

When invoked with no arguments or `serve`, `supervisor` starts the HTTP server. All other subcommands talk to a running server at `SUPERVISOR_URL` (default `http://localhost:9900`).

### Server

```bash
supervisor                  # Start the server
supervisor serve            # Start the server explicitly
python -m supervisor        # Same via module entry point
SUPERVISOR_PORT=9999 supervisor serve
```

### Services

| Command | Description |
|---------|-------------|
| `supervisor status` | Overview of all services with state, port, PID, CPU, and memory |
| `supervisor ls` | List registered services and their commands |
| `supervisor add <name> <command> [options]` | Register a new service (`--dir`, `--port`, `--caddy-subdomain`, `--disabled`) |
| `supervisor rm <name>` | Stop and remove a service |
| `supervisor start <name>` | Start a service |
| `supervisor stop <name>` | Stop a service |
| `supervisor restart <name>` | Restart a service |
| `supervisor enable <name>` | Enable auto-start on boot and crash-restart |
| `supervisor disable <name>` | Disable auto-start and crash-restart (leaves a running process alone) |
| `supervisor logs <name> [--level info\|warning\|error] [--limit 50]` | Print recent service logs (default limit: 50) |

Examples:

```bash
supervisor add api "uvicorn main:app --port 8001" --dir /home/user/api --port 8001 --caddy-subdomain api
supervisor disable api
supervisor stop api
supervisor logs api --level error --limit 100
```

### Cron Jobs

| Command | Description |
|---------|-------------|
| `supervisor cron` / `supervisor cron ls` | List registered cron jobs |
| `supervisor cron status` | Show cron jobs with last/next run and 24h execution/failure counts |
| `supervisor cron add <name> <command> <schedule> [options]` | Register a cron job (`--dir`, `--timeout`, `--env-file`, `--disabled`) |
| `supervisor cron rm <name>` | Remove a cron job |
| `supervisor cron run <name>` | Trigger a cron job immediately |
| `supervisor cron stop <name>` | Stop a running cron job |
| `supervisor cron logs <name> [--limit 20]` | Show execution history (default limit: 20) |

Examples:

```bash
supervisor cron add backup "python backup.py" "0 2 * * *" --dir /home/user/scripts --timeout 1800 --env-file .env
supervisor cron run backup
supervisor cron logs backup --limit 10
```

### Other Commands

| Command | Description |
|---------|-------------|
| `supervisor onboard <project> [--model opus] [--port N]` | Onboard a project (name in `~/Code/` or full path) using AI |
| `supervisor projects` | List available projects in `~/Code/` |
| `supervisor install-skill` | Copy `SKILL.md` to `~/.claude/skills/supervisor/SKILL.md` |

## Service Management (HTTP API)

Service and cron job names must match `^[A-Za-z0-9][A-Za-z0-9._-]*$` (max 100 characters).

### Register a Service

```bash
curl -X POST http://localhost:9900/api/services \
  -H "Content-Type: application/json" \
  -d '{
    "name": "frontend",
    "command": "npm start",
    "working_dir": "/home/user/frontend",
    "port": 3000,
    "enabled": true,
    "expose_caddy": true,
    "caddy_subdomain": "app",
    "watch_dirs": ["/home/user/frontend", "/home/user/data"]
  }'
```

Fields:
- `name` (required): Unique service identifier
- `command` (required): Shell command to run
- `working_dir` (optional): Working directory (auto-detected from `.py` path in `command` when omitted for fixes)
- `port` (optional): Port for links and Caddy routing
- `enabled` (optional, default `true`): Auto-start on supervisor boot and restart after crashes
- `expose_caddy` (optional, default `false`): Include in generated Caddy config
- `caddy_subdomain` (optional): Subdomain for Caddy routing (`<subdomain>.<CADDY_BASE_DOMAIN>:<CADDY_PORT>`)
- `caddy_path` (optional): Legacy path-based Caddy routing
- `watch_dirs` (optional): Directories tracked for disk usage (defaults to `[working_dir]`)

### Control & Update Services

```bash
# List / inspect / update / delete
curl http://localhost:9900/api/services
curl http://localhost:9900/api/services/myapp
curl -X PUT http://localhost:9900/api/services/myapp \
  -H "Content-Type: application/json" \
  -d '{"port": 8080, "expose_caddy": true, "caddy_subdomain": "myapp"}'
curl -X DELETE http://localhost:9900/api/services/myapp

# Lifecycle & auto-start
curl -X POST http://localhost:9900/api/services/myapp/start
curl -X POST http://localhost:9900/api/services/myapp/stop
curl -X POST http://localhost:9900/api/services/myapp/restart
curl -X POST http://localhost:9900/api/services/myapp/enable
curl -X POST http://localhost:9900/api/services/myapp/disable
```

### Viewing Logs

```bash
# Recent logs (newest first; limit 1-1000, default 100)
curl "http://localhost:9900/api/services/myapp/logs?limit=100"

# Filter by level (info, warning, error) or paginate
curl "http://localhost:9900/api/services/myapp/logs?level=error&limit=50&offset=0"

# Incremental polling using the highest id seen so far
curl "http://localhost:9900/api/services/myapp/logs?after_id=124"
```

Supervisor's own log supports incremental byte-offset tailing:

```bash
curl "http://localhost:9900/api/supervisor/logs?lines=100"
# Returns {"lines": [...], "offset": 4096, "reset": true}

# Subsequent poll
curl "http://localhost:9900/api/supervisor/logs?lines=100&offset=4096"
```

### Resource Monitoring & Status

```bash
# Current cached metrics for a running service
curl http://localhost:9900/api/services/myapp/metrics/current
```

Example response:

```json
{
  "pid": 12345,
  "cpu_percent": 15.2,
  "memory_mb": 245.8,
  "disk_mb": 1024.5,
  "child_processes": 1,
  "uptime_seconds": 3600.5,
  "restart_count": 0,
  "watch_dirs": ["/home/user/myapp"]
}
```

```bash
# Historical metrics (hours: 1-168, default 24)
curl "http://localhost:9900/api/services/myapp/metrics?hours=24"

# Overview of all services
curl http://localhost:9900/api/status
```

Example `/api/status` response:

```json
{
  "services": [
    {
      "name": "api",
      "enabled": true,
      "running": true,
      "pid": 12345,
      "port": 8000,
      "expose_caddy": true,
      "caddy_subdomain": "api",
      "metrics": {
        "pid": 12345,
        "cpu_percent": 15.2,
        "memory_mb": 245.8,
        "disk_mb": 1024.5,
        "child_processes": 0,
        "uptime_seconds": 3600.0,
        "restart_count": 0,
        "watch_dirs": ["/home/user/api"]
      },
      "last_incident": null
    }
  ],
  "total": 1,
  "running": 1,
  "enabled": 1,
  "service_host": "10.0.0.10"
}
```

## Cron Job Management (HTTP API)

### Register a Cron Job

```bash
curl -X POST http://localhost:9900/api/cron \
  -H "Content-Type: application/json" \
  -d '{
    "name": "data-sync",
    "command": "python sync.py",
    "schedule": "*/15 * * * *",
    "working_dir": "/home/user/project",
    "enabled": true,
    "timeout": 600,
    "env_file": ".env",
    "env_vars": {"DEBUG": "true"},
    "watch_dirs": ["/home/user/project"]
  }'
```

Fields:
- `name` (required): Unique cron job identifier
- `command` (required): Shell command to execute
- `schedule` (required): Cron expression (e.g. `*/15 * * * *`, `0 2 * * *`)
- `working_dir` (optional): Working directory
- `enabled` (optional, default `true`): Whether the job is active
- `timeout` (optional, default `300`): Maximum execution time in seconds
- `env_file` (optional): Path to `.env` file (relative paths resolved from `working_dir`)
- `env_vars` (optional): Environment variables dict (overrides `env_file`)
- `watch_dirs` (optional): Directories tracked for disk usage

### Manage & Inspect Cron Jobs

```bash
curl http://localhost:9900/api/cron
curl http://localhost:9900/api/cron/status
curl http://localhost:9900/api/cron/data-sync
curl -X PUT http://localhost:9900/api/cron/data-sync \
  -H "Content-Type: application/json" \
  -d '{"schedule": "0 3 * * *", "timeout": 900}'
curl -X POST http://localhost:9900/api/cron/data-sync/run
curl -X POST http://localhost:9900/api/cron/data-sync/stop
curl -X DELETE http://localhost:9900/api/cron/data-sync

# Validate a schedule and preview the next 5 runs
curl "http://localhost:9900/api/cron/validate?schedule=*/15%20*%20*%20*%20*"

# Execution history (limit 1-500, default 50)
curl "http://localhost:9900/api/cron/data-sync/executions?limit=20&offset=0"
curl http://localhost:9900/api/cron/data-sync/executions/1
```

Example execution record:

```json
{
  "id": 1,
  "cron_job_id": 1,
  "cron_job_name": "data-sync",
  "started_at": "2026-05-16T02:00:00",
  "finished_at": "2026-05-16T02:05:30",
  "exit_code": 0,
  "stdout": "Sync completed",
  "stderr": "",
  "success": true,
  "duration_seconds": 330.0,
  "cpu_percent": 25.5,
  "memory_mb": 150.0,
  "fix_attempted": false,
  "fix_success": null
}
```

## Error Sluice, Diagnosis, Auto-Fix & Notifications

Supervisor routes service stdout/stderr and failed cron executions through a tiered error sluice:

1. **Channel & regex gates** (`sluice.py`): Buffers candidate error lines per service (`SLUICE_WINDOW_LINES`, `SLUICE_SAMPLE_CHARS`).
2. **Jev classification** (TypeSafe API): Every `JEV_INTERVAL_MINUTES` when strong error signals are present, Jev classifies the sample and estimates whether it is a repo-fixable code/dependency bug. Every review is recorded as an `Incident`.
3. **Read-only diagnosis** (`DIAGNOSE_ENABLED=true` by default): Escalated incidents run `muse exec` with `--disable-write --disable-shell` in the service's working directory to produce a diagnosis and fix plan without modifying files.
4. **Repo-editing auto-fix** (`AUTOFIX_ENABLED=false` by default): When enabled, replaces diagnosis with a `muse exec` run that edits the repo, verifies modified files via `git status --porcelain`, and restarts the service on a `fixed` verdict.
5. **Telegram notifications** (`notify.py`): When `TELEGRAM_TOKEN` and `TELEGRAM_CHAT_ID` are set, non-noise incidents notify subject to `NOTIFY_COOLDOWN_MINUTES`; diagnosis and fix outcomes always notify.

### Manual Diagnosis & Fix

```bash
# Run read-only diagnosis in background
curl -X POST http://localhost:9900/api/services/myapp/diagnose

# Trigger a repo-editing fix in background (optional error_description query param)
curl -X POST http://localhost:9900/api/services/myapp/fix
curl -X POST "http://localhost:9900/api/services/myapp/fix?error_description=Database%20connection%20timeout"
```

Both endpoints return a background job ID (an 8-character hex ID):

```json
{
  "job_id": "a1b2c3d4",
  "status": "started",
  "service": "myapp"
}
```

Poll `/api/jobs/{job_id}` for completion.

### Incidents & Fix History

```bash
# Recent error-sluice reviews for a service (limit 1-100, default 20)
curl http://localhost:9900/api/services/myapp/incidents

# Recent reviews across all services and cron jobs (optional decision filter; limit 1-500, default 50)
curl "http://localhost:9900/api/incidents?decision=diagnosed&limit=50"

# Fix attempt history for a service (limit 1-100, default 20)
curl http://localhost:9900/api/services/myapp/fixes
```

Example `FixAttempt` entry:

```json
{
  "id": 1,
  "service_id": 1,
  "error_summary": "ModuleNotFoundError: No module named 'requests'",
  "robot_response": "... VERDICT: fixed",
  "success": true,
  "files_modified": "[\"requirements.txt\"]",
  "timestamp": "2026-05-16T10:30:00",
  "model": "muse-spark-1.3-contributor",
  "verdict": "fixed"
}
```

## AI Onboarding, Chat & Security Scanning

These endpoints invoke the `robot` CLI (`supervisor/robot_integration.py`).

### Onboarding

```bash
# List directories in ~/Code/
curl http://localhost:9900/api/projects

# Preview onboarding resolution without running AI
curl "http://localhost:9900/api/onboard/preview?project=myproject"

# Start onboarding (background job; model defaults to "opus")
curl -X POST http://localhost:9900/api/onboard \
  -H "Content-Type: application/json" \
  -d '{"project": "myproject", "model": "opus", "port": 8010}'
```

### AI Chat (SSE Stream)

```bash
curl -X POST http://localhost:9900/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "How do I add a new endpoint?",
    "project": "myapi",
    "model": "opus",
    "session_id": "abc123"
  }'
```

Returns a `text/event-stream` response of JSON events. `model` defaults to `"opus"`.

### Security Scanning

Requires the service to have `expose_caddy: true` and a `caddy_subdomain`.

```bash
# Start scan (background job; model query param defaults to "sonnet")
curl -X POST "http://localhost:9900/api/services/myapp/security-scan?model=sonnet"

# Fetch latest scan result
curl http://localhost:9900/api/services/myapp/security-scan/latest
```

## Caddy Integration

```bash
# Generated Caddyfile and exposed services
curl http://localhost:9900/api/caddy/config

# Current running Caddy config (via CADDY_ADMIN_URL)
curl http://localhost:9900/api/caddy/current

# Write config to CADDY_SUPERVISOR_FILE and reload Caddy
curl -X POST http://localhost:9900/api/caddy/reload
```

## Background Jobs

```bash
# List jobs (optional status: pending, running, completed, failed)
curl "http://localhost:9900/api/jobs?status=running"

# Get job details
curl http://localhost:9900/api/jobs/a1b2c3d4
```

Example job response:

```json
{
  "id": "a1b2c3d4",
  "name": "fix:myapp",
  "status": "completed",
  "result": {},
  "error": null,
  "created_at": "2026-05-16T10:30:00",
  "started_at": "2026-05-16T10:30:00",
  "completed_at": "2026-05-16T10:31:15",
  "progress": null,
  "duration_seconds": 75.0
}
```

## Configuration

Settings are read from environment variables and `.env` files (loaded from the current working directory, the project root, and `~/.env`).

| Variable | Default | Description |
|----------|---------|-------------|
| `SUPERVISOR_HOST` | `0.0.0.0` | Host to bind API server |
| `SUPERVISOR_PORT` | `9900` | API server port |
| `SUPERVISOR_URL` | `http://localhost:9900` | Server URL used by `supervisor` CLI subcommands |
| `SERVICE_HOST` | (auto-detect) | Host used in dashboard service links (auto-detects machine IP) |
| `CADDY_ADMIN_URL` | `http://localhost:2019` | Caddy admin API URL |
| `CADDY_DOMAIN` | `h.ph1l.uk:60443` | Domain for legacy path-based Caddy config |
| `CADDY_BASE_DOMAIN` | `ph1l.uk` | Base domain for subdomain routing |
| `CADDY_PORT` | `60443` | Port for Caddy routing |
| `CADDY_SUPERVISOR_FILE` | `/etc/caddy/supervisor.conf` | Path to generated supervisor Caddy config |
| `MONITOR_INTERVAL` | `300` | Metrics collection interval (seconds) |
| `LOG_MAX_BYTES` | `10485760` | Max log file size before rotation (10MB) |
| `LOG_BACKUP_COUNT` | `5` | Number of rotated log files to keep |
| `LOG_RETENTION_DAYS` | `3` | Days to retain logs, metrics, and cron executions in SQLite |
| `SLUICE_WINDOW_LINES` | `80` | Candidate error lines buffered per service |
| `SLUICE_SAMPLE_CHARS` | `6000` | Max characters of output sent for review |
| `TYPESAFE_API_KEY` | `""` | TypeSafe API key for Jev classification |
| `TYPESAFE_URL` | `https://api.typesafe.ai/v1/systemone` | TypeSafe endpoint URL |
| `TYPESAFE_MODEL` | `jev-latest` | Jev model name |
| `JEV_INTERVAL_MINUTES` | `30` | Minimum interval between Jev reviews per service |
| `JEV_THRESHOLD` | `0.7` | Combined `code_bug` + `dependency` probability to escalate |
| `JEV_FIXABLE_THRESHOLD` | `0.6` | Repo-fixable probability needed to escalate |
| `DIAGNOSE_ENABLED` | `true` | Run read-only diagnosis agent on repo-fixable incidents |
| `DIAGNOSE_MODEL` | `muse-spark-1.3-contributor` | Model passed to `muse exec` for diagnosis |
| `DIAGNOSE_REASONING_EFFORT` | `medium` | Reasoning effort for diagnosis agent |
| `DIAGNOSE_TIMEOUT` | `600` | Diagnosis agent timeout (seconds) |
| `DIAGNOSE_MAX_STEPS` | `40` | Max model steps per diagnosis |
| `DIAGNOSE_COOLDOWN_MINUTES` | `360` | Minimum gap between diagnoses per service |
| `DIAGNOSE_DAILY_CAP` | `12` | Max diagnoses per 24h across all services |
| `AUTOFIX_ENABLED` | `false` | Allow repo-editing fix agent to run automatically |
| `AUTOFIX_TIMEOUT` | `900` | Fix agent timeout (seconds) |
| `FIX_MODEL` | `muse-spark-1.3-contributor` | Model passed to `muse exec` for fixes |
| `FIX_REASONING_EFFORT` | `medium` | Reasoning effort for fix agent |
| `FIX_MAX_STEPS` | `80` | Max model steps per fix |
| `FIX_COOLDOWN_MINUTES` | `360` | Minimum gap between fix attempts per service |
| `FIX_DAILY_CAP` | `6` | Max fix attempts per 24h across all services |
| `TELEGRAM_TOKEN` | `""` | Telegram bot token for notifications |
| `TELEGRAM_CHAT_ID` | `""` | Telegram chat ID for notifications |
| `NOTIFY_COOLDOWN_MINUTES` | `360` | Minimum gap between notifications per service |
| `MAX_RESTART_ATTEMPTS` | `3` | Max rapid crash restarts before giving up |
| `RESTART_DELAY` | `5` | Delay before restarting a service (seconds) |

### Data Storage

All persistent state lives under `~/.supervisor/`:

```
~/.supervisor/
├── supervisor.db      # SQLite database (WAL mode)
├── supervisor.log     # Rotated supervisor log
└── logs/
    └── <service>/     # Per-service rotated stdout/stderr logs
```

### Rebuilding Dashboard CSS

The dashboard uses precompiled Tailwind CSS at `supervisor/static/tailwind.css`. After changing utility classes in `supervisor/templates/` or `supervisor/static/*.js`, run:

```bash
./scripts/build_css.sh
```

## API Endpoint Summary

### Services
- `GET /api/services` — List all services
- `POST /api/services` — Register a service
- `GET /api/services/{name}` — Get service details
- `PUT /api/services/{name}` — Update service configuration
- `DELETE /api/services/{name}` — Stop and delete service
- `POST /api/services/{name}/start` — Start service
- `POST /api/services/{name}/stop` — Stop service
- `POST /api/services/{name}/restart` — Restart service
- `POST /api/services/{name}/enable` — Enable auto-start and crash-restart
- `POST /api/services/{name}/disable` — Disable auto-start and crash-restart
- `GET /api/services/{name}/logs` — Service logs (`level`, `limit`, `offset`, `after_id`)
- `GET /api/services/{name}/metrics` — Resource history (`hours`)
- `GET /api/services/{name}/metrics/current` — Current resource usage
- `POST /api/services/{name}/diagnose` — Trigger read-only diagnosis (background job)
- `POST /api/services/{name}/fix` — Trigger repo-editing fix (background job; optional `error_description`)
- `GET /api/services/{name}/fixes` — Fix attempt history (`limit`)
- `GET /api/services/{name}/incidents` — Error-sluice incident history (`limit`)
- `POST /api/services/{name}/security-scan` — Run security scan (background job; `model`)
- `GET /api/services/{name}/security-scan/latest` — Latest security scan result

### Cron Jobs
- `GET /api/cron` — List all cron jobs
- `POST /api/cron` — Register a cron job
- `GET /api/cron/status` — Cron overview with 24h stats
- `GET /api/cron/validate` — Validate a cron expression (`schedule`)
- `POST /api/cron/tick` — Trigger due jobs (called by system cron)
- `GET /api/cron/{name}` — Get cron job details
- `PUT /api/cron/{name}` — Update cron job
- `DELETE /api/cron/{name}` — Delete cron job
- `POST /api/cron/{name}/run` — Run cron job immediately
- `POST /api/cron/{name}/stop` — Stop running cron job
- `GET /api/cron/{name}/executions` — Execution history (`limit`, `offset`)
- `GET /api/cron/{name}/executions/{id}` — Specific execution record

### Incidents, Jobs, Caddy, AI & System
- `GET /api/incidents` — Recent incidents across all services and cron jobs (`decision`, `limit`)
- `GET /api/jobs` — List background jobs (`status`)
- `GET /api/jobs/{job_id}` — Get job status/result
- `GET /api/caddy/config` — Generated Caddyfile and exposed services
- `GET /api/caddy/current` — Current running Caddy config
- `POST /api/caddy/reload` — Write and reload Caddy config
- `GET /api/projects` — List projects in `~/Code/`
- `POST /api/onboard` — Onboard project with AI (background job)
- `GET /api/onboard/preview` — Preview project path resolution (`project`)
- `POST /api/chat` — Stream AI chat (SSE)
- `GET /api/status` — Overview of all services
- `GET /api/supervisor/logs` — Tail supervisor log (`lines`, `offset`)
- `GET /` — Web dashboard

## Troubleshooting

- **Service won't start**: Check `supervisor logs <name> --level error`. Verify `working_dir`, check port conflicts (`lsof -i :<port>`), and verify the command works when run directly in `working_dir`.
- **Cron job not triggering**: Confirm `crontab -l` includes `* * * * * curl -s -X POST http://localhost:9900/api/cron/tick > /dev/null`, check `supervisor cron status`, and validate the schedule with `/api/cron/validate`.
- **Diagnosis or auto-fix not running**:
  - Automatic review requires `TYPESAFE_API_KEY` for Jev classification.
  - Read-only diagnosis is on by default (`DIAGNOSE_ENABLED=true`); repo-editing auto-fix is off by default (`AUTOFIX_ENABLED=false`).
  - Both require `muse` on `PATH` and a resolvable `working_dir`.
  - Check `/api/incidents` for `decision` values (`dismissed`, `jev_unavailable`, `cooldown`, `daily_cap`, `disabled`, `diagnosed`, `fix_attempted`).
- **Caddy reload fails**: Verify Caddy is running and reachable at `CADDY_ADMIN_URL`, and that supervisor has write permission to `CADDY_SUPERVISOR_FILE`.
- **Dashboard or CLI cannot connect**: Check `curl http://localhost:9900/api/status` and inspect `~/.supervisor/supervisor.log`. If running on a non-default port, set `SUPERVISOR_URL` for the CLI.
