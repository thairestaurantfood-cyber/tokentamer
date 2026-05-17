# TokenTamer

TokenTamer is a small, local-first CLI for tracking AI token spend before it quietly turns into a bill you did not mean to create.

It logs model usage by script, calculates estimated cost, shows daily spend, enforces per-script budgets, and can send Telegram alerts when a workflow approaches or crosses its daily limit.

If you run agent loops, cron jobs, coding assistants, batch summarizers, or experimental AI scripts, TokenTamer gives you the missing control layer: simple visibility into which automation is spending money, how fast, and when it needs to stop.

## Why Developers Need It

AI automation is easy to start and surprisingly easy to overspend on.

A script that looks harmless during testing can become expensive when it runs every hour, processes larger inputs, retries on failure, or gets wired into a background agent. Most developers only notice the problem later, after checking a provider dashboard or invoice.

TokenTamer catches that earlier.

- Track token usage per script or workflow
- Estimate cost for supported model pricing
- Set daily budgets per script
- See a clean terminal status report
- Trigger warnings at configurable thresholds
- Send Telegram alerts when spend gets risky
- Store everything locally in SQLite

TokenTamer is intentionally lightweight. It does not require a web service, an account, or a hosted backend. Drop it next to your AI scripts and start logging usage.

## Features

- **Usage logging**: record prompt tokens, completion tokens, model, script name, and optional task labels.
- **Daily status view**: see today's spend grouped by script and model.
- **Budget tracking**: define per-script daily limits with warning thresholds.
- **Budget alerts**: alerts fire once per threshold per day at warning and over-budget levels.
- **Telegram notifications**: receive alerts wherever you already monitor your systems.
- **Local SQLite storage**: data is stored at `~/jarvis/memory/tokentamer.db`.
- **Demo mode**: generate sample usage and budgets to preview the output quickly.

## Install

TokenTamer is a single Python script with no external Python package dependencies.

### Requirements

- Python 3.9+
- A terminal
- Optional: Telegram bot token and chat ID for alerts

### Clone or copy

```bash
git clone https://github.com/YOUR_USERNAME/tokentamer.git
cd tokentamer
```

If you are using it inside an existing JARVIS workspace:

```bash
cd ~/jarvis/products/tokentamer
```

Make the CLI executable:

```bash
chmod +x main.py
```

Run a quick smoke test:

```bash
python3 main.py --demo
```

## Usage

TokenTamer has three main commands:

- `log` records token usage
- `budget` sets a daily budget for a script
- `status` shows today's usage and budget state

### Load Demo Data

```bash
python3 main.py --demo
```

This resets the local TokenTamer database, adds sample usage, creates example budgets, and prints the status report.

### Log Usage

Use `log` after an AI call completes:

```bash
python3 main.py log \
  --script daily_plan \
  --model mistral-small-latest \
  --in 1250 \
  --out 420 \
  --task "morning planning run"
```

Example output:

```text
Logged:daily_plan|1250in/420out|$0.00025
```

The `--script` name is the workflow or automation you want to track. Use stable names like `daily_plan`, `repo_review`, `support_triage`, or `agent_loop` so your budget reports stay readable.

### Set A Daily Budget

```bash
python3 main.py budget --script daily_plan --limit 0.25 --alert 80
```

Example output:

```text
Budget:daily_plan=$0.25/day alert 80%
```

This creates a daily budget of `$0.25` for `daily_plan` and sends a warning when that script reaches 80% of the limit.

### Check Status

```bash
python3 main.py status
```

Example output:

```text
==========================================================
  TOKENTAMER - 2026-05-17   Total: $0.0184
==========================================================
  Script              Model                  In    Out     Cost
  jarvis_quality      large               4,820  1,930 $  0.0212
  daily_plan          small               3,400  1,120 $  0.0007
  evolve              small               2,950    880 $  0.0006

  Budgets:
  evolve            [████████░░] 80% $0.0400/$0.05 WARN
  daily_plan        [████░░░░░░] 40% $0.0080/$0.02 OK
==========================================================
```

The status command also checks budgets. If a script crosses its configured warning threshold or reaches 100% of its daily budget, TokenTamer sends a Telegram alert if alerts are configured.

## Budget Alerts

TokenTamer currently checks two alert levels:

- The configured warning threshold, such as `80%`
- The hard budget threshold at `100%`

Alerts are sent once per script, per day, per threshold. That means you will not get spammed every time `status` runs after a workflow is already over budget.

Example:

```bash
python3 main.py budget --script repo_review --limit 1.00 --alert 75
python3 main.py log --script repo_review --model mistral-large-latest --in 180000 --out 45000
python3 main.py status
```

If `repo_review` crosses 75% or 100% of its daily budget, TokenTamer records that the alert was sent and will not repeat the same threshold alert again until the next day.

## Telegram Alerts Setup

Telegram alerts are optional. TokenTamer works normally without them.

To enable alerts, create a Telegram bot and export two environment variables:

```bash
export TG_TOKEN="your-telegram-bot-token"
export TG_CHAT="your-chat-id"
```

Then set a budget and log usage as usual:

```bash
python3 main.py budget --script agent_loop --limit 0.50 --alert 80
python3 main.py log --script agent_loop --model mistral-large-latest --in 100000 --out 25000
python3 main.py status
```

When a threshold is crossed, TokenTamer sends a message like:

```text
TOKENTAMER 80% WARNING

Script: agent_loop
Spent: $0.4020 / $0.50
Threshold: 80%

Budget running low
```

For persistent shell configuration, add the exports to your shell profile:

```bash
echo 'export TG_TOKEN="your-telegram-bot-token"' >> ~/.bashrc
echo 'export TG_CHAT="your-chat-id"' >> ~/.bashrc
source ~/.bashrc
```

### Finding Your Telegram Chat ID

One common setup path:

1. Create a bot with Telegram's `@BotFather`.
2. Send your bot a message from the Telegram account or group you want alerts delivered to.
3. Visit `https://api.telegram.org/botYOUR_TOKEN/getUpdates`.
4. Copy the `chat.id` value into `TG_CHAT`.

## Supported Pricing

TokenTamer currently includes built-in pricing estimates for:

- `mistral-small-latest`
- `mistral-large-latest`

Unknown models fall back to the default small-model estimate.

Pricing changes over time, so treat TokenTamer as an operational guardrail rather than an accounting system. Before using it for production billing decisions, update the `PRICES` map in `main.py` to match your provider's current published rates.

## Suggested Integration Pattern

After each AI provider call, capture usage from the provider response and send it to TokenTamer:

```bash
python3 main.py log \
  --script "$WORKFLOW_NAME" \
  --model "$MODEL_NAME" \
  --in "$PROMPT_TOKENS" \
  --out "$COMPLETION_TOKENS" \
  --task "$TASK_NAME"
```

For automated agents, run `status` on a schedule:

```bash
*/15 * * * * cd ~/jarvis/products/tokentamer && python3 main.py status
```

That gives you a lightweight watchdog loop for runaway scripts.

## Coming Soon

### Web Dashboard

TokenTamer is designed to grow into a local web dashboard for AI spend control.

Planned dashboard features:

- Real-time spend by script, model, and task
- Budget editing from the browser
- Usage charts by day and workflow
- Alert history
- Model pricing configuration
- Exportable CSV reports
- Local-first deployment for private agent stacks

The goal is simple: make AI cost visibility as normal as logs, metrics, and tests.

## Roadmap

- Add more provider pricing presets
- Add CSV export
- Add weekly and monthly budget windows
- Add config file support
- Add package installation via `pipx`
- Add tests for budget thresholds and alert deduplication
- Build the local web dashboard

## License

License not specified yet.

If you plan to publish TokenTamer publicly, add a license before release so users know how they can use, modify, and contribute to it.
