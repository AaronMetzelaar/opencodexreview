# Architecture Research

**Domain:** OpenAI-powered GitHub PR review bot fork
**Researched:** 2026-03-19
**Confidence:** HIGH

## Standard Architecture

### System Overview

```text
[GitHub Pull Request Flow]
  PR comment / reaction -> GitHub App webhook -> route handler

[Durable Review Orchestration]
  Workflow kickoff -> state loading -> review execution -> post-review actions

[Sandboxed Review Runtime]
  Repo checkout -> install deps -> inspect files -> run tooling -> edit files -> stage result

[Integration Boundaries]
  OpenAI adapter | GitHub adapter | skills loader | state config
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Webhook handlers | Accept GitHub events and validate signatures | Next.js route handlers |
| Workflow orchestrator | Coordinate long-running review runs | Vercel Workflow steps and state handling |
| Sandbox runner | Operate on the PR branch safely | Vercel Sandbox session with git and tool commands |
| Model adapter | Turn review context into model calls and parse outputs | AI SDK plus a narrow OpenAI-facing module |
| GitHub integration | Fetch PR data and publish comments, reactions, and pushes | Octokit-based services |
| Skill loader | Discover and load review-specific instructions | Runtime loader for `.agents/skills/` |

## Recommended Project Structure

```text
app/
  api/
    webhooks/        # GitHub webhook entrypoints
  review/            # Optional review status or settings UI
lib/
  ai/                # OpenAI adapter and model configuration
  github/            # GitHub App auth, PR reads, comment writes
  review/            # Review prompt, parsing, suggestion formatting
  sandbox/           # Sandbox session helpers
  skills/            # Skill discovery and loading
  state/             # Memory or Redis-backed state adapters
  env/               # Runtime env validation
workflow/
  review/            # Durable review workflow steps
```

### Structure Rationale

- **`app/api/webhooks/`**: Keep transport logic thin and push durable work into workflow code.
- **`lib/ai/`**: Isolate provider-specific behavior so the OpenAI migration does not bleed into the whole app.
- **`lib/review/`**: Keep review formatting, prompt assembly, and suggestion mapping separate from GitHub transport code.
- **`workflow/`**: Preserve the upstream long-running execution model and keep review orchestration explicit.

## Architectural Patterns

### Pattern 1: Thin Webhook, Heavy Workflow

**What:** Webhook handlers validate and enqueue, while workflows do the real work.
**When to use:** For any review trigger or reaction event that may involve sandbox startup or long-running model calls.
**Trade-offs:** Adds workflow machinery, but keeps inbound requests reliable and short-lived.

### Pattern 2: Sandbox-First Repo Operations

**What:** All repo inspection, tooling, and edits happen inside an isolated runner.
**When to use:** For review reads, auto-fixes, lint/test execution, and branch mutation.
**Trade-offs:** More operational overhead, but much safer and easier to reason about than host-side execution.

### Pattern 3: Narrow Provider Boundary

**What:** One module owns prompt transport, tool-call formatting, and model-specific options.
**When to use:** Whenever moving from Claude to OpenAI or experimenting with later Codex-native flows.
**Trade-offs:** A small abstraction layer adds some ceremony, but prevents provider leakage across the codebase.

## Data Flow

### Request Flow

```text
PR comment or reaction
    -> GitHub webhook
    -> Next.js route handler
    -> Workflow kickoff
    -> Sandbox creation
    -> PR checkout and context gathering
    -> OpenAI review execution
    -> GitHub comments and suggestions
    -> Optional commit and push
    -> Sandbox teardown
```

### State Management

```text
Workflow state store
    <-> workflow steps
    <-> review session metadata
    <-> comment or reaction correlation
```

### Key Data Flows

1. **Review trigger flow:** GitHub comment event -> workflow -> sandbox -> OpenAI review -> GitHub comments.
2. **Apply reaction flow:** GitHub reaction event -> workflow lookup -> locate suggestion -> re-enter sandbox if needed -> apply or skip.
3. **State flow:** workflow metadata -> memory or Redis adapter -> reaction and retry continuity.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| Personal trial / low volume | In-memory state and basic observability are acceptable |
| Small team rollout | Use Redis-backed state, better failure logs, and rate-limit handling |
| Broad public adoption | Add stronger queue visibility, sandbox cost controls, and operational monitoring |

### Scaling Priorities

1. **First bottleneck:** sandbox startup and dependency installation time.
2. **Second bottleneck:** repeated or overly broad review runs that inspect too much of the repo.

## Anti-Patterns

### Anti-Pattern 1: Provider Logic Everywhere

**What people do:** Scatter provider-specific message shaping and parsing across workflow, review, and GitHub modules.
**Why it's wrong:** It makes the OpenAI migration harder to test and blocks later runtime changes.
**Do this instead:** Keep provider behavior inside `lib/ai/` and pass the rest of the system a stable review result shape.

### Anti-Pattern 2: Host-Side Git Operations

**What people do:** Run git changes outside the isolated review runner.
**Why it's wrong:** It breaks reproducibility and creates unsafe branch side effects.
**Do this instead:** Do repo reads and writes inside the sandbox and only export structured results.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| GitHub App | Webhook plus Octokit auth | Needs write access for comments, suggestions, and branch updates. |
| OpenAI API | Server-side model calls | Keep retries, timeouts, and output parsing under explicit control. |
| Vercel Workflow | Durable step orchestration | Important for long-running reviews and retries. |
| Vercel Sandbox | Isolated execution session | Owns checkout, tooling, and branch edits. |
| Redis (optional) | Durable state store | Needed once runs must survive shared environments and restarts. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Route handler <-> workflow | Event payload handoff | Keep payloads small and verified. |
| Workflow <-> sandbox | Structured commands and results | Avoid leaking transport-level details into business logic. |
| Workflow <-> AI adapter | Review request and structured findings | This is the main migration seam for the fork. |
| Review engine <-> GitHub formatter | Structured finding model | Keep comment formatting deterministic and testable. |

## Sources

- https://github.com/vercel-labs/openreview
- https://raw.githubusercontent.com/vercel-labs/openreview/main/package.json
- https://vercel.com/docs/workflow
- https://vercel.com/docs/sandbox

---
*Architecture research for: OpenAI-powered GitHub PR review bot fork*
*Researched: 2026-03-19*
