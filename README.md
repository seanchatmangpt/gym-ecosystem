# gym-ecosystem

Composition root and reference corpus for receipted, reproducible simulation ecosystems.
Release: **26.9.30** (CalVer `YY.M.D`; single source of truth is `VERSION`, mirrored as `release` in
`ecosystem.lock.toml` and enforced by `scripts/verify-provenance.sh`).

The repository owns no package of its own: there is no `Cargo.toml`, `package.json`, `pyproject.toml`
or `mix.exs` at its root. What it owns is the lock (`ecosystem.lock.toml`), the submodule map
(`.gitmodules`), three shell/Python scripts under `scripts/`, a `Dockerfile`, three GitHub Actions
workflows under `.github/workflows/`, and the `vendor/` gitlinks. Everything executable lives in the
pinned submodules. `ecosystem.lock.toml` names the boundary in `[composition]`:
`consumer_boundary = "gym-ecosystem"`.

`gym-ecosystem` mirrors the `ggen-ecosystem` composition pattern: direct dependencies live under
`vendor/`, `.gitmodules` declares transport, `ecosystem.lock.toml` declares exact identity and role,
and CI proves every Gitlink and lock entry agree on the exact pull-request head.

## Architecture

The ecosystem separates discovery, planning, execution, manufacturing, and process intelligence:

```text
awesome-ai-gyms + owned reference gyms
              |
              v
         autofde-lab
        SELECT / PLAN
              |
              v
            gymact
   MATERIALIZE / OBSERVE / DO / VERIFY / RECEIPT
              |
              +--------------------+
              |                    |
              v                    v
        concrete gyms           beam4pm
        world physics       OCEL / process intelligence
              |
              v
        ggen-ecosystem
    deterministic manufacture
              |
              v
      downstream customer gym
```

The lock's `[simulation]` table states the episode equation the kernel runs:
`World x Roles x Policies x InformationPartitions x Authority x Parameters`, with
`default_authority = "SIMULATION_ONLY"` and `production_actuation = "BRCE_REQUIRED"`.

## Owned gym catalog

The lock contains every owner-visible repository whose name contains `gym`, excluding this
composition repository itself (`[composition] gym_catalog`). All 13 pinned repositories (the 10 gyms
below plus the 3 control-plane peers) are gitlinks (mode `160000`) under `vendor/`; roles below are
copied from `ecosystem.lock.toml`.

| Vendor | Role |
| --- | --- |
| `vendor/awesome-ai-gyms` | DfCM discovery and preservation registry for the wider environment frontier |
| `vendor/biblegym` | formation-domain reference gym |
| `vendor/chatgptgym` | ChatGPT/cloud-agent reference gym |
| `vendor/claudecodegym` | Claude Code reference gym |
| `vendor/fdegym` | Forward Deployed Engineering environments and benchmarks |
| `vendor/gymact` | canonical gym execution kernel and reference environment substrate |
| `vendor/lifegym` | life-domain planning and environment reference gym |
| `vendor/rrgym` | institutional and relational-reasoning reference gym |
| `vendor/SREGym` | SRE and operations environments, failure worlds and benchmarks |
| `vendor/ww3gym` | geopolitical/adversarial multi-party reference gym |

Control-plane peers remain directly pinned as well:

| Vendor | Role |
| --- | --- |
| `vendor/autofde-lab` | planners, policies, search, history-to-plan replay compilation and counterfactual experiment logic |
| `vendor/ggen-ecosystem` | deterministic manufacturer for downstream customer gyms |
| `vendor/beam4pm` | OCEL, process mining and process-intelligence feedback |

`gymact` is pinned twice in the lock (`[gymact]` and `[gyms.gymact]`) at the same sha; the
`[submodules]` table is what `scripts/verify-provenance.sh` reads.

## Downstream manufacture

Reference gyms are evidence and reusable knowledge, not customer forks. A downstream customer
supplies an admitted gym specification (`ggen.toml`, `ontology.ttl`, and admitted packs/templates;
see `[manufacturing] customer_inputs` in the lock), and the pinned `ggen-ecosystem` wrapper
manufactures the customer artifact:

```bash
vendor/ggen-ecosystem/bin/ggen-ecosystem manufacture path/to/customer-gym
```

The production function is:

```text
customer intent / constraints
          |
          v
       ontology O*
          |
          v
reference gym corpus + admitted packs
          |
          v
   ggen-ecosystem mu(O*)
          |
          v
independent downstream gym artifact
          |
          v
GymAct qualification / receipts / replay
```

Customer-specific gyms therefore become manufactured projections of admitted specifications. The
reference repos remain independently pinned provenance inputs; generated projections are not a
source-code ownership/editing surface (`[manufacturing] source_ownership_rule`).

## Bootstrap

```bash
git clone --recurse-submodules https://github.com/seanchatmangpt/gym-ecosystem.git
cd gym-ecosystem
./scripts/verify-provenance.sh
vendor/ggen-ecosystem/bin/ggen-ecosystem --help
```

The verifier checks `.gitmodules` bidirectionally against the lock, Gitlink mode (`160000`), exact
commit identities, the CalVer shape of `release` and its equality with `VERSION`, and, when
materialized, the checked-out commit for every direct vendor. It reads the index (`git ls-files -s`),
so run it from a real checkout. On success it prints `PROVENANCE_ALIVE release=... direct_submodules=13`.

## Scripts

| Script | Purpose |
| --- | --- |
| `scripts/verify-provenance.sh` | Prove `.gitmodules`, gitlinks and `ecosystem.lock.toml` agree on exact commits |
| `scripts/container-smoke.sh` | Assert `VERSION` == lock `release`, 13 non-empty vendor dirs, `ggen` on `PATH`, the manufacturer's `--help` mentions `manufacture`, and that `vendor/gymact/pyproject.toml`, `vendor/autofde-lab/pyproject.toml` and `vendor/beam4pm/mix.exs` exist |
| `scripts/crown-submodules.py` | Reconcile every direct gitlink to its remote default-branch head and rewrite the lock's shas (`--apply`); otherwise only emits the plan receipt |

`scripts/crown-submodules.py` is the reconciler behind the `Autonomic Crown` workflow. Its docstring
fixes the authority boundary: with `--apply` it may update only declared submodule gitlinks and
their identities in `ecosystem.lock.toml`, and it exits with `CROWN_BLOCKED` if anything under
`.github/workflows` changes.

## CI and container image

Three workflows live under `.github/workflows/`:

| Workflow | Trigger | What it proves |
| --- | --- | --- |
| `submodule-provenance.yml` (Submodule provenance) | pull request, push to `main` | Exact-head identity, `verify-provenance.sh` before and after `git submodule update --init`, and that `ggen-ecosystem --help` names `manufacture` |
| `autonomic-crown.yml` (Autonomic Crown) | hourly cron (`19 * * * *`), path-filtered push/PR, dispatch | Compiles and observes the crown plan without writes on PRs; on `main` runs `crown-submodules.py --apply` and commits only lock + gitlink paths |
| `gym-ecosystem-container.yml` (Gym Ecosystem Container) | push to `main`, path-filtered PR, 6-hourly cron, dispatch | Builds the `Dockerfile` on amd64 and arm64, signs with cosign, scans with Trivy, publishes `ghcr.io/seanchatmangpt/gym-ecosystem:{sha-,main,latest,release}` tags |

The `Dockerfile` is a thin layer over the manufacturer runtime: it builds `FROM ${GGEN_ECOSYSTEM_IMAGE}`,
which defaults to `ghcr.io/seanchatmangpt/ggen-ecosystem:latest` (CI passes `:sha-<ggen_ecosystem_commit>`
from the lock), copies `.gitmodules`, `ecosystem.lock.toml`, `README.md`, `VERSION`, `scripts/` and
`vendor/` into `/opt/gym-ecosystem`, and runs `scripts/container-smoke.sh` at build time. The image's
default command is that same smoke script, so `docker run ghcr.io/seanchatmangpt/gym-ecosystem:latest`
re-proves the corpus and prints `GYM_ECOSYSTEM_CONTAINER_ALIVE` on success. `.dockerignore` excludes
`.git`, `.github` and `artifacts`.

The recent history of `main` is almost entirely the reconciler's `chore(crown): reconcile gym ecosystem
heads`, which rewrites `ecosystem.lock.toml` (`base_main_sha`, `updated_at`, submodule shas) and the
gitlinks. `artifacts/autonomic-crown.json` is a committed crown-plan receipt (schema
`gym-autonomic-crown/v2`, `authority_boundary = "gitlinks+lock-only"`), last committed 2026-09-04; the
hourly workflow writes its receipts to the run's temp dir and uploads them as workflow artifacts, so this
file is a snapshot and `ecosystem.lock.toml` is the authoritative pin table.

## Tombstones

`TOMBSTONES/` records removals from the composition with evidence. The single entry,
`TOMBSTONES/gitgym-removal-20260903.md`, documents why `vendor/gitgym` was removed on 2026-09-03:
the pinned content was a Nuxt SaaS template rather than the git-lifecycle gym the lock claimed
(`REFUSED[ROLE_IDENTITY_MISMATCH] -> REMOVED_WITH_RECEIPT`). `gitgym` is therefore absent from the
catalog above.

## Repository status

| Field | Value |
| --- | --- |
| As-of commit | `2b708893` (`git -C /Users/sac/gym-ecosystem rev-parse --verify '2b708893720334b4e0f53519ddadfe94621c5501^{commit}'`) |
| Branch | `main` (remote https://github.com/seanchatmangpt/gym-ecosystem) |
| Primary language | YAML (GitHub Actions workflows), 578 lines; then Python 141, TOML 124, shell 115. Command: `git -C /Users/sac/gym-ecosystem ls-tree -r --name-only 2b708893 \| grep -E '\.yml$' \| while read -r f; do git show "2b708893:$f"; done \| wc -l` (same form per extension) |
| Active source lines | 853 (`*.yml` + `*.py` + `*.sh` + `Dockerfile`). Command: `git -C /Users/sac/gym-ecosystem ls-tree -r --name-only 2b708893 \| grep -E '\.(yml\|py\|sh)$'; echo Dockerfile` piped to `git show "2b708893:$f"` per file, then `wc -l` |
| Tree size | 27 entries: 14 regular files and 13 gitlinks (`git ls-tree -r 2b708893 \| awk '$1=="160000"' \| wc -l` gives 13) |
| Last commit date | 2026-12-06T10:32:00Z (`git -C /Users/sac/gym-ecosystem log -1 --format=%cI 2b708893720334b4e0f53519ddadfe94621c5501`) |
| README last changed | 2026-09-30 (`git -C /Users/sac/gym-ecosystem log -1 --format=%cI 2b708893720334b4e0f53519ddadfe94621c5501 -- README.md`) |
| Status | active |
| Status evidence | Tip commit `2b708893` is dated 2026-12-06, two days before this draft (2026-12-08), and the reconciler history shows repeated crown commits through November and December 2026 |
