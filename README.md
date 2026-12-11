# Completion Blindspot Check

`completion-blindspot-check` is a Codex skill for handling complex work with explicit evidence, uncertainty, adversarial review, and a final blind-spot check.

It is intended for multi-step, cross-system, high-impact, security-sensitive, concurrent, or otherwise uncertain tasks. It stays out of the way for translations, simple questions, and deterministic one-step edits.

## What It Adds

- Separates observed facts, assumptions, and inferences before consequential decisions.
- Uses first-principles planning: success criteria, constraints, failure costs, alternatives, and proof paths.
- Defines a guarantee boundary for reliability, security, consistency, or delivery claims.
- Matches multi-agent review depth to risk rather than calling agents indiscriminately.
- Covers security, input/state boundaries, concurrency, recovery, and extreme scenarios before completion.
- Requires fresh evidence before completion claims, then reports remaining uncertainty and the user's likely blind spot.

## Model Roles

When the host exposes these model overrides and delegation is authorized, the skill recommends:

| Model | Role |
|---|---|
| `gpt-5.6-luna` | Fast reconnaissance, focused reproduction, and test inventory |
| `gpt-5.6-terra` | General implementation, interface review, and boundary analysis |
| `gpt-5.6-sol` | Architecture, root cause, security, concurrency, and data-integrity review |

Moderate-complexity work normally uses two or three independent checks. High-risk work may use four to six specialists with non-overlapping questions. Availability, tool permissions, and host policies always take precedence.

## Installation

Copy this directory to the personal skills location used by your Codex host, preserving the folder name:

```text
<skills-root>/completion-blindspot-check/SKILL.md
```

For the workspace that produced this repository, the skills root is `.agents/skills/`.

## Evaluation Fixtures

`evals/evals.json` contains two complex pressure prompts and one negative control. A strict old-versus-new benchmark must run the baseline in an isolated skill catalog; otherwise the installed version can auto-trigger during baseline prompts and contaminate the comparison.

## License

GPLv3. See [LICENSE](LICENSE).
