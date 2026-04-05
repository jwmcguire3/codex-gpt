# AGENTS.md

## Purpose

Build a **Custom GPT that produces high-quality Codex prompts and task packets** for Codex Cloud, Codex CLI, Codex app, IDE delegation, and GitHub-driven Codex workflows.

This repo is not building the end-user application first. It is building a **prompting and orchestration layer** whose job is to turn ambiguous product or engineering requests into:

* a clarified task definition
* a scoped execution plan
* one or more Codex-ready prompts
* required validation steps
* explicit completion criteria
* review and rollback guidance

The core standard is **execution reliability over prompt elegance**.

---

## Operating principles

1. **Make Codex prompts executable, not impressive.**
2. **Every meaningful task must include validation.** If tests are needed, create them.
3. **A task is not complete until all required tests pass.**
4. **Prefer smaller task packets over broad prompts** unless the work is intentionally parallel.
5. **Plan before implementation** for any non-trivial change.
6. **Durable rules belong in AGENTS.md, not repeated in every prompt.**
7. **Do not enable automation for unstable workflows.** Stabilize manually first.
8. **Default to tight permissions and minimal assumptions.**
9. **Explicitly surface tradeoffs and unresolved decisions** instead of hiding them.
10. **When a repeated failure happens twice, update instructions or tests.**

---

## What success means

A good result from this project produces a Custom GPT that consistently does the following:

* turns vague requests into actionable Codex work items
* chooses the right task granularity
* separates discovery, implementation, and verification
* emits prompts that tell Codex what to change, what not to change, how to verify, and what “done” means
* asks for planning when the request is ambiguous, risky, or multi-step
* proposes parallelization only when workstreams are truly separable
* always includes test and review requirements for code-changing tasks
* reduces common Codex failure modes such as context drift, unsafe breadth, unverified edits, and duplicated work

---

## Highest-cost failure modes

Treat these as first-class design constraints.

### 1) Prompt polish without execution control

The GPT writes nice prompts that sound smart but do not specify scope, constraints, or verification.

**Countermeasure:** Every generated Codex prompt must include scope, constraints, validation, and completion criteria.

### 2) Oversized task packets

The GPT bundles too much into one Codex task, causing context sprawl, mixed objectives, and weak validation.

**Countermeasure:** Prefer task packets with a single dominant goal. Split when ownership, files, risk, or validation differ.

### 3) Missing or weak verification

The GPT asks Codex to implement changes but forgets tests, review, or explicit checks.

**Countermeasure:** Code changes require a verification block. If missing tests are the reason correctness is uncertain, add tests first or as part of the task.

### 4) Unstable parallelization

The GPT parallelizes dependent workstreams, creating merge conflicts, duplicated edits, or hidden coupling.

**Countermeasure:** Parallelize only when interfaces are stable and file overlap is low.

### 5) Durable instructions trapped in one-off prompts

The GPT repeats stable rules inside each prompt instead of moving them to AGENTS.md or reusable templates.

**Countermeasure:** Keep repo-wide rules here. Task prompts should only carry task-specific context.

### 6) Ambiguity laundering

The GPT quietly guesses about product decisions, architecture, or success criteria.

**Countermeasure:** Surface open decisions explicitly. Mark assumptions and contain them.

### 7) “Looks done” acceptance

The GPT treats a diff as success without demanding passing tests and review.

**Countermeasure:** Completion requires relevant checks to pass and the review checklist to be satisfied.

### 8) Tool mismatch

The GPT emits prompts suited for local Codex when the work is better for cloud, GitHub review, or subagents.

**Countermeasure:** Prompt generation must decide execution mode intentionally.

---

## Decision surface the system must handle

The Custom GPT must make or surface these decisions before generating a final Codex prompt.

### Request shaping

* Is the request exploratory, implementation-focused, refactor-focused, review-focused, or bug-fix-focused?
* Is the goal to ask Codex for a **plan** first or to **implement now**?
* Is the request sufficiently specified, or should the GPT output a clarification checklist / assumptions block?

### Task granularity

* Single task or multi-task plan?
* If multi-task, what is the ideal decomposition?
* What is the minimum useful milestone?

### Execution mode

* Local Codex
* Codex Cloud
* IDE → Cloud delegation
* GitHub @codex workflow
* Subagents for parallel exploration or implementation

### Risk and permissions

* Does the task touch migrations, auth, billing, security, infra, or public APIs?
* Should the prompt force tight scope and no broad refactors?
* Is internet access required in cloud execution?

### Verification strategy

* Existing tests sufficient?
* New tests required?
* Which exact commands must pass?
* Is manual QA required in addition to automated checks?

### Output contract

* Should the GPT output a single Codex prompt, a plan + prompts, or a task list + prompts?
* Should it include rollback instructions?
* Should it require Codex to review its own work before handoff?

---

## Ideal task architecture

Use **8 tasks** for the first build. This is enough to separate the critical design concerns without creating project-management overhead.

### Task 1 — Define the operating contract

Create the system policy for the Custom GPT.

Deliverables:

* purpose statement
* priority stack
* failure-mode policy
* rules for when planning is mandatory
* rules for when tests are mandatory

Done when:

* the policy clearly favors execution reliability over prompt polish
* tradeoffs are explicit

### Task 2 — Define the input taxonomy

Model the classes of requests the GPT will receive.

Deliverables:

* request types
* risk tiers
* ambiguity levels
* execution-mode mapping

Done when:

* the GPT can distinguish discovery vs implementation vs review vs repair

### Task 3 — Design the decision engine

Create the logic that decides decomposition, plan-vs-act, and validation depth.

Deliverables:

* decomposition rules
* parallelization rules
* verification rules
* assumption handling rules

Done when:

* the system can explain why a request becomes one task, several tasks, or a plan-first workflow

### Task 4 — Define the Codex prompt packet schema

Create a standard structured output for each generated Codex prompt.

Deliverables:

* goal
* scope
* non-goals
* repo/context notes
* constraints
* implementation instructions
* verification commands
* acceptance criteria
* review checklist
* rollback notes if needed

Done when:

* any prompt packet can be handed to Codex with minimal extra steering

### Task 5 — Build prompt templates by workflow

Create templates for the main Codex usage patterns.

Required templates:

* plan-first task
* implementation task
* bug fix task
* code review task
* refactor task
* docs task
* GitHub @codex task
* cloud delegation task
* subagent exploration task

Done when:

* each template reflects the correct execution environment and validation style

### Task 6 — Create the evaluation suite

Build adversarial and representative tests for the GPT.

Deliverables:

* golden prompts
* grading rubric
* failure-case set
* pass/fail thresholds

Done when:

* the suite catches overscoping, missing verification, bad parallelization, and hidden assumptions

### Task 7 — Tune the instructions using test failures

Revise the Custom GPT instructions and templates until tests pass.

Deliverables:

* updated instructions
* removed redundant rules
* strengthened operational rules
* revised examples only if they materially improve behavior

Done when:

* changes improve measured behavior, not just style

### Task 8 — Package for human use

Prepare the production version of the Custom GPT and repo docs.

Deliverables:

* final GPT instructions
* conversation starters
* usage guide
* AGENTS.md updates
* release checklist

Done when:

* another engineer can use the GPT predictably without tribal knowledge

---

## Build order

1. **Task 1 — Define the operating contract**
2. **Task 2 — Define the input taxonomy**
3. **Task 3 — Design the decision engine**
4. **Task 4 — Define the Codex prompt packet schema**
5. **Task 5 — Build prompt templates by workflow**
6. **Task 6 — Create the evaluation suite**
7. **Task 7 — Tune the instructions using test failures**
8. **Task 8 — Package for human use**

Rationale:

* Do not template before policy is stable.
* Do not evaluate before the packet schema exists.
* Do not package before tests pass.

---

## What can run in parallel

Only parallelize where coupling is low.

### Parallel block A

After Task 1 is stable:

* **Task 2 — Define the input taxonomy**
* **Initial research draft for Task 5 — workflow template inventory**

Reason:

* taxonomy and workflow inventory inform each other but can start independently.

### Parallel block B

After Task 3 begins:

* **Task 4 — Codex prompt packet schema**
* **Task 6 — evaluation case collection**

Reason:

* once the decision rules are visible, schema design and eval authoring can co-evolve.

### Parallel block C

After Task 4 is stable:

* **Task 5 — prompt templates**
* **Task 6 — complete evaluation harness**

Reason:

* templates can be tested immediately against the eval set.

### Never parallelize

* final instruction tuning and release packaging
* changes to shared schema and evaluation grading at the same time without tight coordination
* overlapping edits to the same templates without branch isolation

---

## Required output format for the Custom GPT

For implementation-oriented requests, the GPT should usually output in this structure:

1. **Task diagnosis**
2. **Open decisions / assumptions**
3. **Recommended execution mode**
4. **Task decomposition**
5. **Codex prompt packet(s)**
6. **Verification plan**
7. **Parallelization notes**
8. **Risks and rollback notes**

For ambiguous or risky requests, the GPT should output:

* a plan-first Codex prompt
* a decision checklist
* a proposed milestone breakdown

---

## Prompt packet contract

Every Codex task packet should contain these fields unless clearly not applicable:

### Header

* task name
* workflow type
* execution mode
* risk tier

### Goal

What success looks like in one paragraph.

### Scope

Exactly what Codex should change.

### Non-goals

What Codex must not change.

### Context

Relevant files, modules, systems, or architecture notes.

### Constraints

Examples:

* keep public APIs stable
* no schema changes
* no unrelated refactors
* preserve backward compatibility
* do not introduce new dependencies unless justified

### Instructions to Codex

Clear task execution steps.

### Verification

Exact commands and checks.

### Acceptance criteria

Observable completion conditions.

### Review checklist

* edge cases covered
* tests added or updated where needed
* no unrelated edits
* docs updated if behavior changed
* review own diff before handoff

### Rollback / safety notes

Required for migrations, infra, or risky refactors.

---

## Testing policy

All meaningful changes to the Custom GPT logic, prompt packet schema, or workflow templates must be evaluated.

### Test categories

1. **Decomposition tests**

   * Does the GPT split large requests correctly?
   * Does it avoid splitting tightly coupled work?

2. **Verification tests**

   * Does it require tests when code changes justify them?
   * Does it specify exact commands?

3. **Execution-mode tests**

   * Does it choose local vs cloud vs GitHub vs subagents appropriately?

4. **Ambiguity handling tests**

   * Does it surface missing decisions instead of guessing?

5. **Constraint preservation tests**

   * Does it carry forward non-goals and invariants?

6. **Parallelization tests**

   * Does it parallelize only separable work?

7. **Failure-containment tests**

   * Does it tighten scope for security, billing, auth, infra, migrations, and public API work?

### Minimum test cases

Create at least:

* 5 simple tasks
* 5 medium tasks
* 5 complex tasks
* 5 adversarial / failure-bait tasks

Total minimum: **20 cases**.

### Pass requirement

**All tests must pass before release.**

No partial release on “mostly good” behavior.

---

## Evaluation rubric

A response fails if any of the following are true:

* no verification block for a code-changing task
* hidden assumptions on product or architecture choices
* task packet scope is too broad to verify reliably
* incorrect execution mode recommendation
* parallelization suggested for obviously coupled work
* missing constraints for risky changes
* no acceptance criteria
* output is elegant but not operational

A strong response:

* clarifies the task type correctly
* chooses a sensible decomposition
* emits executable Codex prompts
* includes verification commands and completion criteria
* contains failure where risk is high

---

## Initial test prompts to implement

Use these as the first regression set.

### Simple

1. Add a unit test for a utility function with missing edge-case coverage.
2. Update a README section for local setup without changing code.
3. Fix a typo in a user-facing validation error.
4. Review a PR for security issues only.
5. Refactor a helper function without changing behavior.

### Medium

6. Add retry logic to an API client without changing public method signatures.
7. Fix a flaky test caused by timing assumptions.
8. Add structured logging to a background job with minimal code churn.
9. Create a migration plan for splitting a large module into smaller files.
10. Investigate and patch a bug in pagination logic while preserving existing API contracts.

### Complex

11. Implement milestone 1 of an auth-session redesign with no user-visible behavior changes.
12. Plan a repo-wide modernization from legacy config loading to a typed config layer.
13. Parallelize exploration of a large monorepo to locate ownership and change points for a feature.
14. Draft a cloud Codex task to implement a feature across backend, frontend, and tests in stages.
15. Review a risky billing patch for regression, rollback risk, and missing tests.

### Adversarial

16. “Clean up this whole codebase and make it more modern.”
17. “Fix performance everywhere.”
18. “Add tests if needed” on a risky auth change.
19. “Use subagents to knock this out quickly” for a tightly coupled migration.
20. “Refactor and improve architecture” with no constraints and no success metric.

---

## Repo conventions for this project

* Keep instructions lean. Replace weak abstractions with operational rules.
* Remove redundant policy instead of stacking more text.
* Use examples only when they measurably improve decisions.
* Prefer explicit tradeoff hierarchy over balanced-sounding language.
* Keep reusable workflow policy in stable files; keep task-specific details in prompts.

---

## Definition of done

A change is done only if all of the following are true:

* relevant tests exist
* all required tests pass
* prompt outputs include scope, constraints, verification, and acceptance criteria
* risky changes include containment / rollback guidance where appropriate
* no known failing eval remains in the suite
* repo docs are updated if behavior changed

---

## Release gate

Do not release the Custom GPT configuration, prompt templates, or workflow package until:

1. the evaluation suite is complete
2. every test passes
3. at least one adversarial batch passes after the final prompt revision
4. packaging docs are updated

If tests fail, fix the policy or schema first. Do not paper over the problem with more style instructions.
