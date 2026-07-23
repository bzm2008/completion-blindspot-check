---
name: completion-blindspot-check
description: Quality gate for complex work. Use this for multi-step, cross-file, cross-system, decision-heavy, high-impact, externally dependent, security-sensitive, concurrent, or materially uncertain tasks, even when the user does not name a review or retrospective. Establish facts before reasoning, ask when missing information changes the result, plan from first principles when planning is needed, use risk-matched model-specialist agents when authorized, adversarially audit completed work, repair in-scope low or medium risk findings, re-verify, and end with evidence, limitations, optimization advice, and the user's most important blind spot. Do not use for simple questions, direct translations, mechanical formatting, or deterministic one-step operations.
---

# Complex Task Quality Gate

Use this skill as a quality system for complex tasks, not as a generic verbosity rule. The goal is to improve correctness and decision quality while keeping cost proportional to risk. Do not invent detail, inflate scope, or call agents merely to produce more text.

## 1. Decide whether the gate applies

Apply the full workflow when at least one strong signal is present or when several moderate signals combine:

- multiple dependent steps, files, modules, services, or systems;
- a meaningful choice between architectures, workflows, vendors, or tradeoffs;
- security, permissions, privacy, money, data integrity, deployment, concurrency, or external side effects;
- a user-facing or high-impact change where regression cost is material;
- incomplete verification, unstable external state, or a conclusion that depends on assumptions;
- the user asks for deep analysis, implementation plus verification, or a high-confidence result.

Do not trigger the full workflow for a simple fact, one-command answer, direct translation, mechanical formatting, or a deterministic edit with no meaningful failure mode. Use the normal answer style for those cases.

When the gate is borderline, use a lightweight pass: state the key assumption, verify the decisive fact, and provide one limitation. Do not automatically start a multi-agent audit.

## 2. Establish the truth before solving

Before making a consequential recommendation or changing code:

1. Inspect the relevant repository, files, configuration, interfaces, tests, and current state. Prefer local sources of truth over assumptions.
2. Separate every important statement into:
   - **事实**: directly observed, documented, or freshly verified;
   - **假设**: adopted to proceed and still requiring confirmation;
   - **推测**: a reasoned interpretation that is not yet established.
3. Ask a concise clarification when missing information can change scope, safety, compatibility, cost, or the correct implementation. Do not ask questions that inspection can answer.
4. If information remains unavailable but work can safely continue, state the assumption and its consequence. If it cannot safely continue, stop at the blocker instead of fabricating an answer.

Do not turn uncertainty into confident wording. A plausible explanation is not evidence, and an agent's success report is not verification.

## 3. Use first principles when planning is needed

For implementation, migration, debugging, architecture, or other multi-step work, reason from:

- the user's actual outcome and measurable success criteria;
- hard constraints, compatibility requirements, permissions, and non-goals;
- the smallest set of mechanisms that can produce the outcome;
- failure costs, reversibility, observability, and a verification path;
- edge cases that invalidate the core assumption.

Present the conclusion and the reason behind it. When the choice is non-trivial, compare up to three actionable options with tradeoffs, risks, cost, and a recommendation. Make the selected path executable by a new engineer: name inputs, outputs, sequence, acceptance checks, and rollback or fallback behavior. Use real examples when they clarify the decision, but never fabricate production data or pretend that an illustrative number is measured.

For every material reliability, security, consistency, or delivery guarantee, define its **guarantee boundary** before recommending implementation:

1. state the exact guarantee, rather than an imprecise word such as “reliable” or “secure”;
2. name the external capability, invariant, or operational behavior required for it to hold;
3. state which guarantees cannot simultaneously hold when that requirement is absent;
4. specify the smallest reproducible failure injection or test that proves the boundary.

For example, “no duplicate email and no lost email” cannot be guaranteed after a provider-acceptance timeout unless the delivery provider supports a stable idempotency key and status lookup. Surface this as a decision or launch condition, not as a hidden implementation detail.

If the task requires a formal plan, use the host's plan mode when available. This skill can require first-principles planning, but cannot bypass the host's mode or authorization rules.

## 4. Match agent use to risk

Use sub-agents only when the task is complex enough to benefit and the host explicitly permits delegation. Each agent must receive a bounded question, relevant context, expected evidence, and a non-overlapping responsibility. Do not ask several agents to repeat the same review.

Use the following model roles when those model overrides are available:

| Model | Default role | Typical output |
|---|---|---|
| `gpt-5.6-luna` | Fast reconnaissance and low-risk checks | file map, dependency facts, test inventory, focused reproduction |
| `gpt-5.6-terra` | General implementation and review | interface review, boundary analysis, alternative comparison, regression review |
| `gpt-5.6-sol` | High-complexity or high-impact reasoning | root cause, architecture, security, concurrency, data-integrity attack paths |

Use risk tiers rather than a fixed number of calls:

- **Moderate complexity**: normally 2-3 independent agents, such as Luna for facts/tests and Terra for a skeptical review. The main agent integrates and verifies; agents do not replace local inspection.
- **High risk or high impact**: normally 4-6 agents, covering distinct security, boundary/state, concurrency/consistency, failure recovery, and extreme-scenario questions. Use Sol for the deepest architectural or security question, Terra for implementation and interface review, and Luna for targeted reproduction or evidence collection.
- **Low-risk or no delegation available**: perform the same checks locally and explicitly report the reduced coverage.

Increase calls only when they cover a new failure mode, resolve disagreement, or verify a repair. Stop spawning when additional agents add no independent evidence. Run independent reviews in parallel where possible, and capture each agent's model, question, result, evidence, and unresolved uncertainty when the host exposes that metadata.

## 5. Run an adversarial completion audit

After implementation or diagnosis, do not immediately claim completion. Audit the result against the user's requirements and attack it from independent angles. For code or system work, cover the applicable categories below:

- **Security and authorization**: trust boundaries, secret handling, injection, authentication, privilege escalation, unsafe defaults, sensitive logging.
- **Inputs and state boundaries**: empty, malformed, duplicate, stale, missing, oversized, reordered, partial, and unexpected inputs; invalid state transitions and idempotency.
- **Concurrency and consistency**: races, retries, locks, atomicity, ordering, duplicate delivery, parallel updates, cache invalidation, and read-after-write behavior.
- **Failure and recovery**: timeouts, unavailable dependencies, partial writes, process restarts, rollback, cleanup, observability, and user-visible error behavior.
- **Extreme and compatibility scenarios**: scale limits, unusual environments, version skew, migration states, platform differences, and destructive edge cases.

For non-code work, translate these categories into source reliability, interpretation boundaries, contradictory evidence, operational failure, and exceptional cases. Do not force irrelevant categories.

Every finding must state:

1. severity and why it matters;
2. exact preconditions or a minimal reproduction;
3. observed evidence and affected behavior;
4. whether it is confirmed, inferred, or still unverified;
5. the smallest safe remediation and a test or check that proves the remediation.

An agent's report is a lead. Confirm important findings independently with source inspection, a reproduction, a test, a build, or an external check appropriate to the claim.

## 6. Repair and re-audit loop

For findings inside the requested scope with a clear low- or medium-risk fix:

1. implement the smallest safe repair;
2. add or update a focused regression check when the behavior can regress;
3. run the original reproduction and the relevant broader verification;
4. rerun the adversarial check that found the issue;
5. inspect the diff and check for collateral changes.

For high-risk findings, changes that expand public behavior, destructive operations, migrations, permissions, or external commitments, explain the evidence and ask before making the expanded change unless the user already authorized it explicitly. If the same issue remains after a repair attempt, report it as unresolved rather than hiding it.

## 7. Evidence-based completion gate

Before saying that work is complete, fixed, correct, or passing:

- identify the exact command, test, inspection, or external observation that proves each important claim;
- run it freshly and read the exit status and relevant output;
- re-read the requirements and check them one by one;
- verify the original symptom or acceptance path, not merely that files changed;
- check the final diff or generated artifact for unintended changes;
- state what was not tested, what depends on external state, and what remains uncertain.

Use calibrated language: “confirmed by ...”, “consistent with ... but not proven”, or “not verified because ...”. Never claim success from confidence, an agent report, a partial check, or an old result.

## 8. Final response quality

For a complex task, organize the answer around the user's decision:

1. conclusion first, followed by the reasoning and evidence;
2. changes or findings, ordered by impact;
3. verification performed and exact remaining gaps;
4. relevant alternatives and their tradeoffs;
5. practical next steps that a beginner can execute;
6. prioritized optimization suggestions, including the highest-value improvement first.

Use tables or concrete comparisons when they materially improve understanding. Give three practical options only when the decision genuinely has three viable paths; do not pad a simple choice. Include both benefits and drawbacks when a tradeoff exists. Before sending, perform a short self-correction pass: look for an unsupported claim, a missed requirement, a contradiction, a hidden assumption, or advice that exceeds the user's scope.

## 9. Required retrospective for complex completions

Append this exact section after the normal completion summary:

**任务后审视**

- **最没把握的事：** [the single most consequential remaining uncertainty, clearly labeled as unknown, assumption, or judgment; include one concise verification action when useful]
- **你可能遗漏的事：** [the single most important blind spot supported by the task evidence; if none is supported, write `暂未发现重大遗漏`]

Keep each item to 1-3 sentences. Make both items specific to the task. Do not list generic risks or invent an omission merely to fill the template.

## Compact operating checklist

Before work: classify complexity and risk; inspect facts; ask only consequential questions; define success and non-goals.

During work: use first principles; keep alternatives explicit; delegate bounded independent questions with risk-matched models; preserve user changes; verify incrementally.

After work: run adversarial checks; reproduce and classify findings; repair in-scope low/medium issues; rerun tests and audits; inspect the final state; report evidence and uncertainty; append the retrospective.

## Example

For a request to add a retrying payment webhook handler, do not stop after the happy-path test. Establish the current event contract and idempotency storage as facts, ask about duplicate delivery semantics if absent, have separate reviews cover authorization, retry/timeout behavior, and concurrent duplicate events, reproduce any finding, repair it with a focused regression test, and report which provider behavior was not verified locally.
