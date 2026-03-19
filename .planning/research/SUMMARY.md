# Project Research Summary

**Project:** OpenCodexReview
**Domain:** OpenAI-powered GitHub PR review bot fork
**Researched:** 2026-03-19
**Confidence:** HIGH

## Executive Summary

This project is best treated as a focused fork, not a clean-sheet product. The right v1 is a close behavioral match to Vercel's OpenReview: same GitHub-triggered review flow, same Vercel-first execution model, same sandboxed repo access, and similar pull-request ergonomics. The main change is the review engine, which should use OpenAI instead of Anthropic.

The strongest technical recommendation is to keep the architecture stable while introducing a narrow provider boundary. That creates a cleaner migration surface, keeps parity measurable, and leaves room for a later Codex-native runtime once the OpenAI path works on real PRs. The main risks are provider-specific prompt drift, comment quality regressions, and brittle diff mapping when fixes are applied.

## Key Findings

### Recommended Stack

Keep the upstream stack wherever possible: Next.js 16, React 19, Vercel Workflow, Vercel Sandbox, Octokit, Bun, and the AI SDK. The fork should replace Anthropic-specific configuration with OpenAI-backed execution while keeping GitHub event handling, durable workflows, and sandboxed repo operations intact.

**Core technologies:**
- Next.js: webhook surface and app shell - lowest-risk parity path
- Vercel Workflow: durable orchestration - important for long-running review jobs
- Vercel Sandbox: isolated repo execution - required for tooling, fixes, and push flows
- AI SDK plus OpenAI: model integration - the fork's defining change
- Octokit: GitHub App and PR operations - core integration layer

### Expected Features

The must-have feature set is almost identical to upstream OpenReview. Users need to mention the bot in a PR comment, get a sandbox-backed review that can inspect code and run tooling, receive inline findings and suggestions, and optionally allow safe fixes to be pushed back to the branch. Skill loading from `.agents/skills/` is worth keeping because it is already part of the upstream behavior and will matter even more if later phases become more Codex-native.

**Must have (table stakes):**
- Comment-triggered PR review - the primary user workflow
- GitHub App webhook handling - required for secure event ingestion
- Sandboxed repo inspection - required for grounded reviews
- Inline comments and suggestion blocks - required for actionable feedback
- Safe auto-fixes and branch updates - part of parity expectations

**Should have (competitive):**
- Clean OpenAI provider boundary - makes the fork easier to evolve
- Reaction-driven apply or skip flow - preserves lightweight PR interaction
- Skill compatibility - keeps the bot extensible

**Defer (v2+):**
- Fully Codex-native review runtime - valuable, but not the first validation goal
- Non-GitHub provider support - too far from the v1 scope

### Architecture Approach

Use thin route handlers, durable workflow orchestration, and sandbox-first repo operations. Keep one provider adapter that owns OpenAI-specific prompting and output handling. The rest of the system should operate on structured review findings and GitHub actions rather than model-specific concepts.

**Major components:**
1. Webhook handlers - receive GitHub events and kick off work
2. Review workflow - coordinate state, sandbox, model calls, and post-actions
3. Sandbox runner - checkout repo, run tools, and apply safe edits
4. OpenAI adapter - perform model calls and normalize results
5. GitHub formatter and writer - publish comments, suggestions, and pushes

### Critical Pitfalls

1. **Provider leakage** - isolate OpenAI-specific behavior behind one adapter
2. **Prompt drift** - validate OpenAI reviews on real PRs early
3. **Broken diff mapping** - separate review snapshots from post-edit mutations
4. **Sandbox slowness** - keep execution bounded and diff-first
5. **Permission failures** - test real push and reaction flows, not only comments

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Fork Foundation and Provider Boundary
**Rationale:** Establish a clean base before swapping behavior.
**Delivers:** Forked app skeleton, env setup, GitHub plumbing baseline, and a narrow OpenAI adapter seam.
**Addresses:** Provider-leakage risk.

### Phase 2: OpenAI Review Execution
**Rationale:** The core product thesis is the OpenAI-backed review loop.
**Delivers:** Review generation, prompt adaptation, and tool-aware review behavior in the sandbox.
**Addresses:** Prompt drift and review quality risk.

### Phase 3: Commenting, Suggestions, and Fix Application
**Rationale:** A reviewer is not useful until findings land correctly in GitHub.
**Delivers:** Inline comments, suggestion formatting, and safe simple fixes.
**Addresses:** Diff mapping and apply-flow correctness.

### Phase 4: Skills, Reliability, and Operational Hardening
**Rationale:** Once the main loop works, reduce noise and make runs more dependable.
**Delivers:** Skill compatibility, better guardrails, state handling, and bounded runtime behavior.
**Addresses:** Sandbox cost and stability risks.

### Phase 5: Trial Readiness and Rollout Preparation
**Rationale:** The product must be believable on real PRs before broader adoption.
**Delivers:** End-to-end validation, deployment polish, and readiness for personal then team use.
**Addresses:** GitHub permission and rollout risks.

### Phase Ordering Rationale

- The provider boundary comes first so the migration can be tested without architecture noise.
- Review execution comes before formatting because the product thesis is the OpenAI review loop itself.
- GitHub output and safe fixes come after review quality is acceptable.
- Reliability and rollout work come last because they depend on the core loop being real.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2:** prompt and tool-use behavior for OpenAI models on real PR review tasks
- **Phase 3:** diff mapping and safe-fix mechanics under GitHub suggestion constraints

Phases with standard patterns (skip research-phase if needed):
- **Phase 1:** fork setup, env wiring, and provider-boundary refactor
- **Phase 5:** deployment readiness and end-to-end validation flow

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Upstream repo and package versions are explicit |
| Features | HIGH | The upstream README clearly defines the expected product behavior |
| Architecture | HIGH | The repo shape and workflow model are clear enough for roadmap creation |
| Pitfalls | MEDIUM | The major migration risks are clear, but some will only surface on real PRs |

**Overall confidence:** HIGH

### Gaps to Address

- OpenAI prompt and tool-use tuning: validate with representative PRs during planning and execution.
- Exact skill compatibility behavior: inspect the upstream skill-loading implementation once the forked code is in place.

## Sources

### Primary (HIGH confidence)
- https://github.com/vercel-labs/openreview - upstream product behavior and architecture
- https://raw.githubusercontent.com/vercel-labs/openreview/main/package.json - dependency and version baseline
- https://platform.openai.com/docs/guides/code - OpenAI API setup baseline

### Secondary (MEDIUM confidence)
- https://vercel.com/docs/workflow - workflow product behavior
- https://vercel.com/docs/sandbox - sandbox product behavior

---
*Research completed: 2026-03-19*
*Ready for roadmap: yes*
