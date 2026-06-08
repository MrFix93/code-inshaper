# Inshaper — PR Review with Opencode

This project provides specialized analysis agents for code review. The agents are designed to be used with the `pr-review` primary agent, which orchestrates them for comprehensive pull request reviews.

## Usage

Start Opencode and select the `pr-review` agent, then:

- **Review a PR by number**: `Review PR #123`
- **Review current branch**: `Review the changes on this branch`
- **Review a specific file**: `Review the changes in src/auth.ts`

## Architecture

The `pr-review` agent orchestrates 8 specialized analyzer subagents in parallel:

| Agent | Prefix | Focus |
|-------|--------|-------|
| `security-analyzer` | SEC-* | Vulnerabilities, secrets, injection |
| `reliability-analyzer` | REL-* | Runtime failures, error handling |
| `quality-analyzer` | QUAL-* | Performance, readability, consistency |
| `architecture-analyzer` | ARCH-* | Structure, coupling, layers |
| `dead-code-analyzer` | DEAD-* | Unused code, imports, dependencies |
| `test-coverage-analyzer` | TEST-* | Missing tests, fragile tests |
| `dependency-analyzer` | DEP-* | Outdated/vulnerable dependencies |
| `docs-analyzer` | DOC-* | Documentation gaps, outdated comments |
| `requirements-validator` | REQ-* | Story/ticket requirements coverage |

All findings are validated by the `change-challenger` agent before being included in the review. The `requirements-validator` maps each requirement from the linked story to the actual code changes.

## Principles

- **Focus on the diff** — only review what changed
- **No nitpicks** — every finding must have concrete impact
- **Respect conventions** — follow the codebase's existing patterns
- **Be actionable** — every finding includes a specific fix
