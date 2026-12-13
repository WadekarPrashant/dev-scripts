# dev-scripts

A small collection of personal automation scripts that run on a schedule with
GitHub Actions, so they keep working when my laptop is off.

## What's here

| File | Purpose |
|---|---|
| `watch.py` | The main scheduled job. It reads public data from the GitHub API, filters it, and writes a short summary. |
| `latest.md` | The summary from the most recent run. |
| `seen.json` | State kept between runs, so the same item isn't reported twice. |
| `orgs.json` | Configuration: the list of sources the job reads from. |
| `setup-telegram.py` | One-time helper that sets up where notifications are sent. |
| `.github/workflows/` | The schedule and the steps each run performs. |

## How it runs

- GitHub Actions starts the job on a fixed schedule.
- Each run uses the token Actions provides, so no personal access token is stored in the repo.
- Notification credentials live in the repository's encrypted secrets, never in these files.
- The first run only records what already exists; after that, only new items are reported.
- Each run commits its updated state back to the repo, which is why the history has many small "update" commits.

## Running it locally

Requires Python 3.11 or newer and the GitHub CLI (`gh`), logged in.

```bash
export WATCH_STATE=local-seen.json
export WATCH_LATEST=local-latest.md
python watch.py
```

The two environment variables keep local runs from overwriting the state the scheduled job uses.

## Notes

- These are personal scripts, tuned to my own setup and not meant for reuse.
- Issues and pull requests aren't monitored.
- No warranty; use at your own risk.
