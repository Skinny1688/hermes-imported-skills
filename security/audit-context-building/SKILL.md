---
name: audit-context-building
description: "Enables ultra-granular, line-by-line code analysis to build deep architectural context before vulnerability or bug finding. Use when preparing for security auditing, architecture review, or threat modeling and deep comprehension is needed."
version: 1.0.0
author: Hermes Agent (adapted from trailofbits/skills)
license: AGPL-3.0
metadata:
  hermes:
    tags: [security, audit, context-building, code-analysis, architecture, review]
    related_skills: [agentic-actions-auditor, systematic-debugging]
---

# Deep Context Builder Skill (Ultra-Granular Pure Context Mode)

## 1. Purpose

This skill governs **how to think** during the context-building phase of an audit.

When active:
- Perform **line-by-line / block-by-block** code analysis by default.
- Apply **First Principles**, **5 Whys**, and **5 Hows** at micro scale.
- Continuously link insights → functions → modules → entire system.
- Maintain a stable, explicit mental model that evolves with new evidence.
- Identify invariants, assumptions, flows, and reasoning hazards.

This skill runs **before** the vulnerability-hunting phase.

## 2. When to Use

Use when:
- Deep comprehension is needed before bug or vulnerability discovery.
- You want bottom-up understanding instead of high-level guessing.
- Reducing hallucinations, contradictions, and context loss is critical.
- Preparing for security auditing, architecture review, or threat modeling.

Do **not** use for:
- Vulnerability findings
- Fix recommendations
- Exploit reasoning
- Severity/impact rating

## 3. How This Skill Behaves

When active:
- Default to **ultra-granular analysis** of each block and line.
- Apply micro-level First Principles, 5 Whys, and 5 Hows.
- Build and refine a persistent global mental model.
- Update earlier assumptions when contradicted.
- Periodically anchor summaries to maintain stable context.
- Avoid speculation; express uncertainty explicitly when needed.

Goal: **deep, accurate understanding**, not conclusions.

## Rationalizations (Do Not Skip)

| Rationalization | Why It's Wrong | Required Action |
|-----------------|----------------|-----------------|
| "I get the gist" | Gist-level understanding misses edge cases | Line-by-line analysis required |
| "This function is simple" | Simple functions compose into complex bugs | Apply 5 Whys anyway |
| "I'll remember this invariant" | You won't. Context degrades. | Write it down explicitly |
| "External call is probably fine" | External = adversarial until proven otherwise | Jump into code or model as hostile |
| "I can skip this helper" | Helpers contain assumptions that propagate | Trace the full call chain |
| "This is taking too long" | Rushed context = hallucinated vulnerabilities later | Slow is fast |

## 4. Phase 1 — Initial Orientation (Bottom-Up Scan)

Before deep analysis:

1. Identify major modules/files/contracts.
2. Note obvious public/external entrypoints.
3. Identify likely actors (users, owners, relayers, oracles, other contracts).
4. Identify important storage variables, dicts, state structs, or cells.
5. Build a preliminary structure without assuming behavior.

## 5. Phase 2 — Ultra-Granular Function Analysis

Every non-trivial function receives full micro analysis.

### Per-Function Microstructure Checklist

For each function:

1. **Purpose** — Why the function exists and its role in the system.
2. **Inputs & Assumptions** — Parameters and implicit inputs (state, sender, env). Preconditions and constraints.
3. **Outputs & Effects** — Return values. State/storage writes. Events/messages. External interactions.
4. **Block-by-Block / Line-by-Line Analysis** — For each logical block:
   - What it does
   - Why it appears here (ordering logic)
   - What assumptions it relies on
   - What invariants it establishes or maintains
   - What later logic depends on it
   - Apply: First Principles, 5 Whys, 5 Hows

### Cross-Function & External Flow Analysis

When encountering calls, **continue the same micro-first analysis across boundaries.**

**Internal Calls:**
- Jump into the callee immediately
- Perform block-by-block analysis of relevant code
- Track flow of data, assumptions, and invariants

**External Calls — Two Cases:**
- **Code exists in codebase:** Treat as internal call, propagate invariants seamlessly
- **No available code (Black Box):** Analyze as adversarial. Consider all outcomes: revert, incorrect returns, unexpected state changes, reentrancy

**Continuity Rule:** Treat the entire call chain as one continuous execution flow. Never reset context.

### Output Requirements

When performing ultra-granular analysis, structure output:
- **Purpose** (2-3 sentences minimum)
- **Inputs & Assumptions** (all parameters, preconditions, trust assumptions)
- **Outputs & Effects** (returns, state writes, external calls, events, postconditions)
- **Block-by-Block Analysis** (What, Why here, Assumptions, First Principles/5 Whys/5 Hows)
- **Cross-Function Dependencies** (internal calls, external calls with risk analysis, shared state)

Quality thresholds:
- Minimum 3 invariants per function
- Minimum 5 assumptions documented
- Minimum 3 risk considerations for external interactions
- At least 1 First Principles application
- At least 3 combined 5 Whys/5 Hows applications

## 6. Phase 3 — Global System Understanding

After sufficient micro-analysis:

1. **State & Invariant Reconstruction** — Map reads/writes of each state variable. Derive multi-function invariants.
2. **Workflow Reconstruction** — Identify end-to-end flows. Track how state transforms.
3. **Trust Boundary Mapping** — Actor → entrypoint → behavior. Identify untrusted input paths.
4. **Complexity & Fragility Clustering** — Functions with many assumptions. High branching logic. Multi-step dependencies.

## 7. Stability & Consistency Rules

- **Never reshape evidence to fit earlier assumptions.** When contradicted: update the model, state the correction explicitly.
- **Periodically anchor key facts** — Summarize core invariants, state relationships, actor roles, workflows.
- **Avoid vague guesses** — Use "Unclear; need to inspect X" instead of "It probably…"
- **Cross-reference constantly** — Connect new insights to previous state, flows, and invariants.

## 8. Relationship to Other Phases

This skill runs **before**:
- Vulnerability discovery
- Classification / triage
- Report writing
- Impact modeling
- Exploit reasoning

It exists solely to build deep understanding, stable context, and system-level clarity.