# reposcope

reposcope is a command-line tool that analyzes any public GitHub repository and produces a structured health report in your terminal. Point it at any repo and get an instant snapshot: commit activity, issue resolution rates, language composition, top contributors, CI status, and an overall health score — all without leaving your shell.

[![CI](https://github.com/yourusername/reposcope/actions/workflows/ci.yml/badge.svg)](https://github.com/yourusername/reposcope/actions)
[![PyPI](https://img.shields.io/pypi/v/reposcope.svg)](https://pypi.org/project/reposcope/)
[![Python](https://img.shields.io/pypi/pyversions/reposcope.svg)](https://pypi.org/project/reposcope/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

```
$ reposcope psf/requests

  psf/requests
  A simple, yet elegant, HTTP library.
  https://github.com/psf/requests

  Stars: 32,456    Forks: 5,821    Watchers: 728    Open issues: 241

  Health Score: 82/100  Grade: A  (Great)

  Activity         ████████████░░░░░░░░  72/100
  Maintenance      █████████████████░░░  88/100
  Community        ████████████████████  100/100
  Documentation    ████████████████████  100/100
  CI / CD          ████████████████████  100/100

  Commits (30d):     18
  Commits (90d):     54
  Last commit:       3 days ago
  Latest release:    v2.32.3 (2 months ago)

  Close rate:        95.2%
  Avg time to close: 6.3 days

  Python    ████████████████████  98.7%
  Makefile  █░░░░░░░░░░░░░░░░░░░  0.9%
  Shell     ░░░░░░░░░░░░░░░░░░░░  0.4%

  #1  kennethreitz     12,847 commits
  #2  nateprewitt       3,201 commits
  #3  sigmavirus24      2,988 commits

  Default branch:  main
  License:         Apache Software License
  CI/CD:           Detected
  Created:         Feb 14, 2011
```

---

## Why reposcope

Evaluating a repository usually means jumping between multiple GitHub tabs: the commit graph, the issues list, the Actions tab, the contributors page. reposcope pulls all of that together in a single command and surfaces the signals that actually matter — is this project actively maintained? Does it close issues quickly? Does it have tests and CI? Is the community growing or stagnant?

It is useful when vetting a dependency before adding it to a project, doing a quick audit of your own repositories, or assessing an unfamiliar codebase before contributing.

---

## Installation

```bash
pip install reposcope
```

Requires Python 3.10 or later. The only runtime dependencies are `typer` (CLI) and `rich` (terminal output). All GitHub API communication uses the Python standard library — no `requests` or `httpx` required.

---

## Usage

```bash
# Basic report
reposcope psf/requests

# Show the top 10 contributors instead of 5
reposcope --top 10 pallets/flask

# Pass a GitHub token directly
reposcope --token ghp_xxxx django/django

# Set a token via environment variable (recommended)
export GITHUB_TOKEN=ghp_xxxx
reposcope torvalds/linux

# Disable color for piping or saving to a file
reposcope --no-color psf/black > report.txt
```

### All options

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--token` | `-t` | None | GitHub personal access token. Also read from `GITHUB_TOKEN`. |
| `--top` | `-n` | 5 | Number of top contributors to display (1–20). |
| `--no-color` | | False | Strip all Rich formatting from output. |
| `--help` | | | Show usage and exit. |

### Authentication

Without a token, the GitHub API allows 60 requests per hour per IP address. With a token, the limit rises to 5,000 requests per hour. For most repos a single reposcope run uses 6–8 API calls, so unauthenticated use is fine for occasional lookups. If you are running it repeatedly or against large repos, set `GITHUB_TOKEN`.

Generate a token at [github.com/settings/tokens](https://github.com/settings/tokens). No special scopes are needed for public repositories. Add the `repo` scope only if you want to analyze private repos you have access to.

---

## Health score

The health score is a single number from 0 to 100 that summarizes the overall state of a repository. It is computed as a weighted average of five independent dimensions.

| Dimension | Weight | What it measures |
|-----------|--------|-----------------|
| Activity | 30% | Commit frequency over the past 30 days, log-scaled so a repo with 50 commits scores near 100 without punishing smaller projects. |
| Maintenance | 25% | Average of the issue close rate and how recently the last commit was pushed. A repo that closes 90% of issues and pushed yesterday scores near 100. |
| Community | 20% | Star and fork counts, both log-scaled against realistic ceilings (10k stars, 2k forks), plus a small bonus for each topic tag added. |
| Documentation | 15% | Whether the repo has a description (40 pts), a license (30 pts), and a wiki or discussions tab enabled (30 pts). |
| CI/CD | 10% | Binary — does the repo have at least one GitHub Actions workflow defined? |

Scores map to letter grades: **A+** (90–100), **A** (80–89), **B** (70–79), **C** (55–69), **D** (40–54), **F** (below 40).

---

## Architecture

```
reposcope/
├── src/reposcope/
│   ├── cli.py            # Entry point. Parses arguments, handles top-level errors.
│   ├── github_client.py  # Thin wrapper around the GitHub REST API v3.
│   │                     # Uses urllib only — no third-party HTTP library.
│   ├── analyzer.py       # Fetches data via the client, runs all metric calculations,
│   │                     # and assembles a typed RepoReport dataclass.
│   └── display.py        # Renders the RepoReport to the terminal using Rich.
└── tests/
    ├── test_analyzer.py       # Unit tests for parsers and the scoring algorithm.
    └── test_github_client.py  # Unit tests for API error handling.
```

The design follows a strict three-stage pipeline: **fetch → analyze → display**. Each stage has no knowledge of the others. The analyzer receives a client and returns a plain dataclass; it does not know how the data will be rendered. The display layer receives a dataclass and does not know where the data came from. This makes each layer independently testable and easy to extend — for example, adding a `--output json` flag requires only a new display module, with no changes to the analyzer.

---

## Development

```bash
git clone https://github.com/yourusername/reposcope
cd reposcope
pip install -e ".[dev]"

# Run the test suite
pytest

# Lint
ruff check src/ tests/

# Type check
mypy src/reposcope/
```

The CI pipeline runs on Python 3.10, 3.11, and 3.12. All three must pass before a PR is merged.

---

## Roadmap

- `--output json` for machine-readable reports and scripting
- Side-by-side comparison: `reposcope compare psf/requests encode/httpx`
- Hotspot file detection — which files have been changed most often
- Commit history sparkline for the past 12 weeks
- Local cache to avoid redundant API calls

---

## Contributing

Open an issue before starting work on a significant change. For small fixes, a PR is fine directly. Please make sure `pytest`, `ruff`, and `mypy` all pass before submitting.