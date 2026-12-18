# CLAUDE.md

Home Assistant custom integration for АТ «Миколаївобленерго» outage schedules
(`custom_components/mykolaiv_outages`), installed through HACS. Data comes only
from the operator's public JSON API at https://off.energy.mk.ua/api.

## Always use the home-assistant skill

Before writing or changing anything in this repository (integration code, tests,
the dashboard card, the blueprint, README examples), load the `home-assistant`
skill and check the relevant official documentation pages with its
`find_doc.py`. Home Assistant changes every month; this project already shipped
one bug (calendar description class) and one outdated README example (Telegram
`target`) that the current docs would have prevented. Read the skill's
`references/field-notes.md` sections for the area you touch.

## Layout

- `api.py`: HTTP client and address directory (`addr/...`), errors carry a `reason`.
- `schedule.py`: pure parsing of queues, the half-hour time series and active
  schedules; DST-aware timeline, outage periods and forecast. No HA imports.
- `coordinator.py`: one `DataUpdateCoordinator` shared by all entries
  (`config_entry=None`, reference counted via `async_acquire`/`async_release`),
  polling every 5 minutes plus a half-hour clock tick without network requests.
- Platforms: `binary_sensor.py` (live operator status, scheduled power),
  `sensor.py` (today/tomorrow, next outage, restoration, last update),
  `calendar.py`, `event.py` (schedule published/changed, first refresh is the
  baseline). Shared base class in `entity.py`; entity unique IDs use the entry ID
  so reconfiguring the queue keeps entities.
- `repairs.py`: repair issues (queue missing, house moved to another queue,
  with a fix flow) and the twice-daily house check for address-bound entries.
- `diagnostics.py`: config entry diagnostics; the address, house and title are
  redacted.
- `config_flow.py`: address lookup (branch → settlement → street → house) or
  manual queue; reconfigure; one entry per queue (unique ID = queue name).
- `frontend/mykolaiv-outages-card.js`: bundled Lovelace card, no build step.
  `card.py` serves it and adds it as a dashboard resource (storage mode; kept
  up to date with the version, removed with the last entry). Only in YAML mode
  does it fall back to `add_extra_js_url` (both builds): page scripts load
  independently of the dashboard, and the Android app then showed
  "Configuration error" intermittently.
- `blueprints/automation/mykolaiv_outages/notifications.yaml`: notifications
  blueprint; users import it from GitHub `main`, so changes reach them without a
  release (they must "Re-import blueprint").

## Rules

- Never infer data the operator did not publish: an unpublished day is
  `unknown`, an outage that reaches the end of the published horizon has an
  unknown end. `PROBABLY_OFF` and `POSSIBLE_OUTAGE` ("power possible") are not
  outages.
- Parse the schedule defensively: the operator adds new fields and slot types
  without notice (it added `POSSIBLE_OUTAGE` in Dec 2026, which the old strict
  parser rejected, taking the schedule offline for a day). A single bad schedule
  row or slot is skipped, and an unknown slot `type` is treated as a possible
  outage (the conservative choice — it never fires a false restoration and the
  live `power`/`emergency_power` statuses, which drive users' automations, come
  from a separate `live_off` flag, not the slot type). Everything skipped is
  logged via `_LOGGER.warning` so it can be mapped. Only the reference data
  (queues and the half-hour grid) still fails hard, because nothing can be
  placed without it.
- Keep entity keys, unique IDs and attribute names stable; they are used by
  users' automations, the card and the blueprint.
- Minimum Home Assistant is 2025.1 (`hacs.json`). Code must work on it and on
  the current release.
- Live statuses (`power`, `emergency_power`) need fresh data; schedule-based
  entities keep the last data while the site is down, until its last published
  day is over, and say so with `cached: true`. Dates are never shifted.
- Translations: every user-visible string goes into `strings.json`,
  `translations/en.json` and `translations/uk.json`.

## Checks

```sh
python3.12 -m venv .venv && .venv/bin/pip install -r requirements-ha-minimum.txt
.venv/bin/ruff format --check . && .venv/bin/ruff check . && .venv/bin/mypy
.venv/bin/python -m pytest -q --cov
node --check custom_components/mykolaiv_outages/frontend/mykolaiv-outages-card.js
```

Locally only the HA 2025.1 fixture runs (Python 3.12). CI
(`.github/workflows/validate.yml`) also runs HA 2026.10 on Python 3.14, hassfest
and the HACS action; a change is done only when CI is green. Card changes should
also be rendered in headless Chrome with a fake `hass` (see the skill's field
notes, section 4).

## Branches and testing on the user's Home Assistant

- `main` holds releases only; HACS users get tagged releases from it.
- `develop` is where work lands first. Commit and push changes there; CI runs on
  every push.

To let the user test a pushed `develop` build on their HA:

1. Install it with the HA MCP tool
   `ha_manage_hacs(action="download", repository_id="Fant0m771/ha_mykolaiv_outages", version="develop")`.
2. Ask before restarting HA: it is the user's live system.

The card URL carries the version and a hash of the card file, so a new card on
`develop` reaches browsers without a version bump.

The user switches builds on their dashboard «Світло та енергія», tab «Розробка».
- Its buttons run `script.mykolaiv_outages_install_develop` and
  `script.mykolaiv_outages_install_release`.
- Each one calls `update.install` on `update.mykolaivoblenergo_outages_update`
  and then restarts HA.
- The device's `sw_version` (the manifest version, `X.Y.Z.devN` on `develop`) is
  the reliable way to see what runs. HACS forgets a branch install after a restart
  and shows the last release again.

When the user approves, merge `develop` into `main` (fast-forward), then follow
Releases. HACS then offers the release, which replaces the develop install.

Fast path without pushing, for quick iterations: `scripts/deploy_local.sh` rsyncs
the working tree over SSH (`~/.ssh/config` host `ha`, key from 1Password).
- It stamps the manifest with `X.Y.Z.dev<timestamp>`.
- It runs `ha core check` and `ha core restart`.
- Use `--no-restart` for card-only edits.
- Ask before restarting.

## Releases

1. Bump `version` in `manifest.json` and `CARD_VERSION` in the card (the version
   also busts the card's browser cache).
2. Merge `develop` into `main`, push, wait for green CI.
3. Signed annotated tag `vX.Y.Z` on that commit with the English and Ukrainian
   notes as its message, keeping the `###` headings:
   `git tag -s -a vX.Y.Z --cleanup=verbatim -F notes.md`, then push the tag.
4. `.github/workflows/release.yml` runs Validate on the tag, checks that the tag
   is annotated, on `main` and matches `manifest.json` and `CARD_VERSION`, and
   publishes the GitHub release with the tag message as notes. HACS only offers
   releases, and renders the README from the release tag. For a tag pushed
   earlier, run the workflow by hand (*Run workflow*, input `tag`).

Commits are signed through the 1Password SSH agent; if signing fails, ask the
user to unlock 1Password rather than disabling signing.

## Communication

The user usually writes in Ukrainian; answer in the language they use.
