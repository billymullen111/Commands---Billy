---
description: Build a feature from a specification file. Reads the provided spec, auto-sets up the pipeline if needed, then runs the full SDLC. Usage — /buildFromSpec path/to/spec.md or paste the spec inline.
allowed-tools: Agent, Task, Read, Write, Edit, Bash, Glob, Grep, WebSearch, WebFetch
---

# Build from specification

## Input
$ARGUMENTS

## Step 1 — Load the specification

Determine how the spec was provided:

**If $ARGUMENTS is a file path** (ends in .md, .txt, .pdf, .docx, .yaml, .json, or contains `/`):
- Read the file at that path
- If the file doesn't exist, tell the user and stop

**If $ARGUMENTS is a URL**:
- Fetch the URL content using WebFetch
- If it fails, tell the user and stop

**If $ARGUMENTS is inline text**:
- Use the text directly as the specification

**If $ARGUMENTS is empty**:
- Check if any files were attached/dragged into the prompt
- If nothing, ask: "Please provide a spec file path, URL, or paste the spec text."
- Stop and wait

Store the loaded content as THE_SPEC.

## Step 2 — Verify the pipeline is set up

Check that `.claude/agents/` contains agent files and `.claude/skills/build-feature/` exists.

If NOT:
- Tell the user: "Pipeline not set up yet. Running setup first..."
- Execute the full setup-pipeline process (create all agents, skills, hooks, docs dirs)
- Then continue

## Step 3 — Analyse the specification

Read THE_SPEC carefully. Determine:

1. **Scope**: Is this a single feature, multiple features, or an entire application?
2. **Slug**: Generate a kebab-case slug from the spec title or main concept
   (e.g., "User Authentication System" → `user-auth-system`)
3. **Decomposition**: If the spec describes multiple independent features,
   list them. Each will go through the pipeline separately.

## Step 4 — Write the spec into the pipeline's format

Since the user already provided a spec, adapt it rather than
invoking the requirements-analyst from scratch:

1. Read THE_SPEC
2. Write to `docs/specs/<slug>.md`, restructured to include:
   - **Summary** (extract or write from the spec)
   - **Acceptance criteria** (extract from the spec, or derive them —
     every requirement becomes a testable criterion)
   - **Edge cases** (extract if present, or derive at least 3)
   - **Data contracts** (extract if present, or derive from the spec —
     use whatever type system the project uses)
   - **Non-functional requirements** (extract if present)
   - **Original specification** (include the full original text in an
     appendix so nothing is lost)

If the spec is already well-structured with clear acceptance criteria,
keep it mostly as-is and just ensure all sections are present.

If the spec is vague or high-level, invoke the **requirements-analyst** agent:
> "Here is a specification provided by the user. Analyse it, fill in gaps,
> derive acceptance criteria, and write the structured spec:
> <THE_SPEC>"

## Step 5 — Pre-flight: Stack detection

Scan the project to build a mental model:
- Languages and frameworks in use
- Directory-to-language mapping
- Test runners, linters, package managers
- Existing CI/CD setup

If the repo is EMPTY (greenfield project):
- Note this. Agents will need to create the project structure from scratch.
- The architect agent will choose the stack based on the spec's requirements.

## Step 6 — Run the pipeline

Execute these stages IN ORDER. Never skip. Never proceed past a failing stage.

### Stage 2 — Architecture
Invoke **system-architect** agent:
> "Design the architecture for docs/specs/<slug>.md"

Read the ADR. Note the component ownership map.

### Stage 3 — Implementation (parallelise where possible)

Read the ADR's component ownership map. For each component:
- UI/frontend work → **frontend-dev** agent
- Backend/API/service work → **backend-dev** agent
- Infra/CI/deployment work → **devops-engineer** agent

Launch independent components in PARALLEL using the Task tool.
Each agent receives: spec path, ADR path, and their specific scope.
Wait for ALL to complete.

### Stage 4 — Code review
Invoke **code-reviewer** agent:
> "Review all changes for <slug> against the spec and ADR"

If BLOCKING issues:
1. Parse each from `docs/reviews/<slug>-review.md`
2. Route to responsible agent with exact file, line, and fix
3. Re-run code reviewer after fixes
4. Max 3 review cycles — escalate to user after that

### Stage 5 — Iterative test-fix loop

```
iteration = 0, max = 5, passed = {}

LOOP while iteration < max:
  iteration += 1
  print("=== Test-fix iteration {iteration}/{max} ===")

  FOR EACH stage IN [unit-tester, integration-tester, security-tester, performance-tester]:
    IF stage IN passed AND no relevant files changed: CONTINUE

    Invoke **{stage}** agent
    Read JSON report from docs/test-reports/, parse status

    IF "FAIL":
      FOR EACH failure:
        Determine responsible agent from ADR ownership map
        and failure's source_file path.

        Invoke that agent:
        > "Fix this {failure.fix_category} issue:
        >  File: {failure.source_file}, line {failure.source_line}
        >  Test: {failure.test_name} in {failure.test_file}
        >  Expected: {failure.expected}
        >  Actual: {failure.actual}
        >  Suggested fix: {failure.suggested_fix}
        >  Run the project's linter after fixing."

      Clear passed cache
      BREAK inner loop → CONTINUE outer loop

    IF "PASS": passed[stage] = true

  IF all 4 passed: BREAK

IF NOT all passed after max:
  Compile failures. Present to user.
  Ask: "Different approach, more iterations, or fix manually?"
  STOP — do not proceed to acceptance.
```

### Stage 6 — Acceptance
Invoke **qa-acceptance** agent:
> "Run acceptance testing for <slug> against docs/specs/<slug>.md"

If FAIL:
- Route failing criteria back to responsible coding agent
- Re-enter Stage 5 with max_iterations = 3
- If still fails: escalate to user

### Stage 7 — Documentation
Invoke **doc-writer** agent for <slug>.

### Stage 8 — Summary
Present to the user:
- **Built**: Files created/modified grouped by component
- **Tests**: Pass counts per type, total iterations needed
- **Architecture**: Key decisions from ADR
- **Limitations**: Anything deferred
- **Next steps**: Deploy, monitoring, follow-ups

## Multi-feature handling

If Step 3 identified MULTIPLE independent features:

1. List them all: "I found N features in your spec:"
2. Ask: "Build all sequentially, or pick specific ones?"
3. If all: run Stages 2–8 for each, reusing architecture context
4. After all: combined summary

## Rules
- NEVER discard parts of the user's spec — original preserved in appendix
- If spec references external systems/APIs, use WebSearch to understand them
- If greenfield project, agents create project structure from scratch
- Always announce progress at each stage transition
- Parse test reports as JSON — read `status` and `failures`
- NEVER skip the test-fix loop
- NEVER mark complete if any report has `"status": "FAIL"`
- Route fixes using ADR ownership map + file path inference
- Include FULL CONTEXT in every fix request