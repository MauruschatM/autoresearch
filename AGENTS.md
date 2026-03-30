# AGENTS

This workspace is the benchmark owner for `X83 -> X94` experiment design and review.

When you are asked to create or revise experiments in this workspace:

- first read `.agents/skills/experiment-setup/SKILL.md`
- use the layout `experiments/YYMMDD-experimentname/NN-tryname`
- before creating tries, clarify the user's intent, success criteria, and boundary conditions
- give every experiment root its own `GOAL.md`, `RESEARCH.md`, and `PROGRESS.md`
- use `<experiment>/.data/` as the staging area for user-provided files, delayed inputs, and extra context gathered during orchestration
- keep hidden benchmark data outside the try folders unless the user explicitly asks for a reference-based experiment
- prefer a small number of clearly different tries over many cosmetic variants
- each try should be a clean Codex workspace with its own `AGENTS.md` and local `.agents/skills/`
- each try should use `HYPOTHESIS.md`, `REVIEW.md`, and `PROGRESS.md` instead of a try-level `README.md`
- each try should get its own git repository so the orchestrator can manage setup commits, run snapshots, review follow-ups, and cleanup safely
- the orchestrator agent manages each try's git repository; try agents should not commit, revert, or clean git state unless explicitly instructed
- treat experiment `GOAL.md`, `RESEARCH.md`, and `PROGRESS.md`, plus try `HYPOTHESIS.md`, `REVIEW.md`, and `PROGRESS.md`, as orchestrator-owned control files
- after creating `GOAL.md`, research the topic, gather context, ask concise follow-up questions when needed, and maintain `RESEARCH.md` as a living document
- only after research should you create 2-5 tries and give the user simple agent-start prompts
- wait for the user's confirmation of the first run before switching into review/progress iteration mode
- avoid prompt-driven startup files when `AGENTS.md` and local skills can carry the setup

Benchmark-owned artifacts such as hidden target `X94` files, exact target mappings, old generated outputs, and review conclusions should not be copied into new tries by default.
