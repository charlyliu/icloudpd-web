# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Web UI wrapper around [icloudpd](https://github.com/icloud-photos-downloader/icloud_photos_downloader). FastAPI backend (Python 3.12, `uv`) in `src/icloudpd_web/`, React + Vite + Chakra UI frontend in `web/`. The production wheel bundles the built frontend (`src/icloudpd_web/web_dist`, git-ignored) and serves API and UI on one port.

## Commands

```bash
uv sync --dev                 # backend deps
make dev-backend              # server on :8000, data in ./.dev-data
make install-web && make dev-web   # Vite on :5173, proxies to :8000

make test-backend             # uv run pytest -q (enforces --cov-fail-under=90)
uv run pytest tests/runner/test_run.py::test_name --no-cov   # single test; --no-cov skips the coverage gate
make test-frontend            # vitest
cd web && npm run lint && npm run type-check && npm run format

uv run ruff check --fix . && uv run ruff format .
make build                    # build web into web_dist, then uv build
make check-upstream           # checks flags against the real installed icloudpd binary (manual, never in CI)
scripts/release.sh prepare|publish   # CalVer release; bumps pyproject.toml, __init__.py, web/package.json
```

Pre-commit runs ruff, ruff-format, eslint and tsc.

Running the server needs `ICLOUDPD_WEB_PASSWORD_HASH` (from `icloudpd-web init-password <pw>`) and `ICLOUDPD_WEB_SESSION_SECRET`.

## Architecture

- **Wiring:** `app.py:create_app` builds every component (PolicyStore, SecretStore, SettingsStore, MfaRegistry, Runner, Scheduler, AppriseNotifier, AwsSync) and puts them on `app.state`. Routers in `api/` read them from there. Cross-component reactions such as notifications, AWS sync after a run, and disabling a schedule after 3 consecutive wrong-password failures happen in the `_on_run_event` / `_handle_run_completed` callbacks there. The icloudpd command is injected through `icloudpd_argv`, which is how tests swap in the fake binary.
- **Data dir** (`~/.icloudpd-web/` or `--data-dir`): `policies/*.toml` (one per policy, atomic writes), `secrets/*.password` (0600, never returned to clients), `runs/{policy}/{run_id}.log`, `mfa/`, `settings.toml`.
- **Runner** (`runner/`): icloudpd always runs as a **subprocess** and is never imported. `config_builder.build_argv` maps a Policy to CLI flags. `run.Run` owns one subprocess and parses its output with regexes for progress, the 2FA/2SA prompt, a rejected MFA code, a bad password, and the wrong domain (iCloud.com.cn). These regexes match the exact text of the pinned icloudpd version, so check them whenever the `icloudpd==` pin in pyproject changes. `Runner` allows only one run per Apple ID at a time, because runs share cookie files. It also caches shared-library discovery and prunes old logs.
- **MFA:** icloudpd's MFA provider mechanism plus a file-backed callback in `runner/mfa.py`. The UI receives the code through `api/mfa.py`.
- **Scheduler:** an asyncio loop that ticks once per second and is started in the app lifespan. Each policy has its own cron expression, and a fire is skipped if that policy is already running.
- **Streaming:** REST for mutations; SSE (`api/streams.py`) for live logs and progress. The frontend consumes it in `web/src/api/sse.ts` and `hooks/useRunEvents.ts`.
- **Auth:** single-user password (scrypt hash from env) with an itsdangerous cookie session.
- **Errors:** `errors.py:install_handlers` defines the API error shape, and `tests/api/test_error_contract.py` pins it.
- **Frontend:** TanStack Query hooks (`web/src/hooks`) over typed API clients (`web/src/api`), zustand stores for run and toast state. `lib/policyMapping.ts` converts between the API Policy shape and the form shape.

## Testing

- Tests never call the real icloudpd. `tests/fixtures/fake_icloudpd.py` imitates its console output (prompts, banners, exit codes) and parses flags with argparse, so a flag name that drifts from the real CLI fails the test. Set its behavior with `FAKE_ICLOUDPD_MODE` (`success`, `fail`, `slow`, `mfa`, `mfa_reject`, `mfa_2sa`, `bad_password`, `wrong_domain`, `filter_demo`). If you add or rename a flag in `config_builder`, update the fake binary and the flag list in `scripts/check_upstream.py` too.
- API tests use the `app_factory` and `client` fixtures plus the helpers in `tests/api/conftest.py` (`make_policy_body`, `set_policy_password`, `parse_sse`, `wait_until_idle`).
- pytest uses `asyncio_mode = "auto"`.

Design specs and plans are in `docs/superpowers/`, and manual QA steps are in `docs/MANUAL_TESTING.md`. Docker and ZimaOS notes are in `README.docker.md`.
