# Changelog

Versions are `MAJOR.MINOR.PATCH`, and each release tag matches the version in `manifest.json` with a leading `v`. The format follows [conformIT's changelog standard](https://github.com/almadon/conformIT/blob/main/docs/changelog-and-versioning.md).

This file starts where this repository does, at [HSTEP's initial commit](https://github.com/tmeuze/ha-letpot/commit/1522a60) of the custom component. The sections for 1.2.0 to 1.2.2 were reconstructed from the git history and the published releases.

## Unreleased

- **Docs**: Rebuilt this changelog with a type, a commit link and a reason for each entry, so a reader can check what changed and why. ([`a0feccc`](https://github.com/tmeuze/ha-letpot/commit/a0feccc))

## [1.2.2] - 2026-11-26 (reconstructed from git history)

- **Changed**: The two communication error messages now say what to try next, so an error doesn't leave you stuck. ([`2abf908`](https://github.com/tmeuze/ha-letpot/commit/2abf908))
- **Added**: A Dependabot config with a 7 day cooldown (14 for major versions), so new library releases aren't picked up the day they appear. It watches `requirements-dev.txt`, because Dependabot can't read the pin in `manifest.json`. ([`2abf908`](https://github.com/tmeuze/ha-letpot/commit/2abf908))
- **Docs**: Put the README in conformIT's standard order with an overview diagram, recorded two more decisions, and updated `docs/STATE.md`, which still said there were no releases. ([`2abf908`](https://github.com/tmeuze/ha-letpot/commit/2abf908), [`50f2683`](https://github.com/tmeuze/ha-letpot/commit/50f2683))

## [1.2.1] - 2026-11-24 (reconstructed from git history)

- **Changed**: Renamed the "Watering ends" sensor to "Watering ends at". The reason was not recorded. ([`9a4a0e5`](https://github.com/tmeuze/ha-letpot/commit/9a4a0e5))
- **Docs**: Rewrote the README and added the changelog, state, decisions and credits documents, to follow the conformIT documentation standard. ([`9a4a0e5`](https://github.com/tmeuze/ha-letpot/commit/9a4a0e5), [`70b639e`](https://github.com/tmeuze/ha-letpot/commit/70b639e))

## [1.2.0] - 2026-11-24 (reconstructed from git history)

This was the first release from this repository. It includes the work that was numbered 1.1.0 in `manifest.json` but never released under that number.

- **Added**: Dry-run protection for watering systems, so the pump doesn't run on an empty tank. A start is refused while the device reports low water, a running pump is stopped, and a config switch turns the protection off. It has not been tried on hardware. ([`9a8cacb`](https://github.com/tmeuze/ha-letpot/commit/9a8cacb))
- **Changed**: The Low water sensor is now enabled by default for watering systems. The reason was not recorded. ([`9a8cacb`](https://github.com/tmeuze/ha-letpot/commit/9a8cacb))
- **Added**: HSTEP's tool for reading or restoring a DI-3's stored manual duration, to recover devices affected by the encoding bug below. ([`9a8cacb`](https://github.com/tmeuze/ha-letpot/commit/9a8cacb))
- **Added**: A cycle watering switch, duration, frequency and interval numbers, a cycle mode select, and timestamp and last-reason sensors, so these settings can be seen and changed from Home Assistant. ([`27f4be3`](https://github.com/tmeuze/ha-letpot/commit/27f4be3))
- **Changed**: Moved the files into `custom_components/letpot/` and added `hacs.json` and translations, so HACS can install the integration. ([`27f4be3`](https://github.com/tmeuze/ha-letpot/commit/27f4be3))
- **Fixed**: `switch.py` used `Callable` and `Coroutine` without importing them. ([`27f4be3`](https://github.com/tmeuze/ha-letpot/commit/27f4be3))
- **Fixed**: Removed an override of the library's write encoder that came from the earlier community component. It put the duration before the cycle flag, which corrupted the stored manual duration on a DI-3. Tests now guard the byte layout. ([`c1784a9`](https://github.com/tmeuze/ha-letpot/commit/c1784a9))
