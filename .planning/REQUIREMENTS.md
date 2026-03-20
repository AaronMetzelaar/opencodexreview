# Requirements: OpenCodexReview

**Defined:** 2026-03-19
**Core Value:** Deliver the same practical, on-demand PR review experience as OpenReview, while proving that the agent layer can run well on OpenAI models instead of Anthropic.

## v1 Requirements

### GitHub Integration

- [ ] **GH-01**: Operator can install and configure the GitHub App for a repository that should receive reviews.
- [ ] **GH-02**: User can trigger a review from a pull request comment without leaving GitHub.
- [ ] **GH-03**: User can re-run a review from GitHub after a failed or completed run.
- [ ] **GH-04**: User can approve or skip suggested changes through the GitHub interaction flow used by the bot.

### Review Execution

- [ ] **EXEC-01**: Review run checks out the pull request branch inside an isolated sandbox.
- [ ] **EXEC-02**: Review run can inspect changed files and execute bounded project tooling commands.
- [ ] **EXEC-03**: Review run uses OpenAI as the model provider instead of Anthropic.
- [ ] **EXEC-04**: User receives a clear failure status in GitHub when review setup or tooling execution cannot complete.

### Review Output

- [ ] **REV-01**: User receives inline review comments that map to relevant changed lines in the pull request.
- [ ] **REV-02**: User receives concise, actionable findings instead of generic summary-only feedback.
- [ ] **REV-03**: User receives suggestion blocks for low-risk fixes when the bot has a concrete code change to propose.

### Change Application

- [ ] **FIX-01**: Approved low-risk fixes can be committed and pushed back to the pull request branch.
- [ ] **FIX-02**: Bot does not push changes when a suggestion is skipped, rejected, or blocked by permissions.

### Skills and Operations

- [ ] **SKIL-01**: Review run can load compatible review skills from `.agents/skills/` when they are present.
- [ ] **OPS-01**: Operator can configure required GitHub, OpenAI, and runtime environment variables without changing application code.
- [ ] **OPS-02**: Operator can deploy the app in a Vercel-first setup and complete an end-to-end validation on a real pull request.
- [ ] **OPS-03**: Operator can inspect review state and failure logs to debug a broken or noisy run.
- [ ] **OPS-04**: Operator can follow a documented trial and rollout guide for personal, open-source, or company use.

## v2 Requirements

### Runtime Evolution

- **CODX-01**: Review engine can run through a more Codex-native agent loop instead of the parity-focused v1 orchestration.
- **MULTI-01**: Operator can choose among multiple model providers for review execution.

### Platform Expansion

- **HOST-01**: Operator can run the system outside the Vercel-first deployment model.
- **SCM-01**: Operator can use the review bot on source-control platforms beyond GitHub.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Full runtime redesign before parity | Would blur whether failures come from the model migration or architecture churn |
| Large autonomous refactors | Too much trust and safety surface for the first release |
| Non-GitHub provider support | Not required to validate the core product thesis |
| Broad multi-provider abstraction in v1 | Adds complexity before the OpenAI path is proven |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| GH-01 | Phase 1 | Pending |
| GH-02 | Phase 2 | Pending |
| GH-03 | Phase 2 | Pending |
| GH-04 | Phase 3 | Pending |
| EXEC-01 | Phase 2 | Pending |
| EXEC-02 | Phase 2 | Pending |
| EXEC-03 | Phase 1 | Pending |
| EXEC-04 | Phase 2 | Pending |
| REV-01 | Phase 3 | Pending |
| REV-02 | Phase 3 | Pending |
| REV-03 | Phase 3 | Pending |
| FIX-01 | Phase 3 | Pending |
| FIX-02 | Phase 3 | Pending |
| SKIL-01 | Phase 4 | Pending |
| OPS-01 | Phase 1 | Pending |
| OPS-02 | Phase 5 | Pending |
| OPS-03 | Phase 4 | Pending |
| OPS-04 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 18 total
- Mapped to phases: 18
- Unmapped: 0

---
*Requirements defined: 2026-03-19*
*Last updated: 2026-03-20 after roadmap creation*
