# Ledger

Append-only record of company events, each observed from the system where it happened.

## events.jsonl
- One JSON event per line, schema `coeternal.ledger.event/v0`
- `event_sha256` is sha256 over canonical JSON (sorted keys, compact separators) of every other field
- `prev_event_sha256` links each event to the one before; `python watch/verify.py` checks the chain
- `source` and `source_id` name the system and its own ID for the event (transaction hash, `tx:logIndex`)

## Sources
- Base (`watch/base.py`, every 10 minutes via `.github/workflows/watch-base.yml`)
  - native ETH movements and outgoing transactions of watched accounts
  - USDC transfers to or from watched accounts
  - every log of watched contracts
  - watched addresses are in `watch/config.json`; scan position in `state/base.json`
  - waits 10 blocks before recording

## Health and status
- `watch/health.py`, every 10 minutes via `.github/workflows/health.yml`, asks each office in `watch/health.json` for `/health`
  - down only after three failed attempts 20 s apart
  - while an office is down, one issue stays open: label `down`, title `Down: <office>`; it closes itself, with the outage length, when the office answers again
  - watch this repo (issues) to be notified
- the status page, `docs/index.html` on GitHub Pages, reads those issues and the last check's time; it says so when the check itself looks stale
