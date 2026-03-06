---
name: android-antipattern-analyzer
description: >
  Deeply analyze Android Kotlin/Java codebases for anti-patterns, SOLID principle violations,
  testing complexity issues, and design problems. Use this skill whenever a user shares Android
  code and asks for a review, code audit, architecture feedback, legacy module analysis, or
  refactoring plan — or mentions: anti-patterns, SOLID violations, god class, tight coupling,
  testability, DI problems, MVI/MVVM issues, repository pattern, use case design, clean
  architecture, legacy code, or technical debt. Also trigger for: "review my Android code",
  "analyse this module", "what's wrong with this", "how do I refactor this", "help me modernise
  this". Produces a scored health scorecard (out of 100 across 4 dimensions), severity-ranked
  findings with Before/After Kotlin examples, and a 3-wave refactoring plan with suggested file
  creation order and risk notes.
---

# Android Anti-Pattern Analyzer

Analyze Android Kotlin/Java code for anti-patterns, SOLID violations, testing complexity, and design issues. Produce a structured report with severity ratings and concrete fixes.

---

## Workflow

The skill operates in three conversation turns before producing a report. Never skip straight to the scorecard — the quality of the analysis depends entirely on what you learn in turns 1 and 2.

---

### Turn 1 — Intake & Triage

When the user first triggers the skill, do NOT run analysis yet. Instead:

**1. Acknowledge what they shared** (1 sentence).

**2. Ask the CONTEXT questions** — always ask all of these, grouped in one message:

```
To give you the most useful analysis, I need a bit more context:

1. **Goal** — What are you trying to achieve?
   - [ ] Find bugs / crashes
   - [ ] Improve testability
   - [ ] Prepare for a refactor / migration
   - [ ] Code review before merge
   - [ ] Understand legacy code written by someone else
   - [ ] Other: ___

2. **Module age & ownership** — How old is this code, and who owns it?
   (e.g. "2-year-old legacy module, original author left", "my own code from last sprint")

3. **Current pain points** — What's hurting you most right now?
   (e.g. "impossible to write unit tests", "every change breaks something", "takes 3 devs to understand")

4. **Constraints** — Any refactoring limits I should know?
   (e.g. "can't change the public API", "no time for big rewrites", "must stay in Java", "migrating to Hilt but not there yet")

5. **Missing files** — I have [X]. To complete the picture, can you also share:
   [List only the files that are genuinely missing and would change the analysis —
    e.g. "the DI module" or "the Repository interface if one exists"]
```

**Rule:** Only ask for files that are actually missing. If they've shared a ViewModel + Repository, don't ask for them again. Infer what you can from what's provided.

---

### Turn 2 — Targeted Clarification (conditional)

After the user replies to Turn 1, do a **quick scan** of their answers + the code. Then ask **at most 2 follow-up questions** — only if the answers would meaningfully change the report.

**Trigger follow-up questions only if:**

| Situation | Question to ask |
|---|---|
| Goal is "improve testability" but no test files shared | "Do you have any existing tests? Even broken ones help me understand the current approach." |
| Code has both MVVM and MVI patterns mixed | "Is the MVI pattern intentional, or is this code in transition? Knowing this changes whether I flag it as a violation." |
| Goal is "prepare for migration" | "What are you migrating to? (e.g. Hilt, Compose, MVI, Clean Architecture) — so I can prioritise findings that block the migration." |
| Legacy module with no DI | "Is introducing a DI framework in scope, or should I suggest refactoring patterns that work without one?" |
| Very large codebase described | "Which specific classes are causing the most pain? I'll do a deep dive there and a lighter pass on the rest." |
| Ambiguous architecture pattern | "Is this module supposed to follow Clean Architecture / MVI, or is there no defined pattern? This affects how I score the Architecture dimension." |

**If nothing in the user's answers changes the analysis** → skip Turn 2 entirely and proceed to analysis. Say: *"That's everything I need — running analysis now."*

**Hard rule: Never ask more than 2 questions in Turn 2. Never ask a question whose answer you can infer from the code.**

---

### Turn 3 — Analysis Pass

Now run ALL five analysis lenses. Read reference files as needed:
- `references/solid.md` — SOLID violations catalogue with Android examples
- `references/testing.md` — Testability anti-patterns and the verify pattern
- `references/design.md` — Android-specific design issues (God ViewModel, anemic domain, etc.)

**Apply context from Turns 1–2 to the analysis:**
- If goal = "improve testability" → weight Lens 2 (Testing) findings more heavily; lead the refactoring plan with testability fixes.
- If goal = "prepare for migration" → flag findings that block the stated migration target first.
- If constraints say "no big rewrites" → Wave 3 of the refactoring plan should be marked optional/future; emphasise Wave 1 wins.
- If module is legacy + original author left → add extra explanation in findings (don't assume familiarity with the codebase).
- If pain point is "every change breaks something" → prioritise coupling and missing interface findings.

---

### Post-Report Follow-up Prompts

After delivering the scorecard and report, always end with this block:

```
---
💬 **Want to go deeper?** I can:
- [ ] `/drill <FindingTitle>` — Full refactoring walkthrough with step-by-step code for a specific finding
- [ ] `/wave1` — Generate all Wave 1 tasks as ready-to-use Kotlin code
- [ ] `/test <ClassName>` — Write unit tests using the verify pattern for a specific class
- [ ] `/explain <AntiPattern>` — Plain-English explanation of why a pattern is harmful
- [ ] `/rescore` — Re-run the scorecard after you've made some fixes

Just reply with one of the above, or ask any follow-up question.
```

This turns the skill into a **conversation**, not a one-shot report.

---

### Turn 3 (continued) — Scorecard + Report

Always produce output in THREE parts: **Scorecard first**, then **Detailed Findings**, then **Refactoring Plan**.

---

#### Part A — Health Scorecard

```
╔══════════════════════════════════════════════════════════╗
║           ANDROID MODULE HEALTH SCORECARD                ║
╠══════════════════════╦═══════════╦════════════════════════╣
║ Dimension            ║  Score    ║ Status                 ║
╠══════════════════════╬═══════════╬════════════════════════╣
║ SOLID Principles     ║  XX / 25  ║ [emoji + label]        ║
║ Testability          ║  XX / 25  ║ [emoji + label]        ║
║ Design Quality       ║  XX / 25  ║ [emoji + label]        ║
║ Architecture         ║  XX / 25  ║ [emoji + label]        ║
╠══════════════════════╬═══════════╬════════════════════════╣
║ OVERALL              ║  XX / 100 ║ [emoji + Grade]        ║
╚══════════════════════╩═══════════╩════════════════════════╝
```

**Scoring rubric per dimension (each out of 25):**
- 23–25 → ✅ Excellent
- 18–22 → 🟡 Good
- 12–17 → 🟠 Needs Work
- 0–11  → 🔴 Critical

**Overall grade:**
- 85–100 → ✅ A — Production Ready
- 70–84  → 🟡 B — Minor Refactoring
- 50–69  → 🟠 C — Significant Refactoring
- 0–49   → 🔴 D — Legacy Overhaul Required

**Scoring rules:**
- Start each dimension at 25. Deduct points per violation found:
  - 🔴 Critical finding = −6 pts
  - 🟠 Major finding = −4 pts
  - 🟡 Minor finding = −2 pts
  - 🔵 Info = −0 pts (noted only)
- Floor is 0 (never negative).
- After the table, add one line: **"X critical · Y major · Z minor issues found"**

---

#### Part B — Detailed Findings

Group findings by category. Use this template per finding:

```
#### [SEVERITY] — [Short Title]
**Category:** [SOLID / Testing / Design / Architecture / Code Smell]
**Location:** [ClassName.kt : methodName() or line range]
**Problem:** [1–2 sentences: what is wrong and why it matters]
**Code (Before):**
[problematic snippet]
**Code (After):**
[refactored snippet]
**Impact:** [Testability / Maintainability / Scalability]
```

Severity levels: 🔴 Critical · 🟠 Major · 🟡 Minor · 🔵 Info

---

#### Part C — Refactoring Plan

Structure as three waves. Each item must reference a specific finding from Part B.

```
## 🗺️ Refactoring Plan

### Wave 1 — Quick Wins (1–3 days, low risk)
> No architectural changes. Safe to do on a feature branch.
- [ ] [Task] → fixes [Finding title] → Impact: [Testability / Maintainability]
- [ ] ...

### Wave 2 — Structural Improvements (1–2 sprints, medium risk)
> Introduce interfaces, extract UseCases, add handler abstractions.
- [ ] [Task] → fixes [Finding title] → Estimated effort: [S/M/L]
- [ ] ...

### Wave 3 — Architectural Overhaul (planned sprints, coordinate with team)
> Layer separation, domain model redesign, MVI migration.
- [ ] [Task] → fixes [Finding title] → Dependencies: [what must be done first]
- [ ] ...

### Suggested File Creation Order
[Ordered list of new files/interfaces to create, so the team can work in parallel
without merge conflicts. E.g.: 1. ErrorHandler.kt (interface), 2. ProductRepository.kt (interface), ...]

### Risks & Notes
[Any migration risks, backward-compat concerns, or tests to write before refactoring]
```

---

## Analysis Lenses

### Lens 1 — SOLID Violations

Check each principle. See `references/solid.md` for full catalogue.

**Quick checklist:**
- **S** — Class has >1 reason to change? (e.g., ViewModel doing network + UI logic + analytics)
- **O** — Uses `when`/`if` chains on type instead of polymorphism?
- **L** — Subclass breaks contract of parent? (e.g., throws where parent doesn't)
- **I** — Interface forces implementors to stub methods they don't use?
- **D** — Concrete dependencies created with `=` instead of injected?

---

### Lens 2 — Testing Complexity

Check for patterns that make unit tests hard or impossible. See `references/testing.md`.

**Quick checklist:**
- Constructor creates dependencies (`val repo = MyRepository()`)
- Static calls / companion object side effects
- `Android.*` classes in domain/business logic (Context leaking into UseCases)
- Missing handler abstractions (ErrorHandler, PerfHandler, CacheHandler not injected)
- Repository not behind interface → can't use verify pattern in tests
- ViewModel tested only via integration, not unit
- No `TestDispatcher` / coroutine scope injection

---

### Lens 3 — Design Issues

**Quick checklist:**
- God ViewModel (>300 lines, handles >3 concerns)
- Anemic domain model (all logic in ViewModel/Presenter, domain objects are just data holders)
- Leaky abstractions (Repository exposes Room `Entity` instead of domain model)
- MVI contract broken (Intent not sealed, State not data class, Effect not one-shot)
- UseCase does too much (calls 3+ repos, has branching business logic that should be split)
- Missing UseCase layer (ViewModel calls Repository directly)

---

### Lens 4 — Architecture Violations (Clean Architecture / MVI)

```
UI Layer       → ViewModel (MVI: Intent → State/Effect)
Domain Layer   → UseCases + Repository interfaces + Handler interfaces
Data Layer     → Repository implementations + data sources
```

**Violations to flag:**
- Data layer class imported in ViewModel or Domain
- Room `@Entity` / Retrofit `@SerializedName` in domain model
- Domain UseCase depends on Android SDK class
- ViewModel holds direct reference to data source (bypasses repo)
- No separation between UI state and domain model

---

### Lens 5 — Code Smells

- Long method (>30 lines in a single function)
- Deep nesting (>3 levels of `if`/`when`/`try`)
- Magic strings/numbers (hardcoded URLs, keys, timeouts)
- Mutable shared state without protection (`var` in shared scope)
- `GlobalScope` or fire-and-forget coroutines
- Suppressed warnings without explanation

---

## Tone & Style

- Be specific: always name the file, class, and method.
- Be constructive: every problem gets a fix.
- Rank by impact: Critical issues first.
- Be concise in Before/After examples — show only the relevant snippet, not the whole class.
- If the code is good in some area, say so briefly (builds trust).
- In Turn 1 and Turn 2, be conversational and brief. Save the formal structure for the report.

---

## Drill-Down Command Handlers

When the user replies with one of the post-report commands, handle it as follows:

### `/drill <FindingTitle>`
Produce a step-by-step refactoring walkthrough for that single finding:
1. Explain the root cause in plain English (2–3 sentences)
2. Show the full before state (not just a snippet)
3. List the exact steps to refactor, numbered
4. Show the full after state
5. Write one unit test that proves the fix worked (using the verify pattern)

### `/wave1`
Generate all Wave 1 tasks as copy-pasteable Kotlin code. For each task:
- State which file to create/modify
- Provide the complete code change (not a snippet)
- Note any import changes needed

### `/test <ClassName>`
Write a complete unit test file for the named class using the verify pattern:
- Use `mockito-kotlin` / `MockK` (infer from the existing code style)
- Cover: happy path, error path, edge cases
- Use `TestCoroutineDispatcher` / `runTest` appropriately
- Add comments explaining what each test verifies

### `/explain <AntiPattern>`
Plain-English explanation (no code) of:
- What the anti-pattern is
- Why it's harmful specifically in Android
- Real-world consequence (e.g. "this is why your ViewModel test needs Robolectric")
- The mental model for the fix

### `/rescore`
Ask the user: *"What changes have you made since the last analysis? Share the updated files and I'll rerun the scorecard and show the delta."*
Then rerun the full analysis and show:
- New scorecard
- Score delta per dimension (e.g. Testability: 9 → 18, +9 ✅)
- Resolved findings (crossed out)
- Remaining findings
