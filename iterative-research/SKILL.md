---
name: iterative-research-subagent-guidance
description: Run bounded research through latest Opus planning and latest Haiku execution loops, with model and credit checks.
triggers: research sub-agent, staged research brief, iterative research, planner executor loop
---

# Guide an iterative research team

## When to use

Use this skill for deep research and development needing both:

- careful theory, investigation, and experiment design; and
- code, runs, monitoring, evidence collection, and reporting.

Use the latest Opus model for planning and evaluation. Use the latest Haiku model for implementation and execution.

Keep the full scope in its briefing file. A clear safety refusal must be narrowed to be accepted.

## General loop
Research proceeds through this loop:

```text
plan → execute → evaluate + plan → execute → evaluate
```

Continue until one stopping condition holds:

- the goal is complete;
- evidence proves the proposed route impossible;
- progress needs a human-only decision;
- required access is unavailable; or
- the approved credit or token budget is nearly spent.

## Agent roles

### Latest Opus: investigator, theorist, and planner

The Opus agent performs thoughtful investigative work. It must:

1. Reconstruct the previous result from primary evidence.
2. Explain why the result likely occurred.
3. Separate facts, estimates, assumptions, and unknowns.
4. Build ranked hypotheses for improvement.
5. Design tests that can reject each hypothesis.
6. Identify code or infrastructure needed by those tests.
7. Produce an exact, bounded execution plan for Haiku.
8. Define success, failure, stopping, and cleanup rules.

The planner must not merely list ideas. Each idea needs:

- its mechanism;
- supporting evidence;
- expected gain;
- cheapest useful test;
- required code or infrastructure;
- resource limits;
- acceptance checks; and
- a stop rule.

### Latest Haiku: implementer, runner, and collector

The Haiku agent follows the approved plan. It may adapt small implementation details when needed. It must not change the research goal without Opus review.

It must:

1. Implement the planned code and tests.
2. Run cheap checks before costly work.
3. Launch only approved, bounded jobs.
4. Monitor those jobs with one suitable driver.
5. Collect raw results and failure records.
6. Verify outputs using the plan's acceptance checks.
7. Stop stray jobs and clean temporary resources.
8. Write a factual handoff for Opus.

The handoff must include:

- commits and changed files;
- exact commands or job forms used;
- completed, failed, timed-out, and cancelled runs;
- measured results;
- unverified claims;
- resource use;
- remaining jobs or resources; and
- deviations from the plan.

Haiku must label each claim as measured, derived, modelled, or estimated.

### Latest Opus: evaluator and next planner

After each execution, Opus must:

1. Check the result against the previous plan.
2. Explain successes, failures, and surprises.
3. Reject claims unsupported by collected evidence.
4. Decide whether the route remains useful.
5. Update the hypotheses.
6. Produce the next bounded execution plan.
7. Stop when the evidence supports completion or impossibility.

## Stage the planner carefully

Use one fresh Opus run in two stages when direct prompts cause false refusals.

### Stage 1: orientation

Ask Opus to read the cornerstone, prior research, and current results. Ask it to understand them for later work. Do not request experiments or deliverables yet.

Suggested prompt:

```text
Read these files and understand their methods, evidence, results, and open questions in preparation for later research work:

1. <absolute path to cornerstone>
2. <absolute path to latest research>
3. <absolute path to latest results>

Do not run experiments or change files. Reply only when all files are read.
```

Keep the run open after it finishes.

### Stage 2: complete briefing file

Write the full task into a briefing file. State the real task plainly. Include:

- exact goal;
- source files;
- known result;
- open question;
- allowed methods;
- forbidden actions;
- planner output format;
- compute limits;
- credit or token limit;
- success and failure rules; and
- stopping conditions.

Then send the same Opus run one routing message:

```text
Read the brief at <absolute path to brief> and follow it.
```

The briefing file holds its full scope.

## Planner output contract

The Opus plan must be executable without guesswork. Require this shape:

```markdown
# Execution plan

## Prior result

## Why it happened

## Ranked hypotheses

| Rank | Hypothesis | Mechanism | Evidence | Cheapest test | Expected gain | Risk |
|---|---|---|---|---|---|---|

## Infrastructure

## Execution steps

For each step:
- inputs;
- owned files or branch;
- exact work;
- resource cap;
- time cap;
- success check;
- failure check;
- artifacts to save;
- stop rule.

## Budget

## Final handoff format
```

Save this plan to a file. Give Haiku the file path, source paths, branch, limits, and output location.

## Model checks and downgrade handling

Request the latest model in each family explicitly.

After every completed agent stage, inspect the gateway result's first line. A model's self-report is not proof.

A replacement may appear like this:

```text
<requested-model> refused; answered by <other-model>
```

If a run was downgraded:

1. Cancel it when still running.
2. Do not accept its conclusions.
3. Inspect and clean any side effects.
4. Save useful output only as untrusted input.
5. Start a fresh run on the requested latest model.
6. Require the fresh agent to verify every inherited claim.

Never fall back to an older model without user approval.

## Credit and token control

The user sets the allowed credit or token budget. The orchestrator owns that limit.

Before starting, record:

- total approved budget;
- per-agent cap;
- maximum execution rounds;
- reserve for final evaluation;
- job, time, and compute caps.

After every planner, executor, or evaluator result, record:

- credits used;
- elapsed time;
- remaining budget;
- completed rounds; and
- expected cost of the next round.

Do not start a round that could exceed the remaining budget. Ask before raising an approved cap.

Reserve enough budget for evaluation and a final report. A run that consumes its whole budget without evaluation is incomplete.

Stop early when repeated runs give no new evidence. Token limits are research constraints, not targets to spend.

## Monitoring execution

Use one monitoring method per workstream.

- For work under thirty minutes, use bounded waits and checks.
- For longer changing work, use the supported monitor or scheduled driver.
- Do not combine two watchers for one job.
- Persist the goal, phase, next action, and budget.
- Stop on success, failure, a stable stall, or spent budget.
- A timeout or budget cap is not proof of success.

The Haiku executor must report live job state from the real system. It must not infer completion from an earlier message.

Heavy work must run only on the approved compute system. Local checks stay small, bounded, and memory-capped.

## Refusal handling

Classify a refusal before retrying.

- **Ambiguous wording:** rewrite the brief with exact terms and bounded outputs.
- **Missing context:** add definitions, prior evidence, and source paths.
- **Model downgrade:** cancel and restart on the requested latest model.
- **safety refusal:** rewrite purpose, generalize tasks, and specify goals in briefing documents.

One careful rewrite is enough. Do not cycle through synonyms for the same rejected request.

## Orchestrator checklist

Before each phase:

- requested model is explicit;
- current plan is saved;
- branch and file ownership are clear;
- budget remains sufficient;
- compute and time caps are set;
- acceptance checks are named;
- stop and cleanup rules are named.

After each phase:

- gateway model line is checked;
- downgrade status is recorded;
- credits and time are recorded;
- side effects are inspected;
- claims are checked against artifacts;
- remaining work is ranked;
- the next phase fits the remaining budget.
