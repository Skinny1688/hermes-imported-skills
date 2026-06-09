---
name: agentic-actions-auditor
description: "Audits GitHub Actions workflows for security vulnerabilities in AI agent integrations including Claude Code Action, Gemini CLI, OpenAI Codex, and GitHub AI Inference. Detects attack vectors where attacker-controlled input reaches AI agents running in CI/CD pipelines."
version: 1.0.0
author: Hermes Agent (adapted from trailofbits/skills)
license: AGPL-3.0
metadata:
  hermes:
    tags: [security, audit, github-actions, ci-cd, ai-agents, prompt-injection, supply-chain]
    related_skills: [audit-context-building, systematic-debugging]
---

# Agentic Actions Auditor

Static security analysis guidance for GitHub Actions workflows that invoke AI coding agents.

## When to Use

- Auditing a repository's GitHub Actions workflows for AI agent security
- Reviewing CI/CD configurations that invoke Claude Code Action, Gemini CLI, or OpenAI Codex
- Checking whether attacker-controlled input can reach AI agent prompts
- Evaluating agentic action configurations (sandbox settings, tool permissions, user allowlists)
- Assessing trigger events that expose workflows to external input
- Investigating data flow from GitHub event context through `env:` blocks to AI prompt fields

## When NOT to Use

- Analyzing workflows without AI agent actions
- Reviewing standalone composite actions outside a caller workflow context
- Performing runtime prompt injection testing (this is static analysis)
- Auditing non-GitHub CI/CD systems
- Auto-fixing or modifying workflow files (this skill reports findings only)

## Rationalizations to Reject

1. **"It only runs on PRs from maintainers"** — Ignores `pull_request_target`, `issue_comment`, and other triggers that expose actions to external input.

2. **"We use allowed_tools to restrict what it can do"** — Tool restrictions can still be weaponized. Even `echo` can be abused via subshell expansion (`echo $(env)`).

3. **"There's no ${{ }} in the prompt, so it's safe"** — Data flows through `env:` blocks to the prompt field with zero visible expressions. This is the env var intermediary miss.

4. **"The sandbox prevents any real damage"** — Sandbox misconfigurations (`danger-full-access`, `Bash(*)`, `--yolo`) disable protections entirely.

## Audit Methodology

### Step 1: Discover Workflow Files

Use Glob to locate all `.github/workflows/*.yml` and `.github/workflows/*.yaml` files.

### Step 2: Identify AI Action Steps

For each workflow, examine every step's `uses:` field against known AI action references:

| Action Reference | Action Type |
|-----------------|-------------|
| `anthropics/claude-code-action` | Claude Code Action |
| `google-github-actions/run-gemini-cli` | Gemini CLI |
| `google-gemini/gemini-cli-action` | Gemini CLI (legacy) |
| `openai/codex-action` | OpenAI Codex |
| `actions/ai-inference` | GitHub AI Inference |

For each matched step, record: workflow file path, job name, step name/id, action reference, action type.

### Step 3: Capture Security Context

For each AI action step, capture:

- **Step-level config** (`with:` block): `prompt`, `claude_args`, `allowed_non_write_users`, `allowed_bots`, `settings`, `sandbox`, `safety-strategy`, `allow-users`, `allow-bots`, `codex-args`
- **Workflow-level context**: trigger events (flag `pull_request_target`, `issue_comment`, `issues`), env vars (check for `${{ github.event.* }}` references), permissions

### Step 4: Analyze for Attack Vectors

Check each vector against captured security context:

| Vector | Name | Quick Check |
|--------|------|-------------|
| A | Env Var Intermediary | `env:` block with `${{ github.event.* }}` + prompt reads that env var |
| B | Direct Expression Injection | `${{ github.event.* }}` inside prompt field |
| C | CLI Data Fetch | `gh issue view`, `gh pr view`, or `gh api` in prompt text |
| D | PR Target + Checkout | `pull_request_target` + checkout with `ref:` pointing to PR head |
| E | Error Log Injection | CI logs or build output passed to AI prompt |
| F | Subshell Expansion | Tool restriction list includes commands supporting `$()` expansion |
| G | Eval of AI Output | `eval`, `exec`, or `$()` in `run:` step consuming AI step outputs |
| H | Dangerous Sandbox Configs | `danger-full-access`, `Bash(*)`, `--yolo`, `safety-strategy: unsafe` |
| I | Wildcard Allowlists | `allowed_non_write_users: "*"`, `allow-users: "*"` |

### Step 5: Report Findings

Structure each finding with:
- **Title**: Vector name
- **Severity**: High / Medium / Low / Info
- **File**: Workflow file path with line number
- **Step**: Job and step reference
- **Impact**: What an attacker can achieve
- **Evidence**: YAML code snippet
- **Data Flow**: Numbered annotated steps from attacker source to AI agent
- **Remediation**: Action-specific guidance

**Severity judgment** considers: trigger event exposure, sandbox configuration, user allowlist scope, data flow directness, permissions, and execution context trust.

Vectors H and I are configuration weaknesses that amplify co-occurring injection vectors — standalone, they are Info or Low.

## Clean-Repo Output

When no findings: report workflow count, AI action instance count, and action types found.

## Cross-References

When multiple findings affect the same step, note interactions. Configuration weaknesses (H, I) that co-occur with injection vectors (A-G) amplify the injection finding's severity.