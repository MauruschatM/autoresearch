---
name: experiment-setup
description: Use when creating, restructuring, or reviewing X83-to-X94 agent experiments in this workspace, especially to design clean try folders, write AGENTS.md files, create local skills, and keep hidden benchmark data out of the agent context.
---

# Experiment Setup

Use this skill when the task is to create or refactor experiment folders in this workspace.

The orchestrator owns the experiment control files and updates them after runs.

Read `references/setup-rules.md` before changing the experiment structure.

## Workflow

1. Clarify the user's intent, success criteria, and constraints before creating tries.
2. Keep benchmark ownership outside the try folders.
3. Create or refactor experiments under `experiments/YYMMDD-experimentname/NN-tryname`.
4. At experiment root, maintain:
   - `GOAL.md`
   - `RESEARCH.md`
   - `PROGRESS.md`
5. Use the experiment-local `.data/` directory as the staging area for requested files, added context, and delayed user inputs.
6. Research the topic before creating tries:
   - inspect local source material
   - ask concise follow-up questions when needed
   - request additional files or examples when they would materially improve the experiment
   - maintain `RESEARCH.md` as a living document of methods, context ideas, open questions, and next directions
7. Only after research, create 2-5 materially different tries.
8. Make each try a self-contained Codex workspace:
   - `AGENTS.md`
   - `HYPOTHESIS.md`
   - `REVIEW.md`
   - `PROGRESS.md`
   - local `.agents/skills/`
   - `input/`, `datanorm/`, `docs/`, `tools/`, `output/`
9. Convert startup prompts and loose context docs into `AGENTS.md` plus one or two local skills.
10. Give each try a genuinely different hypothesis, not just wording changes.
11. Initialize each try as its own git repository and create a clean baseline commit for the setup.
12. Give the user simple prompts to start each agent in its try.
13. Wait for user confirmation of the first run before switching into review/progress mode.
14. After each run, update the try's `REVIEW.md` and `PROGRESS.md`, then update experiment `PROGRESS.md`.
15. Use each try's git repo for checkpoints, cleanup, reversions, and next-run preparation.
16. Run a leak check before finishing.

## Agent Start Prompt Shape

Prefer short prompts that rely on the try-local `AGENTS.md`.

Example shape:

`@folder Read the local AGENTS.md and implement this try from this folder only. Write all results under output/.`

## Experiment Root Files

- `GOAL.md` explains the experiment-wide objective only.
- `RESEARCH.md` is the living research log for methods, context ideas, missing inputs, and questions for the user.
- `PROGRESS.md` tracks where each try stands, whether it has been run, and what artifacts exist so far.

Do not put try-specific hypotheses into experiment `GOAL.md`. Those belong in each try's `HYPOTHESIS.md`.

## Try Control Files

- `HYPOTHESIS.md`: the current try's test explanation, created by the orchestrator
- `REVIEW.md`: the orchestrator's critical review of the try input/output after each run
- `PROGRESS.md`: the orchestrator's current status for the try after each run and review

## Git Management

Each try should be its own git repository.

The orchestrator should:

- initialize the repo during setup
- create a baseline setup commit
- use commits to mark important run and review states
- use git cleanup or reverts only inside the try repo, not in the benchmark-owner workspace root
- keep git ownership at the orchestrator level; try agents should normally not commit, revert, reset, or clean git state

## User Interaction

Ask the user for more context when it would materially improve the experiment, for example:

- extra source files
- example outputs
- importer constraints
- product-family rules
- accessory or alternative policies

If those files arrive later, stage them under the experiment's `.data/` first and reference them from `RESEARCH.md`.

## Leak Check

Reject the setup if a try folder contains hidden benchmark material such as:

- target `X94` files
- exact target article mappings
- old generated reviews or match caches
- benchmark conclusions that tell the agent the answer

Use `find` or `rg` to check for those artifacts explicitly.

## Quality Bar

Reject shallow experiment setups.

An acceptable experiment has:

- a clear hypothesis split across tries
- a meaningful research phase before try creation
- clean try-local startup instructions
- explicit experiment-level status tracking
- a living experiment `RESEARCH.md`
- explicit try-level hypothesis, review, and progress tracking
- isolated git history per try
- no benchmark answer leakage
