---
name: cornerstone-doc-preparation
description: This skill should be used when the user asks to "write a cornerstone doc", "create CORNERSTONE.md", "define project rules for the agent", "set up a new project's ground rules", or when starting a new project that has no `CORNERSTONE.md`. Covers drafting, the default development rules to ask about (docker sandbox, threading, AWS MFA, push policy, dependencies), and critic review.
---

# Cornerstone Doc Preparation

A cornerstone doc (`CORNERSTONE.md`) is a short explanation of what a project is and how to work on it. The agent re-reads it at the start of every new task in the repo, so it must be accurate, terse, and stable.

## What a cornerstone doc is

- **Max 5 pages.** Include only the most critical information; cut fluff.
- **Not a work log.** No status updates, progress notes, or TODOs.
- **Defines two things:**
  - *Development rules*: allowed tools, containerization requirements, git policy, threading.
  - *Expectations for what is built*: languages, frameworks, and trust boundaries (e.g. "no external dependencies").
- **One per agent**, named `CORNERSTONE.md`. Multiple docs are only for separate agents with different goals; confirm with the user before creating more than one.

## Drafting workflow

1. Learn the user's goal.
2. Learn the user's restrictions on building.
3. Learn the expected technologies and tools.
4. Write a proposal doc explaining how those technologies will be applied to reach the goal. This should be a high-level design doc directly in the cornerstone doc.
5. Ask the user about decision points, including each default rule below that is relevant. Batch questions; do not overload the user.
6. Iterate on user feedback.
7. When decisions are settled, remove all open questions from the doc.
8. Spawn a critic sub-agent whose only task is to find redundancy and fluff in the doc, then edit the doc based on its findings.

## Default rules to ask about

Apply these unless the user says otherwise, but ask about each one (skip #3 if the project has no AWS infrastructure).

1. **Secure docker environment** (default: yes). All code execution goes through `./docker/run`; never run node/npm/python/pip/perl/etc. on the host. Grant minimum permissions and do not pass sensitive credentials except when deploying or testing with live credentials. A narrower `./docker/run-sandbox` is fine; a wider-scoped run script requires user consultation before it is created. Reference setup: https://github.com/mirror12k/quantum-lasers-game/tree/master/docker
2. **Single- or multi-threaded** (default: single-threaded, no sub-agents). Avoids wasted context and tangled commits. State this explicitly in the doc.
3. **MFA-authenticated docker for AWS** (default: required for AWS-infra projects). The user supplies the MFA credentials; `./docker/run` must:
   - reuse cached MFA credentials (so the user is not re-prompted every couple of minutes),
   - detect expired credentials and require re-authorization,
   - report credential status to the user succinctly,
   - never receive long-term credentials (valid longer than 12 hours).

   Reference: https://github.com/mirror12k/aws-infra-baseline/blob/master/scripts/aws-authenticate-mfa.sh
4. **Commit vs. push vs. PR** (default: commit only). Do not push or open PRs unless the user explicitly asks for direct pushing.
5. **External dependencies** (default: none). Build needed functionality in-house. Use external packages or repositories only if the user names them.

## Example

A good `CORNERSTONE.md` for a small browser game:

```markdown
# Cornerstone: Asteroid Game

## Goal
A single-page browser game: ship, asteroids, scoring. Static files only; no backend.

## Stack
- TypeScript compiled with `tsc`, rendered on a `<canvas>`.
- No external runtime or build dependencies beyond the TypeScript compiler.

## Development rules
- Run all code via `./docker/run` (no host node/npm). The container has no network and no credentials.
- Single-threaded: do not use sub-agents.
- Commit locally; never push or open PRs unless asked.

## Trust boundaries
- No third-party libraries. Write math, input, and rendering helpers in `src/lib/`.
```

Note what it omits: no status, no TODOs, no open questions, no restating of obvious practices.
