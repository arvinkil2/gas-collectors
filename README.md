# gas-collectors

Off-VM collectors for the European gas storage program. They fetch
recent data from the sources and write the raw files into the
Backblaze B2 vault. The VM that builds the gas pages no longer
collects anything itself. It only reads the vault, because its own
outbound network drops requests to these sources for hours at a
time, while a GitHub Actions runner reaches them normally.

Only tails are collected here. The full history backfill already
sits in the vault, banked by the collectors on the VM. Each script
refetches a recent span on every run, wide enough to catch the
revisions the sources publish after first release.

## What runs

One workflow, .github/workflows/collect.yml, with three jobs. It
triggers on schedule and on manual dispatch only, never on pull
requests, so no untrusted code can run with the secrets.

The gie job runs at 18:45 and 23:15 UTC, after GIE publishes at
19:30 and 23:00 CET. It runs scripts/gie_tail.py twice, once as
agsi for underground storage and once as alsi for LNG. Each run
fetches the last 42 days for every reporting entity in windows of
at most 30 days, at 1.2 second pacing, because GIE allows about 60
requests a minute per key and address, shared across both
platforms.

The entsog job runs every six hours. scripts/entsog_recent.py pulls
the current calendar month and the two before it for every zone
aggregate key of the five hub countries and of the UK, with the
indicators Physical Flow, Nomination/Renomination and Allocation.

The natgas job runs every six hours. scripts/natgas_recent.py pulls
the National Gas windows overlapping the last 45 days for Great
Britain, all 20 catalogue items, in calendar month windows.

## The vault layout

Everything lands in the B2 bucket kilambi-research, under the same
keys the VM vaulting script uses for the local bank. A vault key is
gas-storage/raw/ followed by the file's path inside the local raw
tree:

- gas-storage/raw/agsi/<entity>/<from>_<to>.json
- gas-storage/raw/alsi/<entity>/<from>_<to>.json
- gas-storage/raw/entsog/flows/<country>/<key>/<from>_<to>.json
- gas-storage/raw/natgas/GB/<from>_<to>.json

Every object carries the SHA-256 of its exact bytes as object
metadata, and each upload is verified by a HEAD request after it
lands, the same discipline as the VM vaulting script.

Each run also writes a receipt at
gas-storage/offvm-runs/<platform>/<UTC date>.json, naming the
platform, the run times, every file written with its size and
SHA-256, and every failure. The receipt is the evidence line for
the run. A later run on the same UTC date replaces that day's
receipt.

## Secrets

Set in this repository's Actions secrets, never in code:

- GIE_KEY: the GIE API key. One key covers AGSI+ and ALSI. Only
  the gie job receives it.
- B2_KEY_ID and B2_APP_KEY: a Backblaze application key scoped to
  the kilambi-research bucket, read and write.

ENTSOG and National Gas need no key.

## The VM side

The VM reads the vault with
~/workspace/gas-storage/sync_from_vault.py, which downloads any
vault file that is missing locally or whose local SHA-256 differs
from the hash stored on the vault object, into the matching path
under ~/workspace/gas-storage/data/raw/. The site refresh then
computes from the local bank exactly as before.
