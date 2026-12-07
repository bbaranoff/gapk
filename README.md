# gapk

The voice on the host, with the sound configuration (osmo-gapk +hr).

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: osmo-gapk +hr.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/gapk`), `make deb`, the PPA.

## Files (11)

| file | from osmo-operator |
|---|---|
| `configs/asound.conf` | same path |
| `lib/audio.sh` | same path |
| `operateur/run_modules/25-audio.sh` | same path |
| `patches/gapk-pq-alsa-output-probe.patch` | same path |
| `scripts/audio-chain.sh` | same path |
| `scripts/audio-diag.sh` | same path |
| `scripts/gapk-start.sh` | same path |
| `scripts/pulse-gsm-setup.sh` | same path |
| `scripts/voix-forks.sh` | same path |
| `scripts/wslg-audio-bridge.sh` | same path |
| `tools/osmo-hr-transcodeur.py` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
