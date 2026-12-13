# CLAUDE.md

## What This Repo Is

A generated awesome list. `README.md` is rendered by `awesome.js` in [`jeffersongoncalves/jeffersongoncalves`](https://github.com/jeffersongoncalves/jeffersongoncalves) and pushed here by its `update-awesome.yml` workflow on every `plugins.json`/`awesome.js` change and daily at 06:00 UTC. Only `README.md` is overwritten; other files (like this one) are kept.

**Never edit `README.md` here** — fix the generator or the data in the profile repo instead. Metrics (version, downloads, stars, tests) come from `stats.jeffersongoncalves.dev.br/api/repos`; if that endpoint is down the workflow fails and nothing is pushed.

## Where the content comes from

- **Active projects:** in `plugins.json`, the `vscode` key. Columns are defined by the `vscode` entry of `LISTS` in `awesome.js`.
- **Archived projects:** the optional `archived` array of the `vscode` entry in `LISTS`, as `[title, repo, successor]`. They render in a "🗄️ Archived" table (project → replacement) and don't count toward the total.

## Archiving a project (manual step)

When a project from this list gets archived:

1. Remove it from `plugins.json`.
2. Add `[title, repo, successor]` to the `vscode` entry's `archived` array in `awesome.js` (create the array if it doesn't exist yet).
3. Commit + push the profile repo (`git pull` first — its CI commits to `master`); the workflow republishes this README.

Skipping step 2 makes the project disappear from this list without a trace (that is how awesome-php-cli and awesome-python-cli went blank after the Rust ports).
