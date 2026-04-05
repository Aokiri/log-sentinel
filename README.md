# log-sentinel `v0.1.0`

CLI tool that parses SSH auth logs, detects anomalous IPs using an autoencoder, and generates a plain-English incident summary using a local LLM.

Built as a learning project at the intersection of security operations and applied ML.

---

## What it does

1. Parses `/var/log/auth.log`-style files and normalizes events into structured data
2. Extracts per-IP behavioral features (attempt rate, failed ratio, unique usernames tried, etc.)
3. Runs those features through a PyTorch autoencoder — IPs with high reconstruction error are flagged as anomalies
4. Applies deterministic rules in parallel (brute force thresholds, invalid user counts) to catch cases the model might miss
5. Applies different flagging logic for internal vs. external IPs — internal traffic is only flagged if rules explicitly fire, never by the model alone
6. Cross-references suspicious IPs against [AbuseIPDB](https://www.abuseipdb.com/) (optional)
7. Generates a concise SOC-style incident summary using a local LLM via [Ollama](https://ollama.com/)
8. Optionally exports the full report as a Markdown file

---

## Requirements

- Python 3.11+
- [uv](https://docs.astral.sh/uv/)
- [Ollama](https://ollama.com/) running locally with `llama3.2:3b` pulled

```bash
ollama pull llama3.2:3b
```

---

## Setup

```bash
git clone https://github.com/Aokiri/log-sentinel.git
cd log-sentinel

uv venv && source .venv/bin/activate
uv pip install -e ".[dev]"

cp .env.example .env
```

---

## Usage

```bash
# basic
log-sentinel path/to/auth.log

# adjust detection sensitivity (default: 60)
log-sentinel path/to/auth.log --threshold 75

# enrich flagged IPs against AbuseIPDB
log-sentinel path/to/auth.log --enrich

# export report to markdown
log-sentinel path/to/auth.log --output report.md

# combine options
log-sentinel path/to/auth.log --threshold 70 --enrich --output reports/2026-04-05.md
```

### `--threshold`

Controls the percentile cutoff for the anomaly model. A value of `60` flags the top 40% of IPs by reconstruction error. Higher values are more conservative (fewer flags), lower values are more aggressive.

---

## Example output

```
                  Anomalías detectadas
╭────────────────┬────────┬────────┬────────────────────╮
│ IP origen      │ Score  │ Fallos │ Usuarios inválidos │
├────────────────┼────────┼────────┼────────────────────┤
│ 185.220.101.47 │ 100.0% │ 18     │ 7                  │
│ 92.118.160.11  │ 66.9%  │ 4      │ 0                  │
│ 45.141.84.200  │ 39.0%  │ 5      │ 3                  │
╰────────────────┴────────┴────────┴────────────────────╯

Summary:
Three external IPs were flagged showing clear brute-force SSH patterns.
185.220.101.47 is the most aggressive, with 18 failed attempts across
multiple sessions targeting root and common usernames. Risk level: High.
```

---

## How anomaly detection works

The tool trains a small autoencoder on the behavioral features of every IP in the log. IPs that are hard to reconstruct — because their behavior deviates significantly from the rest — get high anomaly scores.

Scores are normalized between 0 and 1 using min-max scaling across all IPs in the log, so the score always reflects relative anomalousness within that specific file.

Internal (RFC 1918) IPs are handled separately: the model score alone is never enough to flag them. They only appear in results if deterministic rules fire (e.g. repeated failed logins, multiple invalid usernames).

---

## Running tests

```bash
pytest tests/ -v
```

---

## Tech stack

| Tool | Role |
|---|---|
| `pandas` | Log parsing and feature aggregation |
| `PyTorch` | Autoencoder for unsupervised anomaly detection |
| `scikit-learn` | Feature scaling |
| `Ollama` + `llama3.2:3b` | Local LLM for incident summarization |
| `typer` + `rich` | CLI and terminal output |
| `requests` | AbuseIPDB integration |

---

## Project structure

```
src/log_sentinel/
├── cli.py          # entrypoint and report export
├── parser.py       # log parsing and normalization
├── integrations.py # AbuseIPDB
├── analyzer.py     # anomaly detection + LLM summarization
```

---

## Limitations

- Trained on a single log file per run — no persistent model between executions
- Detection quality scales with log size; very short logs (< 10 unique IPs) reduce model reliability
- Only supports `auth.log`-style SSH logs currently; Apache, Windows Event Logs, and firewall logs would require additional parsers

---

## Future plans

These are known limitations and planned improvements for future versions.

- **Additional log formats** — Apache/Nginx access logs, Windows Event Logs, and firewall logs, each requiring its own parser module
- **Real-time monitoring** — `watchdog` is already a project dependency; a future mode would tail a live log file and alert on anomalies as they happen instead of running on a static file
- **Pre-trained model** — the autoencoder currently trains fresh on each run, which limits reliability on short logs; pre-training on the [Loghub SSH dataset](https://github.com/logpai/loghub) (~655K labeled entries) would give the model a meaningful baseline before it sees the target log
- **Persistent model storage** — once pre-training exists, saving and loading model weights so each run can fine-tune incrementally rather than starting from scratch
- **Cross-session IP tracking** — correlating anomalies across multiple log files to detect slow, low-volume attacks that stay under per-session thresholds
- **JSON export** — alongside the existing Markdown report, a structured export for piping results into SIEMs or other downstream tools
