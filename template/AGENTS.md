# AGENTS.md — {{PROJECT}}

> Read this fully before doing anything. It is the map of this project.
> (CLAUDE.md just imports this file, so this is the single source of truth for every agent.)

## What this project is
{{ONE_PARAGRAPH: the scientific goal, the main pipeline, the key data. Fill this in.}}

## Start here — every session, before writing code
1. **Read the project state** (a `SessionStart` hook also injects this): **`WORKLOG.md`** (what recent sessions did) + recent `git log` + **`CONCLUSIONS.md`** (Established / Open / Retracted). **Don't redo finished work; never contradict an Established conclusion without re-deriving it.**
2. Read `experiments/INDEX.md` — what has already been tried and its outcome. **Do not re-run a completed experiment.**
3. Read the most recent ADRs in `docs/decisions/` — *why* the project is the way it is.
4. Before writing a utility, **grep `src/{{PKG}}/`** for an existing one. Reuse, don't regenerate.

## Finish every task by
Appending a dated entry to **`WORKLOG.md`** (what you did / why / result / what's next). End it with a plain block (`> Asking:` / `> Learned:` / `> Next:`, one short sentence each, no numbers/tool names/IDs; `Your call:` if it waits on the user); the `/lab` pane shows it. A `Stop` hook blocks finishing if you changed real files without logging. Update `CONCLUSIONS.md` too if a conclusion changed.

## Setup & commands
- Environment: `conda activate {{ENV}}`  (defined in `environment.yml`)
- Install package (once): `pip install -e .`
- Run an experiment locally: `just run <exp-id>`
- Submit an experiment to SLURM: `just submit <exp-id>`
- Start a new experiment: use the `/new-experiment` skill (scaffolds the folder + manifest + index row)
- Rebuild the experiments index: `just index`
- Tests: `pytest -x`

## Directory contract — READ / WRITE / NEVER
- `data/raw/`        — **READ ONLY.** Original inputs. Never modify, overwrite, or delete. (A hook blocks this.)
- `data/processed/`  — Derived data. Regenerable; safe to overwrite.
- `src/{{PKG}}/`      — Reusable, importable, tested library code. **Add new utilities HERE**, not in scripts.
- `experiments/`     — One folder per run: `exp-NNNN_slug/`. **All new run code + ALL its outputs go inside its own folder** (figures, notebooks, metrics, logs, SLURM .err/.out). Never scatter outputs elsewhere.
- `deliverables/`    — Derived artifacts built FROM experiments (talks, manuscripts, reports): `deliverables/<slug>/`, each with a README naming the experiments it draws on. NOT a run (no hypothesis/metrics).
- `docs/decisions/`  — Architecture Decision Records (ADRs), numbered and immutable.
- **NEVER write scripts or outputs to the repo root, or create a new top-level directory.** Everything substantial has a declared home above. (A hook blocks stray root files + undeclared top-level dirs; `just check` is the commit-time backstop.)

## What goes where (the rule that keeps this clean)
- Logic you compute with (any transform, stat, plot helper) → a **pure function** in `src/{{PKG}}/` (same inputs → same output, no hidden state), imported everywhere. **Never re-implement it in an experiment.** `just check` fails a commit if a def/class is duplicated across experiments or shadows a `src/` name.
- Use a **class only when an object owns state that outlives one call** (a fitted model, a config, a loader) — never to hold analysis math.
- A specific run/analysis      → `experiments/exp-NNNN_slug/run.py` that *imports* `src/{{PKG}}/` and writes only into its own folder.
- A derived artifact (talk, paper) → `deliverables/<slug>/` with a README pointing back to its source experiments.
- A notebook (look, explain, explore) → `experiments/exp-NNNN_slug/notebooks/NN_<desc>.ipynb`, inside the experiment it belongs to. A quick look with no experiment yet → start one (`/new-experiment`).
- A decision that shapes the project → a new ADR.

## Experiment provenance (automatic)
Every experiment folder is self-describing. `/new-experiment` and `src/{{PKG}}/provenance.py` write a `manifest.json` capturing: git commit (+ dirty diff), conda env, seed, input/output hashes, host, and SLURM job id. Metrics go to a local MLflow store (`mlruns/`) via `src/{{PKG}}/tracking.py`. When you finish a run, update its row in `experiments/INDEX.md`.

## Conventions
- **RAM-monitor every job (hook-enforced).** Run python/R/`just run` as `bash ~/.claude/hooks/memwatch.sh <cmd>` (kills at `MEMWATCH_CAP_GB`, default 70% of RAM, or system free < 1 GB). Write memory-light code (no full AnnData copies; `del` + `gc` per loop). Report the `peak_rss` line.
- No hardcoded params: every experiment reads a `config.yaml` (see `src/{{PKG}}/config.py`); the resolved config is saved into the run folder.
- Ask before: adding a dependency, changing `data/raw/`, or deleting anything in `experiments/`.
- Finished a run, or made a project-shaping choice? Leave a trace (INDEX.md row / new ADR) so the next session isn't blind.

<!-- Maintainer note (stripped from agent context, costs no tokens):
     Keep this file under ~200 lines. For each line ask "would removing it cause a mistake?" If not, cut it. -->
