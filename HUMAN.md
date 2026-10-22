# world-model - what changes for you

world-model gives your agent a structured, queryable map of a codebase: how it works, why it breaks, what the team intends, what could fail at scale, and how to run it.

## What it does to the agent

It adds six tools. `wm_query` routes a question to the right files by keyword, `wm_read` reads a section, `wm_search` searches all layers, `wm_health` reports staleness and gaps, `wm_scaffold` creates a new world model, and `wm_index` regenerates INDEX files. The agent can answer system questions from the model instead of guessing from local code.

## When to use it

On a codebase big enough that the agent needs context beyond the files in front of it. The README lays out a four-week build: state, then causal, then intent, then routing and evals. A thin world model gives thin answers.

## Reserved for human judgment

What goes in the model, and whether it's still true. The agent reads it as fact, so a stale entry misleads quietly. Run `wm_health` and review what it flags.

## What it reads, writes and sends

- Reads the world model at `WM_REPO_DIR`, or the path in `~/.config/world-model/active.env`.
- `wm_scaffold` writes a new directory with `MANIFEST.yaml`, `AGENTS.md` and layer folders. `wm_index` rewrites INDEX files.
- Network use: none seen in the server source; not stated in the README.

## Cost

About 1,200 tokens of context (`token_cost` in bpm.json).

## Check it's working

Ask a system question and look for a `wm_query` call that names the files it routed to. Then run `wm_health`.

## Turn it off

`bpm remove world-model`. Your world model files stay where they are. world-model-learner depends on this package.
