# Setup Rules

## Naming

- experiment root: `experiments/YYMMDD-experimentname`
- try folder: `NN-tryname`

## What belongs inside a try

- `AGENTS.md`
- `HYPOTHESIS.md`
- `REVIEW.md`
- `PROGRESS.md`
- local `.agents/skills/`
- raw or allowed context files only
- empty or fresh `tools/`
- empty or fresh `output/`

## What does not belong inside a try by default

- hidden benchmark targets
- benchmark diff reports
- exact target article numbers
- prior generated `X94` outputs
- stale candidate caches

## Good try design

Each try should test a distinct hypothesis, for example:

- role-first offer decomposition
- catalog normalization first
- manual audit first

Avoid creating multiple tries that differ only by wording.

## Experiment root files

Every experiment root should include:

- `GOAL.md`
- `RESEARCH.md`
- `PROGRESS.md`
- `.data/`

`GOAL.md` should capture:

- the problem being explored
- what the benchmark owner will judge later

Do not include try-specific hypotheses in experiment `GOAL.md`.

`RESEARCH.md` should capture:

- current research findings
- new methods worth testing
- possible context to add to future tries
- questions to ask the user
- missing inputs or files
- next research directions

`PROGRESS.md` should capture:

- date of last update
- current state per try such as `not started`, `in progress`, `completed`, `reviewed`
- what outputs exist so far
- brief benchmark-owner notes about readiness or issues

## Try control files

Every try should include:

- `HYPOTHESIS.md`
- `REVIEW.md`
- `PROGRESS.md`

These are orchestrator-owned files:

- `HYPOTHESIS.md`: explains what the current try is testing
- `REVIEW.md`: critical review of the try input/output after each run
- `PROGRESS.md`: current try status after each run and review

## Agent launch prompts

Keep launch prompts short and let the try-local `AGENTS.md` do the heavy lifting.

Recommended shape:

- `@folder Read the local AGENTS.md and implement this try from this folder only. Write all results under output/.`

## Research and staging

- clarify user intent before creating tries
- research before branching into tries
- if the user provides more files later, stage them in the experiment-local `.data/`
- reflect important new context and open questions in experiment `RESEARCH.md`

## Git

- every try should be its own git repository
- create a baseline setup commit for every try
- perform cleanup, reverts, and run-state commits inside the try repo
- git is orchestrator-managed; try agents should not change git state unless explicitly instructed
