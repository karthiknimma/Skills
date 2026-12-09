# On-Site Coding Assessment: "Slice, Verify, Harden"

A general 2-hour playbook for on-site build assessments.

## Core Mental Model

Never build horizontally (e.g., 45 minutes on the database schema, 45 minutes on backend services, then no time left to wire the endpoint or UI). Build **thin vertical slices**: get a minimal end-to-end path working in the first 35 minutes, then expand outward.

## Time Budget

| Phase | Window | Goal |
|-------|--------|------|
| 1. Triage & Proctor Alignment | 0-15 min | Remove ambiguity, confirm AI rules, lock a 90-minute MVP |
| 2. Architecture & Thin Vertical Slice | 15-45 min | Own the contracts, prove the pipeline end-to-end |
| 3. Core Logic & Scoped AI Delegation | 45-85 min | Real business logic and edge cases in verifiable loops |
| 4. Hardening & Automated Verification | 85-105 min | Prove the code survives messy inputs |
| 5. Packaging & Debrief Prep | 105-120 min | Runnable, documented, defensible submission |

---

## Phase 1: Triage & Proctor Alignment (Minutes 0-15)

**Goal:** Eliminate ambiguity, confirm AI rules, and lock a 90-minute MVP before touching code.

### 1. Skim & categorize (5 min)
Read the entire prompt once and split requirements into three buckets:
- **Must-Have Core:** the central workflow and exact input/output contracts.
- **Edge Cases & Constraints:** error handling, validation, concurrency, latency, auth.
- **Stretch / Polish:** nice-to-haves, extra endpoints, UI styling.

### 2. Inspect the environment (3 min)
- Check the starter repo and run existing tests.
- Verify runtime versions.
- Check which dependencies or API keys are pre-installed. Don't waste 15 minutes fighting package installs if the sandbox is offline.

### 3. Proctor Alignment Check (7 min)
Batch your questions; don't interrupt the proctor every 10 minutes. Ask:

- **AI policy:** "To confirm, am I allowed to use AI tools like Claude/Copilot for boilerplate and tests, or should this be strictly manual?"
- **Scope & priority:** "Given the 2-hour window, I'm prioritizing [Core Workflow + Error Handling] over [Stretch Item X]. Does that match what you're looking for?"
- **Ambiguities:** "For [specific edge case, e.g., duplicate IDs / malformed payloads], should we fail fast with a 400 or handle idempotently?"
- **Evaluation:** "Will you be grading this via an automated test suite against specific endpoints/signatures, or through a live code walkthrough?"

---

## Phase 2: Architecture & Thin Vertical Slice (Minutes 15-45)

**Goal:** Own the data contracts yourself and prove the pipeline works end-to-end.

1. **Lock the contracts manually (10 min):** define core data models, API routes/function signatures, and state transitions. Write them down in code or comments first. If using AI, this is the blueprint you feed it.
2. **Build the "Walking Skeleton" (20 min):** implement the simplest happy-path flow from input to output. Storage can start as an in-memory map or a minimal query; an LLM call can use a basic prompt/schema.
3. **Run your first live check:** execute the endpoint, CLI, or test runner. Seeing a 200 OK or a passing assertion at minute 45 removes panic and gives you a working fallback.

---

## Phase 3: Core Logic & Scoped AI Delegation (Minutes 45-85)

**Goal:** Flesh out the real business logic and edge cases using tight, verifiable loops.

If AI tools are permitted, act as a tech lead reviewing a fast junior developer.

### Prompt with bounded context
Give the AI your exact schema/interface and ask for one cohesive unit at a time, e.g., *"Implement the validation and retry logic for `processOrder` matching this interface."* Never say "build the whole app."

### Diff-check every block
Before accepting generated code, look for:
- Hallucinated imports or wrong library versions
- Swallowed exceptions (try/catch blocks that hide bugs)
- N+1 queries, missing timeouts, or unvalidated inputs

### Proctor check-in #2 (~minute 70)
Give a 30-second status update, e.g., *"Core flow and persistence are working; I'm moving on to input validation and edge-case tests."* If you hit a blocker with environment tooling or unclear specs, surface it here rather than burning 25 minutes silently stuck.

---

## Phase 4: Hardening & Automated Verification (Minutes 85-105)

**Goal:** Prove your code doesn't break on messy inputs.

### 1. Test the failure modes
Write 4-6 targeted tests (or a repeatable test script) covering:
- Happy path
- Empty / null / malformed inputs
- Boundary conditions: rate limits, duplicates, timeouts, out-of-order events

### 2. Refactor for readability
Clean up naming, extract magic numbers and prompts into constants, and remove dead debug logs. Interviewers reading your code afterward look for clarity and modularity.

---

## Phase 5: Packaging & Debrief Prep (Minutes 105-120)

**Goal:** Stop feature work at minute 105 so your submission is runnable and defensible.

### 1. Fresh-run sanity check (5 min)
Restart the server/app from scratch and run your test suite or curl commands one final time, so nothing relies on stale local state.

### 2. Write a crisp README / NOTES.md (7 min)
Include four sections:
- **How to Run & Test:** exact commands to start and verify.
- **Key Architectural Decisions & Trade-offs:** why X over Y given the 2-hour constraint.
- **Edge Cases Handled:** what you explicitly covered.
- **Next Steps (What I'd do with more time):** shows senior judgment (e.g., indexing, caching, async queues, eval benchmarks).

### 3. Prep your 2-minute walkthrough (3 min)
Rehearse how you'll explain:
- Your architecture
- Where you used AI (if applicable) and how you verified it
- One trade-off you consciously made

---

## Anti-Patterns to Avoid

- **Silent rabbit holes:** never spend more than 10 minutes debugging an environment quirk without telling the proctor.
- **Unverified AI paste:** being unable to explain why a generated helper function exists during the debrief is an immediate red flag.
- **Breaking the build at minute 118:** treat minute 105 as a hard feature freeze.

---

## Checklist

- [ ] Prompt read once; requirements bucketed (core / edge cases / stretch)
- [ ] Environment inspected (repo, tests, runtimes, keys)
- [ ] Proctor questions asked in one batch (AI policy, scope, ambiguities, evaluation)
- [ ] Contracts written down before implementation
- [ ] Walking skeleton running with a live check by minute 45
- [ ] AI output reviewed block by block (imports, exceptions, queries, timeouts, validation)
- [ ] Proctor status check-in around minute 70
- [ ] 4-6 failure-mode tests written and passing
- [ ] Code refactored: naming, constants, no debug logs
- [ ] **Feature freeze at minute 105**
- [ ] Fresh-run sanity check passed
- [ ] README / NOTES.md written (run & test, decisions, edge cases, next steps)
- [ ] 2-minute walkthrough rehearsed
