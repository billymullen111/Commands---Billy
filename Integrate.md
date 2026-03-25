---
description: >
  Ingest reference material (docs, URLs, code examples, APIs) and apply
  it to the existing codebase. Run this AFTER /buildFromSpec to enhance
  the code with knowledge from external sources.
  Usage: /implement-rag <file|URL|directory> [...more sources]
allowed-tools: Agent, Task, Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch
---

# Implement RAG — Enhance existing code with reference material

## Input
$ARGUMENTS

## Step 1 — Verify existing codebase

Before anything, confirm there is code to work with:
- Check for source files in the project (glob for common extensions)
- Check for `docs/specs/` — if a spec exists, read it to understand
  what was already built and what the feature is supposed to do
- Check for `docs/architecture/` — if an ADR exists, read it to understand
  the component structure

If the project is EMPTY:
- Tell the user: "No existing code found. Run /buildFromSpec first to
  create the codebase, then run /implement-rag to enhance it."
- Stop.

## Step 2 — Ingest reference material

$ARGUMENTS can contain ONE OR MORE sources. For each:

**File path** (exists on disk):
- Read the file directly
- Supports any text-based format: .md, .txt, .pdf, .docx, .yaml, .yml,
  .json, .toml, .xml, .html, .csv, .rst, .adoc, and source code files
- If it's a directory, recursively read all text files in it
  (skip binary, node_modules, .git, __pycache__, vendor, dist, build)

**URL** (starts with http:// or https://):
- Fetch the page using WebFetch
- If it's documentation with multiple pages (detected from nav links,
  pagination, or sidebar), follow up to 10 linked pages to get full coverage
- If it fails, report the error and skip

**Inline text** (doesn't match file or URL):
- Use directly as reference material

For each source, extract and store the key information:
- What APIs, endpoints, SDKs, or libraries does it describe?
- What patterns, conventions, or integration approaches does it recommend?
- What constraints, gotchas, rate limits, or requirements exist?
- What code examples are provided? Preserve these EXACTLY.
- What data schemas, types, or contracts are defined?

## Step 3 — Analyse the existing codebase

Now understand what's ALREADY built:

1. Run the full stack detection (languages, frameworks, ORMs, test tools)
2. Map the directory structure — which files do what
3. Read the key source files to understand:
   - Current architecture and patterns
   - How data flows through the system
   - Where integration points exist or should exist
   - What's already implemented vs what's missing
4. If `docs/specs/` exists, cross-reference the spec against the code
   to understand the feature's intent
5. If `docs/architecture/` exists, read the ADR for component ownership

## Step 4 — Plan the integration

Based on the reference material AND the existing code, create an
integration plan. Write it to `docs/rag-integration-plan.md`:

```markdown
# RAG integration plan

## Sources ingested
- <source 1>: <one-line summary>
- <source 2>: <one-line summary>

## Existing codebase summary
- <languages/frameworks detected>
- <key components and their roles>

## Changes required

### <Change 1: descriptive title>
- **Why**: <what the reference material says needs to happen>
- **Where**: <exact files to modify or create>
- **What**: <specific code changes — new functions, API calls,
  data transformations, config, env vars, etc.>
- **Reference**: <which source and section this comes from>

### <Change 2>
...

## New dependencies (if any)
- <package>: <why it's needed, what it replaces if anything>

## New environment variables (if any)
- <VAR_NAME>: <what it's for, example value>

## Integration order
1. <which change to make first and why>
2. <second>
...
```

Present the plan to the user and ask:
> "Here's my integration plan based on the reference material.
> Should I proceed with all changes, or would you like to
> adjust the scope?"

Wait for confirmation before proceeding.

## Step 5 — Implement changes

For each change in the plan, determine the responsible agent and invoke it:

**Frontend changes** → invoke **frontend-dev** agent:
> "Read the integration plan at docs/rag-integration-plan.md.
> Implement change <N>: <title>.
> Reference material summary: <relevant excerpt from ingested source>.
> The existing code is at <file paths>. Modify it to integrate
> <specific integration>. Follow existing code patterns exactly."

**Backend changes** → invoke **backend-dev** agent:
> Same pattern — include the relevant reference material excerpt
> and point to exact files.

**Infrastructure/config changes** → invoke **devops-engineer** agent:
> Same pattern for env vars, docker changes, CI updates.

**For each agent invocation, ALWAYS include:**
- The specific change from the integration plan
- The relevant reference material (code examples, API details, constraints)
- The exact files to modify
- Instruction to match existing code patterns
- Instruction to run the linter after changes

If changes are independent, launch agents in PARALLEL.
If changes depend on each other (e.g., backend API must exist before
frontend can call it), run them SEQUENTIALLY in dependency order.

## Step 6 — Code review

Invoke the **code-reviewer** agent:
> "Review all changes made during the RAG integration.
> The integration plan is at docs/rag-integration-plan.md.
> Check that the reference material was applied correctly and
> that no existing functionality was broken."

If BLOCKING issues:
1. Route each to the responsible agent with exact file, line, and fix
2. Re-run reviewer after fixes
3. Max 3 cycles — escalate to user after that

## Step 7 — Test-fix loop

Run the iterative test cycle to validate the integration didn't break
anything and that the new functionality works:

```
iteration = 0, max = 5, passed = {}

LOOP while iteration < max:
  iteration += 1
  print("=== RAG integration test iteration {iteration}/{max} ===")

  FOR EACH stage IN [unit-tester, integration-tester, security-tester, performance-tester]:
    IF stage IN passed AND no relevant files changed: CONTINUE

    Invoke **{stage}** agent
    Read JSON report, parse status

    IF "FAIL":
      Route each failure to responsible agent with full context
      (file, line, expected, actual, suggested fix)
      Clear passed cache
      BREAK → CONTINUE outer loop

    IF "PASS": passed[stage] = true

  IF all 4 passed: BREAK

IF NOT all passed after max:
  Compile failures. Present to user.
  Ask: "Different approach, more iterations, or fix manually?"
```

## Step 8 — Update documentation

Invoke the **doc-writer** agent:
> "Update documentation to reflect the RAG integration changes.
> The integration plan is at docs/rag-integration-plan.md.
> Update README with any new setup steps, env vars, or dependencies.
> Update API docs if endpoints changed.
> Add a CHANGELOG entry."

## Step 9 — Summary

Present to the user:

```
=== RAG integration complete ===

Sources applied:
  - <source 1>: <summary of what was integrated>
  - <source 2>: <summary>

Code changes:
  - <file 1>: <what changed>
  - <file 2>: <what changed>
  ...

New dependencies: <list or "none">
New env vars: <list or "none">

Test results:
  - Unit: PASS (iteration 2)
  - Integration: PASS (iteration 3)
  - Security: PASS (iteration 1)
  - Performance: PASS (iteration 1)

Next steps:
  - <any manual steps needed, e.g., "Set STRIPE_API_KEY in .env">
  - <suggested follow-ups>
```

## Incremental usage

This command can be run MULTIPLE TIMES on the same codebase.
Each run:
- Reads the CURRENT state of the code (including previous RAG changes)
- Ingests NEW reference material
- Plans and applies ONLY what's new or different
- Tests everything again

Example workflow:
```
/buildFromSpec docs/billing-spec.md          # build the feature
/implement-rag https://stripe.com/docs/api   # integrate Stripe
/implement-rag docs/tax-rules.pdf            # add tax calculation
/implement-rag https://sendgrid.com/docs     # add email receipts
```

## Rules
- ALWAYS present the integration plan and wait for user confirmation
- NEVER delete or rewrite existing working code unless the reference
  material specifically requires a different approach
- Preserve existing patterns — integrate INTO the codebase, don't fight it
- Include relevant reference material excerpts in EVERY agent prompt
- New env vars must NEVER have real values in source — use placeholders
  and document in README / .env.example
- If the reference material contradicts the existing spec, flag it to
  the user rather than silently overriding
- Run the full test-fix loop — integrations are where bugs hide