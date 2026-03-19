# Pitfalls Research

**Domain:** OpenAI-powered GitHub PR review bot fork
**Researched:** 2026-03-19
**Confidence:** HIGH

## Critical Pitfalls

### Pitfall 1: Provider Swap Leaks Across the Codebase

**What goes wrong:**
Claude-specific prompting, parsing, and tool assumptions end up spread across workflow, GitHub formatting, and review orchestration code.

**Why it happens:**
The fastest apparent path is string replacement, but model migrations are never only string replacement.

**How to avoid:**
Create a narrow OpenAI adapter boundary and keep the rest of the app consuming a stable review result contract.

**Warning signs:**
Multiple modules need direct changes just to swap a model call, or review output parsing appears in more than one place.

**Phase to address:**
Phase 1

---

### Pitfall 2: Claude-Shaped Prompts Perform Poorly on OpenAI

**What goes wrong:**
The review loop technically runs, but findings are noisy, shallow, or fail to use tools well enough to match upstream behavior.

**Why it happens:**
Prompting, tool-use expectations, and output formats tuned for one provider rarely transfer cleanly.

**How to avoid:**
Treat provider migration as behavioral adaptation, not just credential replacement. Validate prompts against representative PRs early.

**Warning signs:**
The agent ignores available tools, produces less grounded comments, or over-comments on low-value issues.

**Phase to address:**
Phase 2

---

### Pitfall 3: Diff Mapping Breaks After File Edits

**What goes wrong:**
Suggestions or comments point at stale lines once the bot edits files or reformats the branch.

**Why it happens:**
Review generation and code mutation are handled without a clear sequencing or source-of-truth diff.

**How to avoid:**
Keep review generation tied to a known snapshot, and explicitly recompute or constrain mappings before posting suggestions after edits.

**Warning signs:**
GitHub rejects comments, suggestions land on wrong lines, or branch updates invalidate pending suggestions.

**Phase to address:**
Phase 3

---

### Pitfall 4: Sandbox Runs Are Too Expensive or Slow

**What goes wrong:**
Each review re-installs too much, runs too much, or spends too long exploring the repo.

**Why it happens:**
Forks often preserve behavior but forget to preserve the practical operating envelope.

**How to avoid:**
Bias the reviewer toward diff-first inspection, bounded tool execution, and explicit timeouts for heavy commands.

**Warning signs:**
Long-running reviews, frequent timeouts, or cost spikes on modest PRs.

**Phase to address:**
Phase 4

---

### Pitfall 5: GitHub Permissions Fail at the Worst Time

**What goes wrong:**
The review can read code and comment, but cannot push fixes, apply reactions, or operate on protected branches.

**Why it happens:**
GitHub App permissions and branch policy behavior are easy to under-specify during early testing.

**How to avoid:**
Test the full write path on real PR branches, including suggestion application, commit, and push behavior.

**Warning signs:**
Successful reviews that fail only during commit or push steps.

**Phase to address:**
Phase 5

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Hard-code provider assumptions in prompt assembly | Faster first migration | Makes later Codex-native work expensive | Only as a small temporary shim in Phase 1 |
| Skip structured review result types | Less upfront code | GitHub formatting and verification become brittle | Never, because comment quality is core product behavior |
| Ignore reaction handling until late | Ships review comments sooner | Forces a second pass through core GitHub event plumbing | Acceptable only if launch scope drops apply/skip behavior explicitly |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| GitHub App | Missing write scopes or incomplete event subscriptions | Verify permissions and subscriptions against the full review and reaction flow |
| OpenAI API | Treating model behavior as drop-in equivalent to Claude | Re-tune prompts, output contracts, and tool-use expectations with real PR cases |
| Vercel Sandbox | Running unbounded install or test steps | Cap commands, favor project-default checks, and fail gracefully |
| Redis | Introducing it too early for local trials | Keep it optional at first, then require it when shared durability matters |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Reviewing the whole repo every run | Slow or expensive reviews on small diffs | Start from changed files, then expand only when evidence demands it | Small team usage with medium repos |
| Cold installs for every review | Sandbox time dominated by dependency setup | Cache where possible and keep tool execution scoped | Repeated reviews on active repos |
| Posting too many low-value comments | PRs become noisy and users stop trusting the bot | Add severity thresholds and prefer fewer grounded findings | Immediately, even at low scale |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Echoing secrets or sensitive logs into review comments | Credential leakage into PR history | Redact command output and sanitize findings before posting |
| Over-broad tool execution without guardrails | Unsafe repo mutation or data exposure | Whitelist command patterns and keep review sessions isolated |
| Over-scoped GitHub App permissions | Wider blast radius on compromise | Keep permissions limited to required review operations |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Treating every note as a top-level finding | Review noise and alert fatigue | Rank findings and suppress low-confidence chatter |
| Applying fixes that surprise the author | Low trust in the bot | Keep auto-fixes narrow, explicit, and easy to skip |
| Weak failure feedback | Users do not know why a review stalled | Post concise status updates when setup, permissions, or tooling fail |

## "Looks Done But Isn't" Checklist

- [ ] **Webhook flow:** Verify both issue-comment and review-comment events, not just one trigger path.
- [ ] **Review engine:** Verify the OpenAI path uses repo context and project tooling, not only diff text.
- [ ] **Inline comments:** Verify comments and suggestions still map correctly after edits or rebases.
- [ ] **Auto-fix flow:** Verify commit, push, and branch-permission behavior on a real PR branch.
- [ ] **Reaction flow:** Verify approve and skip reactions map back to the correct suggestion or action.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Provider leakage | MEDIUM | Introduce an adapter boundary, move parsing into one module, then re-test review output end to end |
| Poor OpenAI review quality | MEDIUM | Collect failing PR cases, retune prompts, tighten output contracts, and add regression fixtures |
| Broken diff mapping | HIGH | Rebuild mapping from a known snapshot and separate review generation from post-edit mutations |
| Sandbox slowness | MEDIUM | Profile setup time, trim commands, and add bounded execution defaults |
| Permission failures | LOW | Correct GitHub App scopes or branch policies, then re-run the end-to-end flow |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Provider swap leaks across the codebase | Phase 1 | OpenAI-specific logic stays behind one adapter boundary |
| Claude-shaped prompts perform poorly on OpenAI | Phase 2 | Test reviews on representative PRs and inspect comment quality |
| Diff mapping breaks after file edits | Phase 3 | Suggestion locations remain valid before and after simple fixes |
| Sandbox runs are too expensive or slow | Phase 4 | Review jobs finish within acceptable time on representative repos |
| GitHub permissions fail at the worst time | Phase 5 | End-to-end apply and push flows succeed on real PR branches |

## Sources

- https://github.com/vercel-labs/openreview
- https://raw.githubusercontent.com/vercel-labs/openreview/main/package.json
- User-stated constraints and adoption goals from initialization questioning

---
*Pitfalls research for: OpenAI-powered GitHub PR review bot fork*
*Researched: 2026-03-19*
