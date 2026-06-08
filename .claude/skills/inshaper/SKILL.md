---
name: inshaper
description: Analyze your codebase, find improvements, validate with tests and an independent challenger, and present them one by one. Your codebase, back in shape — one step at a time.
disable-model-invocation: true
user-invocable: true
allowed-tools: Read, Grep, Bash, Glob, Write, Edit, Agent, WebFetch, WebSearch
---

# Inshaper — Your codebase, back in shape. One step at a time.

## Full Workflow

### Phase 1: Discovery

1. Check if `.inshaper/profile.md` exists and is recent (less than 7 days old).
   - If yes: read it and ask the user if they want to re-run discovery or use the existing profile.
   - If no: run the discovery agent.

2. Launch the `codebase-discovery` agent:
   ```
   Agent(subagent_type="general-purpose", prompt="<contents of .claude/agents/codebase-discovery.md>\n\nAnalyze this codebase and produce the Codebase Profile.")
   ```

3. The discovery agent will **ask the user about external documentation**. Wait for their response before proceeding.

4. Save the resulting profile to `.inshaper/profile.md`.

### Phase 2: Analysis (Parallel)

Launch **all 8 analyzer agents in parallel**, each receiving the Codebase Profile as context:

```
Agent(subagent_type="general-purpose", prompt="<agent instructions>\n\nCodebase Profile:\n<profile contents>\n\nScan the codebase and produce findings.")
```

The 8 analyzers:
1. `security-analyzer` → SEC-* findings
2. `reliability-analyzer` → REL-* findings
3. `dead-code-analyzer` → DEAD-* findings
4. `quality-analyzer` → QUAL-* findings
5. `architecture-analyzer` → ARCH-* findings
6. `test-coverage-analyzer` → TEST-* findings
7. `dependency-analyzer` → DEP-* findings
8. `docs-analyzer` → DOC-* findings

Collect all findings from all agents.

### Phase 3: Ranking

Rank all findings using this formula:

**Score = severity_weight × blast_radius_weight × effort_inverse_weight**

| Factor | Values |
|--------|--------|
| Severity | critical=4, high=3, medium=2, low=1 |
| Blast radius | wide=3, moderate=2, narrow=1 |
| Effort inverse | minimal=4, small=3, medium=2, large=1 |

Sort findings by score descending. This prioritizes high-severity, wide-impact, low-effort changes first.

Group findings by file where possible — if multiple findings affect the same file, present them together.

### Phase 4: Validation (per finding)

For each finding, in ranked order:

#### 4a. Test Validation

1. Apply the proposed change to the file(s)
2. Run the test command from the Codebase Profile
3. Record test results:
   - Tests pass → proceed to 4b
   - Tests fail → attempt to fix the change. If still failing, mark as `test-failed` and skip
   - No tests exist → note "no tests" and proceed to 4b

#### 4b. Challenge Validation

1. Launch the `change-challenger` agent with:
   - The proposed change (before/after)
   - The Codebase Profile
   - The test results
   - The analyzer's reasoning

2. The challenger produces a verdict: `APPROVED` or `REJECTED`

3. If `REJECTED`:
   - Revert the change
   - Log to `.inshaper/rejected.json` with the challenger's reasoning
   - Move to the next finding

4. If `APPROVED`:
   - Keep the change applied (staged but not committed)
   - Move to Phase 5

### Phase 5: Presentation

Present each approved finding as an **Insight Card**:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  {severity_icon} {SEVERITY} IMPACT              {n} of {total}
  {test_status}  {challenger_status}

  {title}

  {description — 2-3 sentences explaining the problem and why it matters,
   in the context of THIS codebase}

  WHY THIS MATTERS
  {Contextual explanation: how often this code path runs,
   how many users it affects, what breaks if it fails}

  BEFORE  {file}:{line}
  │ {original code}

  AFTER
  │ {proposed code}

  Files: {count}  |  Lines: +{added} -{removed}  |  Tests: {status}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [a] Accept & commit   [s] Skip   [e] Explain more
  [d] Full diff         [q] Question
```

Severity icons:
- critical: `🔴 CRITICAL`
- high: `🟠 HIGH`
- medium: `🔶 MEDIUM`
- low: `🔵 LOW`

Test status: `✅ Tests passing` or `⚠️ No tests` or `❌ Tests failing`
Challenger status: `✅ Challenger approved` with confidence level

### User Actions

**[a] Accept & commit**
1. Stage the changed files
2. Commit with this format:
```
inshaper: {descriptive title}

- {bullet point description of what changed}
- {why it was changed}

Category: {category}
Impact: {severity}
Challenger: approved (confidence: {confidence})
```
3. Show the next finding

**[s] Skip**
1. Revert the change
2. Record as skipped in `.inshaper/session.json`
3. Show the next finding

**[e] Explain more**
Enter explain mode (see below)

**[d] Full diff**
Show the complete `git diff` of the change

**[q] Question**
Let the user ask a question about the change, answer it, then re-show the action options

### Explain Mode ([e])

When the user chooses `[e]`, generate an expanded explanation:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  EXPLAIN: {title}

  {IST/SOLL diagram — see diagram rules below}

  BEST PRACTICE
  {Fetch documentation via Context7 MCP for the relevant
   library/framework. Show the relevant best practice quote.}

  EXAMPLES IN YOUR CODEBASE
  {Find places where the codebase already does this correctly.
   List 2-4 file:line references.}

  DOCUMENTATION
  {Links to relevant documentation:
   - Official library docs
   - Language/framework guides
   - OWASP or other standards if security-related}

  WHY THE CHALLENGER APPROVED THIS
  "{The challenger's reasoning quote}"
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [a] Accept & commit   [s] Skip   [← Back]
```

#### Ist vs Soll Diagrams

Generate an ASCII/Unicode diagram showing the current state (IST) vs proposed state (SOLL) when the change involves:

| Change type | Diagram type |
|-------------|-------------|
| Data flow change | Flow diagram with arrows (ist: unsafe path, soll: validated path) |
| Architecture change | Component diagram (ist: tight coupling, soll: loose coupling) |
| Error handling | Decision tree (ist: crash, soll: graceful handling) |
| Performance | Sequence diagram (ist: N+1 queries, soll: batched query) |
| Dependency cleanup | Dependency graph (ist: unused nodes, soll: cleaned up) |
| Circular dependency | Dependency graph (ist: cycle, soll: broken with interface) |

**Do NOT generate diagrams** for simple one-liner fixes (naming, typos, simple replacements).

#### Context7 Integration for Explain Mode

When entering explain mode:

1. Identify the library/framework relevant to the change
2. Call `mcp__context7__resolve-library-id` with the library name
3. Call `mcp__context7__get-library-docs` with a topic query relevant to the change
4. Include the best practice quote from the documentation

If Context7 is not available, use your own knowledge but note "Documentation sourced from built-in knowledge — consider configuring Context7 MCP for live documentation."

### Session Persistence

Maintain `.inshaper/session.json` throughout the run:

```json
{
  "started_at": "ISO timestamp",
  "profile_used": ".inshaper/profile.md",
  "total_findings": 0,
  "findings_after_challenge": 0,
  "presented": 0,
  "accepted": 0,
  "skipped": 0,
  "current_index": 0,
  "findings": [
    {
      "id": "SEC-1",
      "title": "...",
      "status": "accepted | skipped | pending",
      "commit_hash": "abc123 (if accepted)"
    }
  ]
}
```

Maintain `.inshaper/rejected.json` for challenger rejections:

```json
{
  "rejections": [
    {
      "id": "QUAL-3",
      "title": "...",
      "analyzer": "quality",
      "challenger_verdict": {
        "reasoning": "...",
        "convention_check": "...",
        "concerns": []
      },
      "rejected_at": "ISO timestamp"
    }
  ]
}
```

### .gitignore

At the start of a run, ensure `.inshaper/` is in `.gitignore`. If `.gitignore` doesn't exist, create it. If it exists but doesn't contain `.inshaper/`, append it.

### End of Session

When all findings have been presented (or the user quits):

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  INSHAPER SESSION COMPLETE

  Findings analyzed:  {total}
  Challenger approved: {approved} ({rejected} rejected)
  Presented:          {presented}
  Accepted:           {accepted} commits
  Skipped:            {skipped}

  Rejected changes logged in .inshaper/rejected.json
  Run /inshaper again to re-analyze.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Important Rules

1. **One at a time**: Never present multiple findings at once. One Insight Card → one user decision → next card.
2. **Always revert on skip**: If the user skips, make sure the change is fully reverted before showing the next finding.
3. **Always revert on reject**: If the challenger rejects, revert before moving on.
4. **Tests before challenger**: Always run tests first. A failing test means the challenger doesn't even need to review.
5. **Respect the profile**: All changes must be consistent with the Codebase Profile conventions.
6. **Clean commits**: Each accepted change is its own commit with a clear message.
7. **No surprises**: Never apply changes that weren't shown to the user. The Insight Card must accurately represent the change.
8. **Context7 is optional**: If Context7 MCP is not configured, the tool still works — it just uses built-in knowledge for best practices.
