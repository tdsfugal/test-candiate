# test-candidate

Notional sample candidate for [rezoomme](../rezoomme). It is for UI layout and tests.

## Use

In `rezoomme/.env`:

```
CANDIDATE_DATA_DIR=../test-candidate
```

Then run `docker compose up -d` in rezoomme. The dashboard writes changes to the files here.

## Layout

- `candidate.env` — `CANDIDATE_NAME` and `TIMEZONE`.
- `accomplishments/`, `jobs/`, `companies/`, `requisitions/` — one JSON file per record. rezoomme's `CLAUDE.md` defines the formats.

