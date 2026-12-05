# env-state

Stan srodowisk symulacji (zapis wylacznie przez GitHub App platformy):

- `test|uat|prod/<komponent>.json` - aktualnie "wdrozona" wersja (version, sha, digest, release, deployedAt, deployedBy, run, migrations, flags)
- `history/<env>/<komponent>.jsonl` - kazde wdrozenie / rollback / auto-rollback (append-only)
