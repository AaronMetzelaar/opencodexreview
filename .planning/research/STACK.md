# Stack Research

**Domain:** OpenAI-powered GitHub PR review bot fork
**Researched:** 2026-03-19
**Confidence:** HIGH

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Next.js | 16.1.6 | App framework and webhook surface | This is the upstream app framework, so keeping it avoids unnecessary migration noise while the AI layer is being swapped. |
| React | 19.2.3 | UI runtime for the operator-facing app | Matches upstream and stays aligned with Next.js 16 expectations. |
| Vercel Workflow | 4.1.0-beta.56 | Durable review orchestration | Upstream already relies on durable workflow execution for long-running review jobs and resumable runs. |
| Vercel Sandbox | 1.7.1 | Isolated repo checkout and tool execution | The review product depends on running linters, tests, and safe fixes against the actual PR branch in isolation. |
| AI SDK | 6.0.105 | Model integration layer | The upstream product already uses the AI SDK, so the cleanest OpenAI migration is swapping the provider behind the same integration style rather than rewriting orchestration immediately. |
| OpenAI API | Current platform API | Review model provider | This is the fork's key product change: replace Anthropic-specific review execution with OpenAI-backed generation and tool-use behavior. |
| Octokit | 5.0.5 | GitHub API client | Required for GitHub App auth, PR metadata, comments, suggestions, reactions, and branch operations. |
| Bun | 1.3.9 | Package manager and local development runtime | Keeping the upstream package-manager choice reduces friction when comparing the fork to the source project. |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `@chat-adapter/github` | 4.15.0 | GitHub comment and webhook integration | Use for parity with the upstream trigger and interaction flow. |
| `@chat-adapter/state-memory` / `@chat-adapter/state-redis` | 4.15.0 | Workflow state persistence | Start with memory for local trials; switch to Redis for durable multi-run state in shared environments. |
| `@t3-oss/env-nextjs` | 0.13.10 | Environment validation | Use to keep GitHub App and OpenAI credentials validated at startup. |
| `zod` | 4.3.6 | Schema validation | Use for webhook payload guards, runtime config parsing, and review output contracts. |
| `streamdown` | 2.4.0 | Markdown rendering | Useful if the app keeps upstream-style rendered review content or status views. |
| `@workflow/ai` | 4.0.1-beta.54 | Workflow-aware AI utilities | Use only where it helps keep AI calls aligned with workflow execution boundaries. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Ultracite | Lint and fix workflow | This is the upstream check/fix entry point, so parity work should preserve it first. |
| OXlint | Fast linting | Good default for quick feedback in local validation and CI. |
| OXFmt | Formatting | Matches the upstream formatting toolchain. |

## Installation

```bash
# Core
bun add ai octokit next react react-dom workflow @workflow/ai @vercel/sandbox

# GitHub and state
bun add @chat-adapter/github @chat-adapter/state-memory @chat-adapter/state-redis @t3-oss/env-nextjs zod

# Dev dependencies
bun add -d ultracite oxlint oxfmt typescript @types/node @types/react @types/react-dom
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Keep Next.js and route handlers | Split out a separate API worker service | Only switch if the fork stops being Vercel-first or Next.js becomes an operational bottleneck. |
| Keep Vercel Workflow and Sandbox | Rebuild around a custom queue and container runner | Only when parity is already proven and deeper Codex-native execution needs more control than Vercel provides. |
| AI SDK with an OpenAI provider | Direct OpenAI API wiring everywhere | Use direct API wiring only if AI SDK abstractions block required tool behavior or output control. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| A broad provider-agnostic abstraction in v1 | It hides the real migration work and adds indirection before the OpenAI path even works | Build a narrow model adapter that targets OpenAI well and can widen later |
| A full runtime rewrite before parity | It becomes impossible to tell whether failures come from the provider swap or from architecture churn | Keep the upstream architecture stable for v1 |
| Reviewing outside a sandbox | You lose reproducibility, repo isolation, and safe branch operations | Keep review execution inside Vercel Sandbox or an equivalent isolated runner |

## Stack Patterns by Variant

**If running personal trials:**
- Use the in-memory state adapter first.
- Keep Redis optional until shared durability becomes necessary.

**If rolling out to a company workflow:**
- Enable Redis-backed state.
- Treat OpenAI credentials, GitHub App credentials, and auditability as first-class operational concerns.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `next@16.1.6` | `react@19.2.3` / `react-dom@19.2.3` | Matches upstream package versions. |
| `workflow@4.1.0-beta.56` | `@workflow/ai@4.0.1-beta.54` | Keep these beta packages close to the upstream pair unless testing proves otherwise. |
| `ai@6.0.105` | OpenAI provider package compatible with AI SDK 6.x | Pin the provider package to the AI SDK major line used by the app. |

## Sources

- https://github.com/vercel-labs/openreview - README and repository structure
- https://raw.githubusercontent.com/vercel-labs/openreview/main/package.json - upstream dependency versions
- https://platform.openai.com/docs/guides/code - OpenAI API setup and key management baseline
- https://vercel.com/docs/workflow - workflow product reference
- https://vercel.com/docs/sandbox - sandbox product reference

---
*Stack research for: OpenAI-powered GitHub PR review bot fork*
*Researched: 2026-03-19*
