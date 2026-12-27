# Sona — Agent Guidelines

## 1. Project Overview

Sona is a real-time voice translation and AI meeting
assistant designed to remove language barriers without
requiring other meeting participants to install additional
software.

Core objectives:

- Real-time bilingual subtitles.
- Push-to-talk voice translation.
- Cross-lingual voice preservation.
- Virtual microphone integration.
- Platform-independent meeting assistance.
- Privacy-conscious meeting intelligence.

Initial scope:

- macOS first. Windows is a later target.
- Vietnamese and English.
- Zoom and Google Meet.

## 2. Development Philosophy

- Validate before implementation.
- Prefer simplicity over unnecessary abstraction.
- Optimize for a solo developer.
- Build incrementally with measurable outcomes.
- Avoid premature optimization.
- Do not introduce speculative features.
- Prefer existing reliable solutions over reinventing them.
- Keep changes small, focused, and reversible.

## 3. Current Development Phase

Phase: Technical Feasibility & Research.

The technology stack is not finalized.

Before committing to a technology:

- Validate technical feasibility.
- Evaluate latency and resource consumption.
- Evaluate licensing and commercial limitations.
- Evaluate privacy implications.
- Evaluate operational costs.

Do not assume that a technology works solely because
its documentation claims support.

## 4. Research and Proof of Concept

Every proof of concept must define:

- Objective.
- Hypothesis.
- Test environment.
- Success criteria.
- Reproduction steps.
- Actual results.
- Known limitations.
- Conclusion.

Use the following result classifications:

- PASS: Acceptance criteria have been verified.
- FAIL: Acceptance criteria have not been met.
- BLOCKED: External dependencies prevent verification.
- INCONCLUSIVE: Evidence is insufficient.

Never fabricate benchmark results or test evidence.

Keep experimental code isolated from production code.
Use docs/PROPOSAL.md for the test plan. Report only sanitized
results in public issues; keep raw audio and logs out of GitHub.

## 5. Architecture Principles

- Prefer a modular monolith.
- Avoid microservices unless justified by evidence.
- Keep audio processing independent from the UI.
- Keep AI providers replaceable.
- Separate platform-specific implementations.
- Avoid unnecessary infrastructure.
- Prefer local processing when practical.

Do not finalize architecture before critical technical
risks have been validated.

## 6. Audio and Translation Requirements

- Prevent original microphone audio leakage.
- Prevent audio feedback loops.
- Never automatically fall back to the physical
  microphone when translation fails.
- Support immediate cancellation of generated speech.
- Preserve meaning, negation, numbers, and deadlines.
- Do not introduce commitments not present in the
  original speech.

Performance targets for validation:

- Interim subtitle latency: <= 1 second.
- Translated speech onset: <= 2 seconds for at least
  90% of short utterances.
- Original audio leakage: zero observed in test cases.

Measure end-to-end latency at the receiving device.
These are targets, not verified capabilities.

## 7. Privacy and Security

- Never commit secrets, API keys, or credentials.
- Never commit personal voice samples or private
  meeting recordings.
- Use synthetic or explicitly authorized test data.
- Obtain explicit consent before voice cloning.
- Do not persist meeting audio by default.
- Do not send private audio to external services
  without explicit authorization.
- Avoid logging sensitive meeting content.
- Provide deletion mechanisms for personal data.

## 8. Coding Standards

- Follow existing project conventions.
- Respect .editorconfig and .gitignore.
- Use descriptive names.
- Prefer readable code over clever implementations.
- Keep dependencies minimal.
- Handle errors explicitly.
- Avoid unrelated refactoring.
- Do not introduce new runtime dependencies without
  justification.

## 9. Testing and Verification

- Verify changes before reporting completion.
- Run relevant build and test commands when available.
- Test failure paths and edge cases.
- Distinguish executed tests from proposed tests.
- Report blockers and unverified assumptions.
- Never claim success without supporting evidence.

For audio-related changes, consider:

- Microphone disconnection.
- Audio device switching.
- Network interruption.
- Translation failure.
- Concurrent speech.
- Audio feedback.
- Cancellation.
- Long-running sessions.

## 10. Documentation

- Keep documentation concise and actionable.
- Update documentation when behavior changes.
- Avoid duplicating information across documents.
- Create new documents only when necessary.
- Record important technical decisions and trade-offs.
- Use English for public project documentation.

## 11. Git Workflow

Branch naming:

- `feat/<name>`
- `fix/<name>`
- `research/<name>`
- `poc/<name>`
- `docs/<name>`
- `chore/<name>`
- `refactor/<name>`
- `test/<name>`

Follow Conventional Commits.

- Never commit without explicit instruction.
- Never push without explicit instruction.
- Never perform destructive Git operations.
- Never overwrite unrelated user changes.
- Reference related GitHub issues when applicable.

## 12. Pull request requirements

Use `.github/PULL_REQUEST_TEMPLATE.md`. Before requesting review:

1. Use a Conventional Commit title, for example `feat(ui): add caption overlay`.
   Match the title type to its required labels:

   | Type | Required labels |
   | --- | --- |
   | `feat` | `feature` |
   | `fix` | `bug` |
   | `docs` | `documentation` |
   | `research` | `research` |
   | `poc` | `poc` and `research` |
   | `chore`, `refactor`, `test` | Same as the type |

2. Assign the owner (yourself for solo work), set the milestone and add
   every relevant label, including `ui` and/or `architecture` where applicable.
   Use the active project board if one exists. Request an appropriate review
   when available; do not claim that automated feedback is human approval.
3. Use `Closes #N` only for work completed by the merge. Use `Refs #N` for
   related research that should stay open. If no issue is appropriate, write
   `No issue: <specific reason>`. Do not invent tracker links.
4. Select the impact checkboxes truthfully. Include evidence **in the PR body**:
   - **UI:** embed a screenshot of the real rendered change using Markdown
     image syntax. For an existing screen, show before and after. For a new
     screen, show the result. Identify the device and state. A mockup,
     code sample or screenshot of GitHub settings is not UI evidence.
   - **Architecture:** include an editable fenced `mermaid` diagram. Show
     components, data flow and relevant failure paths. Label proposed designs
     as proposed and preview the diagram on GitHub. A link alone is not enough.
   - Include both for mixed changes. Select Neither only if neither applies.
     Keep the PR in draft if required evidence is not yet available.
5. Use fictional data. Redact personal information, tokens and private meeting
   content **before** upload. Summarize checks run and limitations.
6. Re-read PR metadata, rendered body and checks after creating or editing it.
   Fix gaps or report blockers; do not merge without explicit approval.

## 13. Definition of Done

A task is complete when:

- Acceptance criteria are satisfied.
- Relevant tests have been executed.
- Changes have been reviewed as required.
- No unresolved critical issues remain.
- Documentation is updated when necessary.
- Known limitations are documented.
- No sensitive data is introduced.
