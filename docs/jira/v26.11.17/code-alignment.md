# code-alignment — gym-ecosystem v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/gym-ecosystem`
- Branch at generation: chore/crown-submodule-sync-ggen
- HEAD: 9ab3ba5f0e897d5a8b14d61c6eb8bda359f0da80
- Tracked files: 37
- Tracked docs markdown: 11

## Build manifests (tracked at the commit above)
- `Dockerfile`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 5
- `.github`: 3
- `TOMBSTONES`: 1
- `artifacts`: 1
- `docs`: 11
- `scripts`: 3
- `vendor`: 13

## Prior doc waves
- `docs/jira/v26.9.17`
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/gym-ecosystem
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
