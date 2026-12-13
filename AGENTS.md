# AGENTS.md: ha-controlbyweb-webrelay

This project follows agentic SDLC v3.0 (`ajguerre1/agentic-sdlc`, `AGENTIC_SDLC.md`). That guide decides anything this file doesn't cover. Where this file is more specific, this file wins.

## Project

- **What it is:** a Home Assistant custom integration for the ControlByWeb WebRelay-Quad (X-WR-4R3-I and X-WR-4R3-E) over Modbus TCP, installed through HACS. Domain `controlbyweb`, package `custom_components/controlbyweb/`. What users see is in `README.md`.
- **Stack:** Python 3.14; Home Assistant 2026.9.0 or later; ruff; pytest with `pytest-homeassistant-custom-component`; hassfest and the HACS action in CI.
- **Modules:** E (releases, `docs/agentic-sdlc/RELEASES.md`) and P (public repo).
- **Live systems:** the WebRelay-Quad boards, over Modbus TCP on the LAN. Once installed, the integration switches relays that drive door releases and gate triggers. Agents may read relay state; a read takes one of the board's two Modbus connections (see Project notes). A pulse or switch needs Alvaro's go (see Never). Tests use `modbus_connection`'s mock and the fakes in `tests/conftest.py`.

## Checks (run before every PR; CI's `gate` runs the same)

```text
pip install ruff pytest pytest-asyncio "modbus-connection[tmodbus]==4.10.0"
python -P -m pytest -c pyproject.toml --import-mode=importlib -p no:cacheprovider tests/test_no_site_data.py -q -rs
ruff check .
ruff format --check .
pytest tests/ --ignore=tests/ha
diff custom_components/controlbyweb/strings.json custom_components/controlbyweb/translations/en.json
```

The site-data guard runs first, in a process of its own, so no other file in the repo runs alongside it, and every file that process loads is in CODEOWNERS (guide §3). `-P` and `--import-mode=importlib` keep the repo root off `sys.path`, and `tests/conftest.py` appends the component directory rather than putting it first, so a new file in either can't load into the guard's process, and `-c pyproject.toml` keeps a new `pytest.ini`, `tox.ini` or `setup.cfg` from changing its options. CI runs it the same way before the full suite. `sh scripts/preflight.sh` runs all five, in this order, and fails on any of them. Run it before every push: it's the only place the site-data check has its denylist. `tests/test_no_site_data.py` reads its denylist from the gitignored `local/site-terms.txt`, which only Alvaro's main checkout has; from a worktree it finds the main checkout's through `git rev-parse --git-common-dir`. Without one, as in CI, the check skips and says the guard is INACTIVE, and preflight then fails instead of saying "safe to push".

`tests/ha/` imports Home Assistant, which can't be imported on Windows, so it runs in CI only (`pip install -r requirements-test.txt`, then `pytest tests/`). CI also checks that `strings.json` and `translations/en.json` are identical, and runs hassfest and HACS validation.

## Lanes

- **Critical** paths are the ones in `.github/CODEOWNERS`: GitHub waits for Alvaro's approval before merging.
- **Routine** is everything else: it merges when CI passes.
- **The agent rule.** Code that acts on a live system, moves money, handles credentials, deletes data or deploys goes under a critical path. Otherwise, add its path to CODEOWNERS in the same PR.

This project's critical paths:
- `webrelay/`, `coordinator.py`, `switch.py` and `button.py`: they write coils and pulse relays. New code that writes to the board goes there too.
- `entity.py` and `config_flow.py`: they set each relay's pulse length, which relay an option applies to, and the check that the board is a WebRelay-Quad before anything writes to it.
- `manifest.json` and `hacs.json`: they set the integration's dependencies, its version, and the Home Assistant version it needs.
- The guards: `.gitignore` (keeps `local/` and `captures/` out), `tests/test_no_site_data.py` and `scripts/preflight.sh`, which runs it, and `tests/__init__.py`, which the guard's process loads along with `tests/conftest.py`.

## Workflow (guide §4)

1. Use one branch and one Orca worktree per task.
2. Write the code and its tests, then run the checks above.
3. Open the PR, using Conventional Commits, with `Closes #n`, the lane and the check output.
4. Run one fix round: fix or answer every review thread, and resolve it. Anything for later becomes an issue labelled `follow-up`.
5. Run `gh pr merge --auto --squash`. If `main` moves on, run `gh pr update-branch`.
6. Clean up once the PR is merged or closed: the branch, the worktree and the scratch (guide §5).

## Never

- Merge by hand, approve a PR, or use admin bypass.
- Force-push, rewrite published history, or delete `main`, `state` or a tag.
- Create a release tag or deploy, except through the release gate with a code Alvaro has just given.
- Act on a live system (guide §7). Pulse or switch a relay only with Alvaro's go for that relay in that session, then put back what you found; reading relay state is allowed.
- Read, print or commit credentials.
- Get around a refusal. Say what was refused, and ask.

## Project notes

- **Public repo, no site data.** A relay is usually named after what it opens, so a captured transcript is site data even without credentials. No real addresses or relay labels in code, tests, docs, commit messages or issues. Tests use documentation addresses (`192.0.2.x`). Captures go in the gitignored `captures/` or `local/`. `tests/test_no_site_data.py` checks every tracked file, read as bytes, for each term in `local/site-terms.txt` (one per line, `#` for a comment), which Alvaro writes; agents never open, print or quote it, and a finding names the file and line only.
- **Never enable the board's control password.** The board turns Modbus off while one is set. It has no other credentials.
- **Two Modbus connections, and Home Assistant holds one.** A third is accepted and dropped at once, with no error. Close a probe connection as soon as you're done; a YAML `modbus:` hub for the same board takes the second slot.
- **Only the WebRelay-Quad.** Don't add another ControlByWeb model's register map without testing it on that hardware.
- **What the board can't say.** It answers no read except the relay states: no serial number or model, so a board is known by its address, and a new address makes a new device. Pulse length can't be read, so it's a per-relay option. A short pulse ends before the next poll; pulse confirmation covers that.
- **The transport isn't ours.** `modbus_connection` ships with Home Assistant's `modbus` integration from 2026.9.0, so `manifest.json` keeps `requirements: []`. `webrelay/` imports nothing from Home Assistant, which keeps its tests runnable on Windows.
- **Python 3.14, not lower.** `homeassistant==2026.9.0` needs 3.14.2. On 3.13, pip quietly resolved a much older Home Assistant, and the tests failed with an import error that looked like a bug here. `pytest-homeassistant-custom-component` is a floor so the weekly run meets new Home Assistant releases; `modbus-connection` and `pymodbus` match core's pins. The reasons are in `requirements-test.txt`.
- **The weekly run can stop.** GitHub turns off a public repo's scheduled workflows after 60 days without activity, as it did to the old `validate.yml` in November 2026. When `weekly.yml` shows as disabled, turn it back on with `gh workflow enable weekly.yml`.
- **Home Assistant access**, when a task needs it, goes through the machine-wide store, as Alvaro's global `CLAUDE.md` says.
