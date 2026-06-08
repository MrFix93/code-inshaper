# code-inshaper

AI-powered PR review using specialized subagents. A central orchestrator runs 8+ analyzers in parallel — each focused on a specific concern — then validates every finding with an independent challenger before presenting it.

Works with **Claude Code** (`.claude/agents/`) and **OpenCode** (`.opencode/agents/`).

## How it works

```
PR diff
  │
  ▼
pr-review (orchestrator)
  │
  ├── codebase-discovery   builds a profile of the repo's conventions
  │
  ├── security-analyzer    SEC-*  vulnerabilities, secrets, injection
  ├── reliability-analyzer REL-*  runtime failures, error handling
  ├── quality-analyzer     QUAL-* performance, readability, consistency
  ├── architecture-analyzer ARCH-* structure, coupling, layer violations
  ├── dead-code-analyzer   DEAD-* unused code, imports, dependencies
  ├── test-coverage-analyzer TEST-* missing or fragile tests
  ├── dependency-analyzer  DEP-*  outdated or vulnerable dependencies
  ├── docs-analyzer        DOC-*  documentation gaps
  └── requirements-validator REQ-* story/ticket coverage
        │
        ▼
  change-challenger        rejects nitpicks and false positives
        │
        ▼
  Insight Cards            one finding at a time, ranked by impact
```

## Usage

### Claude Code

Open any project in Claude Code and start a chat with the `pr-review` agent:

```
Review PR #42
```

```
Review the changes on this branch
```

### OpenCode

Set `code-inshaper` as your working directory, or copy the `.opencode/agents/` folder into your project:

```
opencode
```

OpenCode will use `pr-review` as the default agent (configured in `opencode.json`).

## Agents

| Agent | Prefix | Focus |
|---|---|---|
| `pr-review` | — | Orchestrator — runs all analyzers, presents findings |
| `codebase-discovery` | — | Builds a reusable profile of the codebase |
| `security-analyzer` | SEC-* | Vulnerabilities, secrets, injection |
| `reliability-analyzer` | REL-* | Runtime failures, error handling |
| `quality-analyzer` | QUAL-* | Performance, readability, consistency |
| `architecture-analyzer` | ARCH-* | Structure, coupling, layer violations |
| `dead-code-analyzer` | DEAD-* | Unused code, imports, dependencies |
| `test-coverage-analyzer` | TEST-* | Missing or fragile tests |
| `dependency-analyzer` | DEP-* | Outdated or vulnerable dependencies |
| `docs-analyzer` | DOC-* | Documentation gaps, outdated comments |
| `requirements-validator` | REQ-* | Story/ticket requirement coverage |
| `change-challenger` | — | Validates findings, rejects nitpicks |

## Principles

- **Focus on the diff** — only review what changed, not the entire codebase
- **No nitpicks** — every finding must have a concrete impact
- **Respect conventions** — follow the codebase's existing patterns, don't impose new ones
- **Be actionable** — every finding includes a specific suggested fix
- **Proportional** — small PRs get lighter reviews than large ones

## The `.inshaper/` folder

The `codebase-discovery` agent writes a reusable profile of your repo to `.inshaper/profile.md`. This is gitignored by default — it's a local cache that avoids re-analyzing the same codebase on every review.

## License

MIT
