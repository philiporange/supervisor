# Supervisor

A unified service manager for Python/FastAPI projects with process supervision, cron job scheduling, resource monitoring, auto-fix capabilities, and Caddy integration.

## Installation

```bash
cd /path/to/supervisor
pip install -e .

# Or install dependencies only
pip install -r requirements.txt

# Install systemd service
sudo cp supervisor.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable supervisor
sudo systemctl start supervisor

# Enable cron job scheduling (triggers once per minute)
(crontab -l 2>/dev/null; echo "* * * * * curl -s -X POST http://localhost:9900/api/cron/tick > /dev/null") | crontab -
```

## Usage

```bash
# Run the server directly
supervisor
# or
supervisor serve
# or via python module
python -m supervisor
```

Dashboard available at `http://localhost:9900`.

### CLI

The `supervisor` CLI also talks to a running server (set `SUPERVISOR_URL` to override `http://localhost:9900`):

```bash
supervisor status
supervisor ls
supervisor add myapp "python /path/to/run.py" --port 8000 --dir /path/to
supervisor start|stop|restart|enable|disable|rm myapp
supervisor logs myapp --level error --limit 50
supervisor cron ls|status|run|stop|logs|add|rm ...
supervisor onboard myproject --model opus
supervisor projects
supervisor install-skill
```

See [USAGE.md](USAGE.md) for the full CLI and HTTP API reference.

### Register a service

```bash
curl -X POST http://localhost:9900/api/services \
  -H "Content-Type: application/json" \
  -d '{
    "name": "myapp",
    "command": "python /path/to/run.py",
    "port": 8000,
    "enabled": true
  }'
```

### Onboard a project with AI

Use the Chat tab in the dashboard or API:

```bash
# Onboard by project name (assumes ~/Code/<name>)
curl -X POST http://localhost:9900/api/onboard \
  -H "Content-Type: application/json" \
  -d '{"project": "myproject", "model": "opus"}'

# Or by full path
curl -X POST http://localhost:9900/api/onboard \
  -H "Content-Type: application/json" \
  -d '{"project": "/path/to/project", "model": "opus"}'
```

The AI will analyze the project, determine how to run it, and register it with supervisor.
Projects use `~/.{project_name}/` as the default data directory for databases, logs, and cache.

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/services | List all services |
| POST | /api/services | Register new service |
| GET | /api/services/{name} | Get service details |
| PUT | /api/services/{name} | Update service configuration |
| DELETE | /api/services/{name} | Remove service |
| POST | /api/services/{name}/start | Start service |
| POST | /api/services/{name}/stop | Stop service |
| POST | /api/services/{name}/enable | Auto-start with the supervisor and restart after crashes |
| POST | /api/services/{name}/disable | Never auto-start or crash-restart; a running process is left alone |
| POST | /api/services/{name}/restart | Restart service |
| GET | /api/services/{name}/logs | Get service logs |
| GET | /api/services/{name}/metrics | Get resource history |
| GET | /api/services/{name}/metrics/current | Get current resource usage |
| POST | /api/services/{name}/fix | Trigger auto-fix (background job) |
| GET | /api/services/{name}/fixes | Get fix attempt history |
| POST | /api/services/{name}/security-scan | Run security scan (background job) |
| GET | /api/services/{name}/security-scan/latest | Get latest security scan results |
| GET | /api/services/{name}/incidents | Error-sluice review history, with diagnoses |
| POST | /api/services/{name}/diagnose | Run the read-only diagnosis agent on recent errors |
| GET | /api/incidents | Recent reviews across all services |
| GET | /api/status | Overview of all services |
| GET | /api/cron | List all cron jobs |
| POST | /api/cron | Register new cron job |
| GET | /api/cron/{name} | Get cron job details |
| PUT | /api/cron/{name} | Update cron job |
| DELETE | /api/cron/{name} | Remove cron job |
| POST | /api/cron/{name}/run | Trigger cron job immediately |
| POST | /api/cron/{name}/stop | Stop running cron job |
| GET | /api/cron/{name}/executions | Get execution history |
| GET | /api/cron/{name}/executions/{id} | Get specific execution record |
| POST | /api/cron/tick | Trigger scheduled jobs (called by system cron) |
| GET | /api/cron/status | Cron jobs overview |
| GET | /api/cron/validate | Validate cron schedule expression |
| GET | /api/jobs | List background jobs |
| GET | /api/jobs/{id} | Get job status/result |
| GET | /api/supervisor/logs | Get supervisor logs |
| GET | /api/caddy/config | Get generated Caddy config |
| GET | /api/caddy/current | Get current running Caddy config |
| POST | /api/caddy/reload | Reload Caddy config |
| GET | /api/projects | List available projects in ~/Code/ |
| POST | /api/onboard | Onboard project with AI |
| GET | /api/onboard/preview | Preview onboard without running |
| POST | /api/chat | Stream chat with AI (SSE) |

### Service Registration Options

```json
{
  "name": "myapp",
  "command": "python /path/to/run.py",
  "working_dir": "/path/to",
  "port": 8000,
  "enabled": true,
  "expose_caddy": true,
  "caddy_subdomain": "myapp",
  "watch_dirs": ["/path/to/project", "/path/to/data"]
}
```

- `name` - Unique identifier
- `command` - Command to run
- `working_dir` - Working directory (optional, auto-detected)
- `port` - Port for health checks and Caddy
- `enabled` - Auto-start on supervisor boot
- `expose_caddy` - Add to Caddy reverse proxy
- `caddy_subdomain` - Subdomain for Caddy routing (e.g., "myapp" -> myapp.domain.com)
- `caddy_path` - Legacy path-based routing (deprecated in favor of subdomain)
- `watch_dirs` - Directories to track for disk usage (defaults to working_dir)

### Register a cron job

```bash
curl -X POST http://localhost:9900/api/cron \
  -H "Content-Type: application/json" \
  -d '{
    "name": "backup",
    "command": "python /path/to/backup.py",
    "schedule": "0 2 * * *",
    "working_dir": "/path/to/project",
    "enabled": true
  }'
```

### Cron Job Registration Options

```json
{
  "name": "backup",
  "command": "python /path/to/backup.py",
  "schedule": "0 2 * * *",
  "working_dir": "/path/to/project",
  "enabled": true,
  "timeout": 300,
  "env_file": "/path/to/.env",
  "env_vars": {"API_KEY": "secret", "DEBUG": "true"}
}
```

- `name` - Unique identifier
- `command` - Command to run
- `schedule` - Cron expression (e.g., `*/15 * * * *` for every 15 minutes)
- `working_dir` - Working directory for the command
- `enabled` - Whether the job is active
- `timeout` - Maximum execution time in seconds (default: 300)
- `env_file` - Path to a .env file to load (relative paths resolved from working_dir)
- `env_vars` - Dictionary of environment variables (overrides env_file values)

Cron jobs capture stdout/stderr, track CPU/memory usage during execution, and can trigger auto-fix on failures if a working directory is set.

## Features

- **Process Management** - Start/stop/restart with graceful shutdown
- **Crash Recovery** - Auto-restarts crashed services with backoff (restart counter resets after 10 minutes of stable uptime)
- **Cron Scheduling** - Run scripts on cron schedules with execution history and resource tracking
- **Log Capture** - Stores stdout/stderr in SQLite and size-rotated log files
- **Resource Monitoring** - Tracks CPU/memory/disk usage per service and cron job
- **Error Sluice** - Tiered error detection: stderr channel, regex, a cheap Jev typed classifier, then a read-only coding agent that diagnoses the fault and plans a fix. An agent that edits the repo is available but off by default. Every review is recorded as an incident
- **Telegram Notifications** - Incidents Jev does not call noise are sent to Telegram, with a per-service cooldown; diagnoses and fix outcomes always are
- **Security Scanning** - AI-powered security analysis for Caddy-exposed services
- **AI Onboarding** - Analyze projects and register them automatically using Robot AI
- **AI Chat** - Interactive chat assistant for project help and debugging
- **Background Jobs** - Long operations run async with job tracking
- **Caddy Integration** - Generates subdomain-based reverse proxy config
- **Web Dashboard** - View and control services and cron jobs from browser with live updates

## Configuration

The dashboard's Tailwind CSS is precompiled into `supervisor/static/tailwind.css`. After changing classes in the templates or scripts, rebuild it with `scripts/build_css.sh` (needs npx) and commit the result.

Environment variables (or `.env` file):

| Variable | Default | Description |
|----------|---------|-------------|
| SUPERVISOR_HOST | 0.0.0.0 | Host to bind API server |
| SUPERVISOR_PORT | 9900 | API port |
| SUPERVISOR_URL | http://localhost:9900 | Server URL used by CLI subcommands |
| SERVICE_HOST | (auto-detect) | Host for service links (auto-detects machine IP) |
| CADDY_ADMIN_URL | http://localhost:2019 | Caddy admin API |
| CADDY_DOMAIN | h.ph1l.uk:60443 | Domain for Caddy config |
| CADDY_BASE_DOMAIN | ph1l.uk | Base domain for subdomain routing |
| CADDY_PORT | 60443 | Port for Caddy routing |
| CADDY_SUPERVISOR_FILE | /etc/caddy/supervisor.conf | Path to supervisor Caddy config |
| MONITOR_INTERVAL | 300 | Metrics collection interval (seconds) |
| LOG_MAX_BYTES | 10485760 | Max log file size before rotation, supervisor and per-service logs (10MB) |
| LOG_BACKUP_COUNT | 5 | Number of rotated log files to keep |
| LOG_RETENTION_DAYS | 3 | Days to keep logs in database |
| SLUICE_WINDOW_LINES | 80 | Candidate error lines kept per service |
| SLUICE_SAMPLE_CHARS | 6000 | Max characters of output sent for review |
| TYPESAFE_API_KEY | | TypeSafe key for the Jev classification tier |
| TYPESAFE_URL | https://api.typesafe.ai/v1/systemone | TypeSafe endpoint |
| TYPESAFE_MODEL | jev-latest | Jev model |
| JEV_INTERVAL_MINUTES | 30 | Minimum gap between Jev reviews of one service |
| JEV_THRESHOLD | 0.7 | code_bug + dependency probability needed to escalate |
| JEV_FIXABLE_THRESHOLD | 0.6 | Repo-fixable probability needed to escalate |
| DIAGNOSE_ENABLED | true | Run the read-only diagnosis agent on repo-fixable incidents |
| DIAGNOSE_MODEL | muse-spark-1.3-contributor | Model passed to `muse exec` for diagnosis |
| DIAGNOSE_REASONING_EFFORT | medium | Reasoning effort for the diagnosis agent |
| DIAGNOSE_TIMEOUT | 600 | Diagnosis agent timeout (seconds) |
| DIAGNOSE_MAX_STEPS | 40 | Cap on agent model steps per diagnosis |
| DIAGNOSE_COOLDOWN_MINUTES | 360 | Minimum gap between diagnoses of one service |
| DIAGNOSE_DAILY_CAP | 12 | Maximum diagnoses per 24 hours across all services |
| TELEGRAM_TOKEN | | Telegram bot token for notifications |
| TELEGRAM_CHAT_ID | | Telegram chat that receives notifications |
| NOTIFY_COOLDOWN_MINUTES | 360 | Minimum gap between notifications about one service |
| AUTOFIX_ENABLED | false | Allow the repo-editing agent to run automatically instead of diagnosis |
| AUTOFIX_TIMEOUT | 900 | Coding-agent timeout (seconds) |
| FIX_MODEL | muse-spark-1.3-contributor | Model passed to `muse exec` |
| FIX_REASONING_EFFORT | medium | Reasoning effort for the fix agent |
| FIX_MAX_STEPS | 80 | Cap on agent model steps per fix |
| FIX_COOLDOWN_MINUTES | 360 | Minimum gap between fix attempts on one service |
| FIX_DAILY_CAP | 6 | Maximum fix attempts per 24 hours across all services |
| MAX_RESTART_ATTEMPTS | 3 | Max rapid restarts before giving up (resets after stable uptime) |
| RESTART_DELAY | 5 | Delay before restarting crashed services (seconds) |

## Data

All data stored in `~/.supervisor/`:
- `supervisor.db` - SQLite database
- `supervisor.log` - Supervisor logs (with rotation, max 10MB x 5 files)
- `logs/{service}/` - Per-service log files

## Project Structure

```
supervisor/
├── __init__.py           # Package exports, version
├── __main__.py           # Entry point for python -m supervisor
├── cli.py                # CLI client and server launcher
├── main.py               # FastAPI app, API endpoints, lifespan management
├── config.py             # Configuration from environment variables
├── models.py             # Peewee database models
├── process.py            # Process manager for starting/stopping services
├── monitor.py            # Resource monitoring and metrics collection
├── cron.py               # Cron job scheduler and execution
├── caddy.py              # Caddy reverse proxy config generation
├── sluice.py             # Error sluice channel/regex gates, windows, and Jev classifier
├── fixer.py              # Error sluice orchestration, diagnosis, auto-fix, and notifications
├── fix_agent.py          # Headless muse exec runners for diagnosis and fix
├── notify.py             # Telegram Bot API notifications
├── logtail.py            # Incremental tailing of supervisor.log
├── robot_integration.py  # Robot AI chat, onboarding, and security scanning
├── jobs.py               # Background job manager
├── templates/
│   └── index.html        # Dashboard HTML template
├── static/
│   ├── styles.css        # Custom styles
│   ├── tailwind.css      # Compiled Tailwind CSS
│   ├── tailwind.src.css  # Tailwind CSS entry point
│   ├── core.js           # State, API, utilities, tabs, modals
│   ├── services.js       # Service management and security scans
│   ├── monitoring.js     # Logs, metrics charts, incidents, fixes
│   ├── jobs.js           # Background job views
│   ├── caddy.js          # Caddy config display
│   ├── chat.js           # AI chat interface
│   └── cron.js           # Cron job management
└── prompts/
    ├── diagnose.md       # Read-only diagnosis prompt
    ├── fix.md            # Auto-fix prompt
    ├── onboard.md        # AI onboarding prompt
    └── security_scan.md  # Security scan prompt
```
