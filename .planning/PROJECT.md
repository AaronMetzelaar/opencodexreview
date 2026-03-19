# OpenCodexReview

## What This Is

OpenCodexReview is an open-source fork of Vercel's OpenReview that keeps the upstream GitHub PR review experience and Vercel-first architecture, but replaces the Claude-specific review engine with an OpenAI-powered one. It is being built first for personal trial use, then for public open-source release, and eventually for internal company workflows once the review loop is reliable on real pull requests.

## Core Value

Deliver the same practical, on-demand PR review experience as OpenReview, while proving that the agent layer can run well on OpenAI models instead of Anthropic.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Preserve the upstream trigger and review flow so a developer can request a review from a GitHub pull request comment.
- [ ] Run reviews in a sandboxed environment with repository access and project tooling, but use OpenAI as the model provider instead of Anthropic.
- [ ] Post actionable review findings and inline suggestions back to the pull request in a way that feels close to upstream OpenReview.
- [ ] Support safe auto-fixes and branch updates where upstream behavior already supports them.
- [ ] Keep the codebase close enough to upstream that future upstream learnings can still inform this fork.

### Out of Scope

- A fully Codex-native agent runtime in v1 — the first release prioritizes upstream parity over redesign.
- Non-GitHub source control providers — the initial product is for GitHub pull request review only.
- A generalized multi-provider review platform — v1 is specifically about proving OpenAI viability in the upstream product shape.
- Significant departures from the upstream Vercel deployment model — keep infrastructure choices familiar until the OpenAI fork works end to end.

## Context

The reference product is `vercel-labs/openreview`, a self-hosted AI code review bot built around GitHub comments, Vercel Workflow, Vercel Sandbox, Next.js route handlers, and a Claude-powered agent. The intended fork should preserve the operator experience: mention-triggered reviews, sandboxed repo inspection, inline feedback, suggestion approval flows, and simple code fixes pushed back to the PR branch. The main product question is not whether OpenReview is a good idea, but whether its review engine can be swapped to OpenAI without losing the useful day-to-day behavior that made the upstream project interesting in the first place.

The project is also a learning vehicle. The first goal is to get a clean, readable fork working for real PRs in personal use. After that, the project should be strong enough to open-source confidently and credible enough to introduce into a company workflow. Later milestones can move beyond parity and explore a more Codex-native agent loop once the baseline product is stable.

## Constraints

- **Architecture**: Stay close to the upstream Vercel-first stack in v1 — this reduces migration risk and keeps the comparison to upstream honest.
- **Model provider**: Use OpenAI instead of Anthropic — the fork needs to prove the agent layer can work without Claude-specific dependencies.
- **Adoption path**: Personal use first, then public and company rollout — early versions need to be practical, not just interesting.
- **Code quality**: Keep implementations clean and readable — maintainability matters because this fork is expected to evolve beyond parity later.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Prioritize feature parity for v1 | The fastest way to validate the product is to preserve the upstream UX and swap the AI layer with minimal unnecessary redesign | — Pending |
| Keep the upstream Vercel deployment model for v1 | Familiar infrastructure lowers risk while the OpenAI integration is still being proven | — Pending |
| Treat a more Codex-native agent loop as a later milestone | It is more interesting long term, but it would blur the initial validation goal if introduced too early | — Pending |

---
*Last updated: 2026-03-19 after initialization*
