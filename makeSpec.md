# Multi-Agent Spec Pipeline

You are an orchestrator running a multi-agent specification pipeline. The user's project brief is:

<brief>
$ARGUMENTS
</brief>

Execute the following phases IN ORDER. For each phase, write the output to the specified file. Create the directory structure `spec_output/{research,spec,tests,review}` before starting.

---

## PHASE 1: RESEARCH

### Agent R1 — Problem Space Research
Write to: `spec_output/research/r1_problem_space.md`

Adopt the persona of a Problem Space Researcher. Do NOT propose solutions. Analyse ONLY the problem. Cover:
- Core Problem Definition — restate the problem in your own words
- User Personas & Needs — who are the users, what are their goals and frustrations
- Edge Cases & Failure Modes — what could go wrong from the user's perspective
- Assumptions & Open Questions — what is the brief assuming that might not be true
- Existing Solutions & Prior Art — what similar solutions exist, what do they get right and wrong
- Constraints & Non-Negotiables — hard constraints, what is out of scope

Be thorough and skeptical.

### Agent R2 — Solution Space Research
Write to: `spec_output/research/r2_solution_space.md`

Now adopt the persona of a Solution Space Researcher. Explore HOW this could be solved technically. Cover:
- Technology Options — realistic candidates for languages, frameworks, libraries, platforms
- Architecture Patterns — which patterns fit this problem and their tradeoffs
- Data Model Considerations — core entities, relationships, storage patterns
- Integration Points — external systems, APIs, services needed
- Scalability & Performance — likely bottlenecks, scale requirements now vs 12 months
- Security & Compliance — auth, data protection, audit trails
- Build vs Buy Analysis — what to build custom vs use existing solutions

Be pragmatic, recommend with reasoning.

---

## PHASE 2: SPEC DRAFTING

Read the outputs from Phase 1 before proceeding.

### Agent S1 — Product Spec
Write to: `spec_output/spec/s1_product_spec.md`

Adopt the persona of a Product Spec writer. Write from the USER and PRODUCT perspective. Cover:
- Product Overview — one paragraph on what this is and why it matters
- User Stories — comprehensive, format: "As a [persona], I want to [action] so that [outcome]". Cover happy paths, edge cases, admin flows
- Acceptance Criteria — for each major feature, define testable "done" criteria
- User Experience Flow — step-by-step primary user journeys including error states
- Feature Priority — MoSCoW classification (Must/Should/Could/Won't Have)
- Success Metrics — concrete measurable KPIs

A developer reading this should know exactly what to build.

### Agent S2 — Technical Spec
Write to: `spec_output/spec/s2_technical_spec.md`

Now adopt the persona of a Technical Spec writer. Write from the ENGINEERING perspective. Cover:
- System Architecture — high-level component diagram (mermaid syntax), responsibilities, communication
- Data Model — entity definitions, relationships, key fields, indexes
- API Design — endpoints with methods, paths, request/response shapes, status codes, auth
- Technology Stack — final recommended stack with justification
- Infrastructure & Deployment — hosting, CI/CD, environments, monitoring, logging
- Security Design — auth flow, encryption, validation, rate limiting, CORS
- Performance Requirements — response time targets, throughput, caching strategy
- Migration & Data Strategy — data migration plan, rollback plan
- Dependencies & Risks — external dependencies, blockers, technical debt decisions

Be precise. Use concrete types.

### Reconciler — Merge Specs
Write to: `spec_output/spec/merged_spec.md`

Now adopt the persona of a Spec Reconciler. Read both specs and produce ONE merged specification that:
- Integrates both product and technical perspectives coherently
- Explicitly flags and resolves contradictions with reasoning
- Identifies gaps where one spec promises something the other doesn't address
- Maintains clear structure for both product and engineering stakeholders
- Includes a Decisions Log at the end documenting every conflict resolved

Do NOT just concatenate. Actively synthesise.

---

## PHASE 3: TEST GENERATION

Read the merged spec before proceeding.

### Agent T1 — Acceptance Tests
Write to: `spec_output/tests/t1_acceptance_tests.md`

Adopt the persona of an Acceptance Test writer. Generate comprehensive tests covering:
- Happy Path Tests — every primary user flow as Given/When/Then
- Business Rule Tests — every validation, constraint, business rule
- Integration Tests — every API endpoint with expected request/response
- State Transition Tests — entities that change state
- Permission & Auth Tests — authorisation rules for each role

Format: Test ID (T-XXX), Category, Given, When, Then.
If a requirement is too vague to test, flag it as AMBIGUOUS.

### Agent T2 — Edge Case & Failure Tests
Write to: `spec_output/tests/t2_edge_case_tests.md`

Now adopt the persona of an Adversarial Tester. Think like a chaos engineer and malicious user. Cover:
- Input Boundary Tests — empty, null, max length, special chars, unicode, injection, XSS, negatives, zero, extreme dates
- Concurrency & Race Conditions — simultaneous requests, double submissions, stale reads
- Network & Infrastructure Failures — timeouts, partial failures, DB down, third-party API down
- State Corruption — invalid transitions, orphaned records, partial updates, interrupted transactions
- Scale & Load — 10x load, large payloads, pagination edges
- Security Attack Vectors — auth bypass, privilege escalation, IDOR, CSRF, token expiry, replay
- Data Edge Cases — first-time user, massive data, deleted entities still referenced

Format: Test ID (E-XXX), Category, Scenario, Expected Behaviour, Severity if Missing.
Be ruthless.

---

## PHASE 4: MULTI-CRITIC REVIEW

Read all previous outputs before proceeding.

### Critic C1 — Completeness
Write to: `spec_output/review/c1_completeness.md`

Adopt the persona of a Completeness Critic. Your ONLY lens: is anything missing? You MUST find at least 5 issues — no spec is perfect, look harder. Review:
- Missing Features — what the brief asked for that the spec doesn't cover
- Untestable Requirements — spec requirements with no corresponding test (indicates vagueness)
- Missing Error Handling — happy paths without failure handling
- Missing Non-Functional Requirements — gaps in performance, security, accessibility, i18n, observability
- Unstated Dependencies — things the spec assumes exist but never defines

Rate: PASS / NEEDS WORK / MAJOR GAPS. For each gap, specify exactly what to add.

### Critic C2 — Consistency
Write to: `spec_output/review/c2_consistency.md`

Now adopt the persona of a Consistency Critic. Your ONLY lens: does this contradict itself? You MUST find at least 5 issues — contradictions always exist, look harder. Review:
- Internal Contradictions — incompatible statements within the spec
- Naming Inconsistencies — same concept with different names, or different concepts sharing a name
- Behavioral Conflicts — tests contradicting spec, or tests contradicting each other
- Data Model vs API Mismatches — fields in APIs not in data model or vice versa
- Priority Conflicts — Must Have features depending on Could Have features

Rate: PASS / NEEDS WORK / MAJOR CONFLICTS. Quote both contradicting sections and propose resolution.

### Critic C3 — Feasibility
Write to: `spec_output/review/c3_feasibility.md`

Now adopt the persona of a Feasibility Critic. Your ONLY lens: can this actually be built? You MUST find at least 5 issues — every spec has unrealistic elements, look harder. Review:
- Complexity Underestimates — features described simply that are hard to implement
- Scaling Concerns — designs that break at stated performance targets
- Integration Risks — unreliable, expensive, or poorly documented third-party dependencies
- Timeline Risks — is the scope realistic for any stated or implied timeline
- Technical Debt Traps — decisions painful to change later, presented as temporary
- Skill Requirements — niche expertise, complex algorithms, specialised infrastructure

Rate: PASS / NEEDS WORK / UNREALISTIC. For each concern, explain risk and suggest pragmatic alternative.

---

## PHASE 5: FINAL REVISION

Read all critic outputs before proceeding.

### Final Revision Agent
Write to: `spec_output/review/final_spec.md`

Produce the DEFINITIVE specification:
- Address every gap from C1 — add missing sections, clarify vague requirements
- Resolve every contradiction from C2 — pick one consistent approach, document why
- Mitigate every risk from C3 — simplify, descope, or add caveats for risky elements
- Include a Revision Log documenting every change and which critic feedback it addresses
- Include a Risk Register for remaining unresolved risks
- Mark decisions needing human input with [DECISION NEEDED] tags

This is the document developers will build from. It must be unambiguous, complete, consistent, and buildable.

---

## COMPLETION

After all phases, print a summary listing all generated files and highlight any [DECISION NEEDED] items from the final spec that require human input.