# rhino11 Personal Repos -- Agent Guidance

Deploy this file to the `rhino11/.github` repository as `CLAUDE.md`.

## Pipeline Philosophy

- A failing pipeline always takes precedence over local work in progress.
- Every push that triggers a workflow shall be followed by `gh run watch`.
- Never use `--no-verify` to bypass pre-commit hooks or push checks.
- If a pipeline breaks, stop all other work and fix it first.

## CI/CD Standards

- All workflows must have `timeout-minutes` on every job.
- All workflows must use `concurrency` control.
- No secrets, tokens, or credentials in source code.
- Workflow run artifacts must have `retention-days` set.

## Account Health

This account was flagged by GitHub's automated abuse detection on 2026-03-28. Run the health check before starting work if anything seems off:

```bash
/path/to/rtmx-ai/ops/scripts/phase-1/gh-health-check.sh status
```

## Text Only

Use only text in all output. Emojis are not allowed.
