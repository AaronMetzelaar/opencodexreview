# Roadmap: OpenCodexReview

## Overview

OpenCodexReview moves in five phases from a clean upstream-aligned fork to a real, trial-ready OpenAI-powered reviewer. The first milestone keeps the Vercel-first architecture and GitHub UX stable while replacing the Claude-shaped review core with an OpenAI-backed one, then restores suggestion handling, safe fixes, skills, and operational readiness in a way that is credible for personal and team trials.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions if needed later

- [ ] **Phase 1: Fork Foundation and Provider Boundary** - Prepare the fork, env model, and OpenAI integration seam.
- [ ] **Phase 2: OpenAI Review Execution** - Run review jobs from GitHub in a sandbox with OpenAI-backed analysis.
- [ ] **Phase 3: Findings, Suggestions, and Safe Fixes** - Turn review output into precise GitHub feedback and bounded code changes.
- [ ] **Phase 4: Skills and Reliability Hardening** - Restore extensibility and make runs easier to debug and trust.
- [ ] **Phase 5: Trial Readiness and Rollout Prep** - Validate deployment and document how to trial the fork on real pull requests.

## Phase Details

### Phase 1: Fork Foundation and Provider Boundary
**Goal**: Create a clean fork foundation with bootable GitHub and OpenAI configuration plus a narrow provider boundary.
**Depends on**: Nothing (first phase)
**Requirements**: GH-01, EXEC-03, OPS-01
**Success Criteria** (what must be TRUE):
  1. Operator can configure GitHub App and OpenAI environment variables without editing source files.
  2. Core review execution no longer depends on Anthropic-specific code paths.
  3. The app can receive review events and hand off work through an OpenAI-ready provider boundary.
**Plans**: 3 plans

Plans:
- [ ] 01-01: Fork the upstream project layout and preserve the baseline app and workflow structure.
- [ ] 01-02: Replace Anthropic configuration with OpenAI configuration and isolate provider-specific logic.
- [ ] 01-03: Validate GitHub App setup, environment loading, and webhook kickoff plumbing.

### Phase 2: OpenAI Review Execution
**Goal**: Execute review jobs from GitHub inside a sandbox using OpenAI-backed analysis.
**Depends on**: Phase 1
**Requirements**: GH-02, GH-03, EXEC-01, EXEC-02, EXEC-04
**Success Criteria** (what must be TRUE):
  1. User can trigger a review from a pull request comment.
  2. Review run checks out the pull request branch in an isolated sandbox and can inspect changed files and run bounded tooling commands.
  3. User sees a clear failure status when setup or tooling fails.
  4. User can re-run a review from GitHub after a failed or completed run.
**Plans**: 3 plans

Plans:
- [ ] 02-01: Implement review command parsing, workflow kickoff, and re-run entry points.
- [ ] 02-02: Wire sandbox checkout, repository context gathering, and bounded project tooling execution.
- [ ] 02-03: Adapt prompts and result handling for OpenAI-backed review runs and failure reporting.

### Phase 3: Findings, Suggestions, and Safe Fixes
**Goal**: Turn review results into precise GitHub feedback and safe branch updates.
**Depends on**: Phase 2
**Requirements**: GH-04, REV-01, REV-02, REV-03, FIX-01, FIX-02
**Success Criteria** (what must be TRUE):
  1. Inline review comments and suggestion blocks map to the correct changed lines.
  2. Review findings are concise and actionable instead of generic summary-only output.
  3. Approved low-risk fixes can be committed and pushed back to the pull request branch.
  4. Rejected, skipped, or blocked suggestions do not mutate the branch.
**Plans**: 4 plans

Plans:
- [ ] 03-01: Define structured review findings and GitHub comment formatting contracts.
- [ ] 03-02: Implement inline comment and suggestion mapping against the pull request diff.
- [ ] 03-03: Implement approve or skip interaction handling for suggested changes.
- [ ] 03-04: Implement safe commit and push flows with permission and guardrail checks.

### Phase 4: Skills and Reliability Hardening
**Goal**: Restore upstream extensibility and make review runs easier to debug and trust.
**Depends on**: Phase 3
**Requirements**: SKIL-01, OPS-03
**Success Criteria** (what must be TRUE):
  1. Review runs can load compatible skills from `.agents/skills/` when they exist.
  2. Operator can inspect enough review state and failure logs to debug broken or noisy runs.
  3. Long-running or broken review sessions fail predictably instead of silently stalling.
**Plans**: 3 plans

Plans:
- [ ] 04-01: Reintroduce skill discovery and loading compatibility.
- [ ] 04-02: Add review-state inspection, logging, and failure diagnostics.
- [ ] 04-03: Tighten runtime guardrails, timeouts, and noisy-review controls.

### Phase 5: Trial Readiness and Rollout Prep
**Goal**: Make the fork credible for personal trial use and documented rollout to broader users.
**Depends on**: Phase 4
**Requirements**: OPS-02, OPS-04
**Success Criteria** (what must be TRUE):
  1. Operator can deploy the app in a Vercel-first environment and complete an end-to-end validation on a real pull request.
  2. Trial and rollout docs explain setup, validation steps, and known caveats for personal and company use.
  3. The project is ready for implementation planning without more scope-definition work.
**Plans**: 2 plans

Plans:
- [ ] 05-01: Validate deployment and the end-to-end pull request review flow on a real repository.
- [ ] 05-02: Write installation, trial, and rollout guidance for personal, open-source, and company use.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Fork Foundation and Provider Boundary | 0/3 | Not started | - |
| 2. OpenAI Review Execution | 0/3 | Not started | - |
| 3. Findings, Suggestions, and Safe Fixes | 0/4 | Not started | - |
| 4. Skills and Reliability Hardening | 0/3 | Not started | - |
| 5. Trial Readiness and Rollout Prep | 0/2 | Not started | - |
