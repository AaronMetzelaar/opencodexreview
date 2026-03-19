# Feature Research

**Domain:** OpenAI-powered GitHub PR review bot fork
**Researched:** 2026-03-19
**Confidence:** HIGH

## Feature Landscape

### Table Stakes (Users Expect These)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Comment-triggered PR review | This is the core upstream UX and the main reason to use the product | LOW | Trigger on `@openreview`-style commands in PR comments. |
| GitHub App webhook handling | Review bots need secure, repo-scoped event ingestion | MEDIUM | Requires app auth, permissions, webhook verification, and installation handling. |
| Sandboxed repo inspection | Users expect the bot to inspect the actual code, not just the diff text | MEDIUM | Checkout, install, read files, and run project tooling in isolation. |
| Inline findings with suggestion blocks | Review feedback needs to land where the code changed | MEDIUM | Accurate diff mapping matters as much as comment quality. |
| Safe auto-fixes and branch updates | Upstream already supports simple fixes, so parity users will expect it | HIGH | Must be bounded, auditable, and safe to skip. |
| Reaction-driven apply/skip flow | This keeps the PR UX lightweight | MEDIUM | Needs a reliable mapping from comments and reactions back to suggested actions. |
| Skill discovery from `.agents/skills/` | Extensibility is part of the upstream value proposition | MEDIUM | Start with compatibility and avoid redesigning the skill model in v1. |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| OpenAI-powered parity fork | Proves the product can work well without Anthropic | HIGH | This is the main differentiator for the first release. |
| Cleaner provider boundary than upstream | Makes later experimentation cheaper | MEDIUM | The fork can improve maintainability even while staying behaviorally close to upstream. |
| Later Codex-native execution path | Creates room for a more tool-driven reviewer in future milestones | HIGH | Defer the full runtime shift until parity is stable. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Multi-provider support in v1 | Feels future-proof | It dilutes the actual validation goal and multiplies test surface too early | Build OpenAI well first, then generalize if needed |
| Fully autonomous large-scale refactors | Sounds powerful | It raises trust, safety, and review-noise problems before the basic loop is stable | Keep auto-fixes scoped to formatting, lint, and simple low-risk changes |
| Non-GitHub platform support | Broadens audience | It breaks parity focus and adds major auth and workflow complexity | Stay GitHub-only for the first milestone |

## Feature Dependencies

```text
Comment-triggered review
    requires -> GitHub App auth
    requires -> Webhook verification
    requires -> Workflow kickoff

Inline suggestions
    requires -> Sandboxed repo checkout
    requires -> Diff-to-line mapping

Safe auto-fixes
    requires -> Sandboxed execution
    requires -> Git push access
    enhances -> Inline suggestions

Skill loading
    enhances -> Review quality
    depends on -> Stable prompt and tool orchestration
```

### Dependency Notes

- **Review triggering requires GitHub App auth:** the bot cannot safely operate on PRs without installation-aware permissions.
- **Inline suggestions require accurate diff mapping:** good reasoning is not enough if comments land on the wrong lines.
- **Auto-fixes require push access and sandboxed git operations:** otherwise the fork can suggest changes but not safely apply them.
- **Skill loading depends on stable orchestration:** if prompts, tools, and context loading are still unstable, skill behavior becomes unpredictable.

## MVP Definition

### Launch With (v1)

- [ ] Comment-triggered PR reviews - this is the primary user workflow.
- [ ] OpenAI-backed review execution inside a sandbox - this is the actual product thesis.
- [ ] Inline comments and suggestion blocks - feedback has to be actionable inside GitHub.
- [ ] Safe commit-and-push support for simple fixes - parity users will expect this.
- [ ] Reaction handling for apply or skip flows - preserves the upstream operator experience.
- [ ] Skill discovery compatibility - keeps the fork extensible from day one.

### Add After Validation (v1.x)

- [ ] Better observability for failed reviews - add once real PR usage exposes failure modes.
- [ ] Cleaner provider abstraction - add once the OpenAI path works end to end.
- [ ] More robust review controls and configuration - add once personal use turns into team use.

### Future Consideration (v2+)

- [ ] More Codex-native agent runtime - defer until parity is validated.
- [ ] Broader deployment options beyond the Vercel-first shape - defer until the operational model is proven.
- [ ] Support for additional code-hosting platforms - defer until the GitHub path is solid.

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Comment-triggered review | HIGH | LOW | P1 |
| GitHub App and webhook setup | HIGH | MEDIUM | P1 |
| OpenAI review execution | HIGH | HIGH | P1 |
| Sandboxed tooling and repo access | HIGH | MEDIUM | P1 |
| Inline suggestions | HIGH | MEDIUM | P1 |
| Safe auto-fixes | HIGH | HIGH | P1 |
| Reaction apply/skip flow | MEDIUM | MEDIUM | P2 |
| Skill compatibility | MEDIUM | MEDIUM | P2 |
| Codex-native runtime | HIGH | HIGH | P3 |

**Priority key:**
- P1: Must have for launch
- P2: Should have, add when possible
- P3: Nice to have, future consideration

## Competitor Feature Analysis

| Feature | Upstream OpenReview | Generic review bots | Our Approach |
|---------|---------------------|---------------------|--------------|
| Trigger model | PR comment mention | Often scheduled or always-on | Keep the upstream on-demand mention flow |
| Repo execution | Sandboxed with tooling access | Often diff-only or limited tool use | Keep sandboxed execution |
| Model provider | Claude via AI SDK | Mixed providers | Replace only the provider first, then improve architecture later |
| Auto-fixes | Supports simple fixes and pushes | Often suggestions only | Preserve safe auto-fix behavior where practical |

## Sources

- `vercel-labs/openreview` README
- `vercel-labs/openreview` package manifest
- User-stated product direction from initialization questioning

---
*Feature research for: OpenAI-powered GitHub PR review bot fork*
*Researched: 2026-03-19*
