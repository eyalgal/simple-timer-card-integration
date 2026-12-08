# AGENTS.md

Instructions for AI coding agents working on this repository. For writing
automations that use the integration, see [llms.txt](llms.txt).

## What this is

A Home Assistant custom integration, domain `simple_timer_card`. It is the
optional backend of the
[Simple Timer Card](https://github.com/eyalgal/simple-timer-card) and is
installed through Marketplace (fka HACS). It is a single config entry with one
entity, `sensor.simple_timer_card_timers`, that holds a list of timers modelled
on Home Assistant's `timer_list`.

## Layout

All the code is in `custom_components/simple_timer_card/`:

| File | What it does |
| ---- | ------------ |
| `__init__.py` | Setup, options and the websocket API |
| `timers.py` | `TimerItem` and `TimerList`: state, storage, events, late actions after a restart, and what dashboards may see (`_public_action`) |
| `actions.py` | Building, checking and running end-of-timer actions as the right user |
| `announce.py` | `simple_timer_card.announce` |
| `voice.py` | Showing delayed Assist commands as timers |
| `websocket.py` | `simple_timer_card/item/subscribe` and `/item/list`, used by the card |
| `sensor.py` | The entity, its attributes and its actions |
| `config_flow.py` | Setup and options |
| `const.py` | Constants and limits |
| `services.yaml` | Action fields |

Translations live in `tools/companion_translations.py`. Tests are in `tests/`
and use pytest with `pytest-homeassistant-custom-component`.

## Commands

```sh
pip install -r requirements_test.txt
pytest -q
python3 tools/companion_translations.py   # after changing any string
```

## Rules

- **Strings:** never edit `strings.json` or `translations/*.json` by hand.
  Change `tools/companion_translations.py` and regenerate. Every language must
  have every key, and the languages match the card's ten.
- **Minimum Home Assistant version:** 2025.6, set in `hacs.json`. CI runs the
  tests on the current version and on 2025.6. Don't use newer Home Assistant
  APIs without a fallback, and keep the two in step if the minimum changes.
- **Contract with the card:** the card finds the integration by the sensor's
  `simple_timer_card_api` attribute (`API_VERSION`). It relies on the
  websocket messages (`timers` snapshots and `change` events) and on the
  action names and fields. Changing any of them can break released cards, so
  keep it backward compatible or raise `API_VERSION` and update the card too.
- **Security:**
  - Actions are stored as given, checked when the timer is created, and run
    as the user who created the timer; see `_async_run_as` for the rule when
    someone else finishes it.
  - Dashboards only see an action's target and short settings
    (`_public_action`), never messages, codes or templates.
  - Keep the limits in `const.py` (number of timers, metadata size, duration).
  - Add tests in `tests/test_security.py` for anything that touches this.
- **Events:** event names follow `TimerEventType` and match Home Assistant's
  timer lists. Add new ones there and to the README.
- **Docs:** update README.md for new actions, fields, events or options, and
  the card's CONFIGURATION.md when the card side changes. Call HACS
  "Marketplace (fka HACS)".

## Releases

1. Bump `version` in `manifest.json`.
2. Tag `vX.Y.Z` with the same version. The release workflow refuses a tag
   that doesn't match the manifest.
3. Publishing the release attaches `simple_timer_card.zip`, which Marketplace
   installs.
4. Hassfest, Marketplace validation and both test jobs must pass on `main`.

Release notes describe the release as final, with no install steps.
