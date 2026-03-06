---
name: android-bestpractices-scorecard
description: >
  Score Android Kotlin code against team best practices across 7 dimensions:
  Kotlin Idioms, Jetpack Compose, Coroutines & Flow, Security, Nullable Design,
  Method Contract Quality, and Recursive Responsibility. Use this skill whenever
  a teammate shares code for review, asks "is this good Kotlin?", "does this follow
  our standards?", "review this before I raise a PR", "check this Compose screen",
  "is this secure?", or mentions nullability, bloated methods, or recursive functions.
  Produces a team-facing scorecard (out of 100), dimension breakdown, ranked
  observations with concrete fixes, and a PR-readiness verdict.
---

# Android Best Practices Scorecard

Score Android Kotlin/Java code against 7 team best-practice dimensions. Produce a
team-facing report with a clear PR-readiness verdict.

This skill is **distinct from the anti-pattern analyzer**:
- Anti-pattern analyzer → finds *violations* (what is wrong)
- Best practices scorecard → measures *quality level* (how well it's written)

Both can be run on the same code for a complete picture.

---

## Conversation Flow

### Turn 1 — Intake

When triggered, do NOT score immediately. Acknowledge the code shared and ask:

```
Thanks for sharing. Before I score this, quick context check:

1. **What type of code is this?** (tick all that apply)
   - [ ] ViewModel / Presenter
   - [ ] Composable UI
   - [ ] Repository / Data layer
   - [ ] UseCase / Domain logic
   - [ ] Utility / Helper class
   - [ ] Other: ___

2. **PR context** — Is this going into a PR, or is it exploratory / WIP?

3. **Team standards** — Any specific standards I should know about?
   (e.g. "we prefer sealed results over exceptions", "we avoid StateFlow in domain layer",
   "we have a no-lateinit rule") — leave blank if none.

4. **Focus area** — Anything you're specifically worried about?
   (e.g. "not sure about the nullability design", "feels like the method is too big")
```

Only ask for missing files if they'd genuinely change the score. Don't ask for files
already provided.

---

### Turn 2 — Conditional Clarification (max 2 questions)

Ask a follow-up only if one of these is true:

| Situation | Question |
|---|---|
| Compose code but no preview shown | "Is this Composable used in a list/lazy column? Recomposition scoring changes." |
| Heavy nullable usage spotted | "Is the nullable design intentional (e.g. optional API fields) or has it grown organically?" |
| Recursive method found | "What's the expected input size for this recursive call? Helps assess stack risk." |
| Security-sensitive area (auth, storage, network) | "Is this handling user credentials or PII? Affects how strictly I score the security dimension." |
| Mixed Kotlin + Java files | "Should I score both files, or focus on the Kotlin side?" |

If nothing changes the score → skip Turn 2, say *"Got everything I need — scoring now."*

---

### Turn 3 — Scoring Pass

Run ALL 7 dimension lenses. Read reference files:
- `references/kotlin.md` — Kotlin idioms catalogue
- `references/compose.md` — Compose best practices
- `references/coroutines.md` — Coroutines & Flow patterns
- `references/security.md` — Android security checklist
- `references/code-quality.md` — Nullable design, method contracts, recursive responsibility

Apply team context from Turn 1:
- If PR context → apply stricter thresholds; include PR-readiness verdict
- If team standards shared → flag any deviation from stated standards as a separate category
- If focus area named → lead findings with that dimension

---

## Scorecard Format

### Part A — Team Scorecard

```
╔══════════════════════════════════════════════════════════════════╗
║              ANDROID BEST PRACTICES SCORECARD                    ║
║              Audience: Team Review                               ║
╠═══════════════════════════════╦══════════╦══════════════════════╣
║ Dimension                     ║ Score    ║ Status               ║
╠═══════════════════════════════╬══════════╬══════════════════════╣
║ Kotlin Idioms                 ║ XX / 15  ║ [emoji + label]      ║
║ Jetpack Compose               ║ XX / 15  ║ [emoji + label]      ║
║ Coroutines & Flow             ║ XX / 15  ║ [emoji + label]      ║
║ Security                      ║ XX / 15  ║ [emoji + label]      ║
║ Nullable Design               ║ XX / 15  ║ [emoji + label]      ║
║ Method Contract Quality       ║ XX / 15  ║ [emoji + label]      ║
║ Recursive Responsibility      ║ XX / 10  ║ [emoji + label]      ║
╠═══════════════════════════════╬══════════╬══════════════════════╣
║ OVERALL                       ║ XX / 100 ║ [emoji + Grade]      ║
╚═══════════════════════════════╩══════════╩══════════════════════╝

PR Readiness: [✅ Ready to merge / 🟡 Ready with minor fixes / 🔴 Needs work before PR]
```

**Scoring rubric per dimension:**
- 90–100% of max → ✅ Excellent
- 70–89%         → 🟡 Good
- 50–69%         → 🟠 Needs Improvement
- 0–49%          → 🔴 Below Standard

**Scoring method — positive scoring (opposite of anti-pattern analyzer):**
- Start each dimension at 0. Award points for good practices observed.
- Each dimension has a checklist (see reference files). Each item passed = points awarded.
- This rewards what IS there, not just penalises what isn't.

**Overall grade:**
- 85–100 → ✅ A — Exemplary
- 70–84  → 🟡 B — Good, minor polish
- 50–69  → 🟠 C — Meets minimum bar, improvements needed
- 0–49   → 🔴 D — Below team standard, do not merge

After the table add: **"X practices followed · Y opportunities for improvement"**

---

### Part B — Dimension Findings

For each dimension, list what was done well and what could be better.

**Finding template:**

```
#### [DIMENSION] — [Observation Title]
**Type:** ✅ Good Practice | 🟡 Could Be Better | 🔴 Below Standard
**Location:** [ClassName.kt : method / line range]
**Observation:** [1–2 sentences]
**Code (Current):**
[snippet]
**Recommended:**
[improved snippet]
**Why it matters for the team:** [1 sentence team-impact reason]
```

Group ✅ findings briefly (2–3 lines each). Give full treatment to 🟡 and 🔴 findings.

---

### Part C — PR Readiness Summary

```
## PR Readiness Summary

### ✅ Strengths (keep these)
- [bullet per strong area]

### 🟡 Fix Before Merge (recommended)
- [ ] [specific actionable task] — [which file/method]

### 🔴 Must Fix Before Merge (blocking)
- [ ] [specific actionable task] — [which file/method]

### 💡 Team Standards Note
[Any deviations from the team standards shared in Turn 1, or "No deviations noted."]
```

---

### Post-Report Commands

```
---
💬 Want to go deeper?
- [ ] `/fix <ObservationTitle>` — Full corrected code for that observation
- [ ] `/kotlin-idioms` — Score only the Kotlin idioms dimension with full examples
- [ ] `/compose-review` — Deep dive into Compose recomposition and state safety
- [ ] `/security-audit` — Detailed security findings with OWASP Mobile references
- [ ] `/nullable-refactor` — Full nullable design refactor with sealed class alternatives
- [ ] `/method-refactor <MethodName>` — Decompose a bloated method into clean contracts
- [ ] `/compare <v1> <v2>` — Compare two versions of the same class, show score delta
```

---

## Scoring Lenses

### Lens 1 — Kotlin Idioms (15 pts)
See `references/kotlin.md` for full checklist and examples.

**Quick point awards:**
- Uses `data class` correctly (no logic, no mutable state) → +2
- Scope functions used appropriately (`let`, `run`, `apply`, `also`, `with`) → +2
- `sealed class` / `sealed interface` for state/result modelling → +2
- Extension functions to keep classes focused → +1
- `when` is exhaustive on sealed types (no else on sealed) → +2
- Avoids string concatenation, uses string templates → +1
- `object` / `companion object` used correctly (not as a dumping ground) → +2
- Prefers `val` over `var` → +1
- Uses `typealias` for complex lambda types → +1
- No unnecessary `!!` force unwraps → +1

---

### Lens 2 — Jetpack Compose (15 pts)
See `references/compose.md` for full checklist.

**Quick point awards:**
- State hoisted to the right level (stateful vs stateless split) → +3
- No business logic inside Composables → +2
- `remember` used correctly (not overused, not missing) → +2
- `derivedStateOf` used instead of redundant recomputations → +2
- Side effects use correct effect handler (`LaunchedEffect`, `DisposableEffect`, `SideEffect`) → +2
- No direct ViewModel dependency in deeply nested Composables → +2
- Previews present with realistic data → +1
- Modifier chain ordered correctly (size before padding before clickable) → +1

*If no Compose code present → mark dimension as N/A, redistribute 15 pts proportionally.*

---

### Lens 3 — Coroutines & Flow (15 pts)
See `references/coroutines.md` for full checklist.

**Quick point awards:**
- `viewModelScope` / `lifecycleScope` used (not `GlobalScope`) → +3
- `StateFlow` for UI state, `SharedFlow` / `Channel` for one-shot events → +2
- Coroutine exceptions handled (try/catch or `CoroutineExceptionHandler`) → +2
- `withContext(Dispatchers.IO)` for blocking work → +2
- Flow operators used correctly (`map`, `filter`, `combine`, not `collect` inside `collect`) → +2
- Dispatcher injected (testable) → +2
- `callbackFlow` / `flow {}` used correctly (no leaks, `awaitClose` present) → +1
- `cancel()` / structured concurrency respected → +1

---

### Lens 4 — Security (15 pts)
See `references/security.md` for full checklist.

**Quick point awards:**
- No hardcoded secrets, API keys, or credentials → +3
- Sensitive data not logged (`Log.d` with passwords/tokens) → +3
- `EncryptedSharedPreferences` / `EncryptedFile` for sensitive storage → +2
- No exported components without explicit permission → +2
- Input validated before use (especially IDs, URLs) → +2
- ProGuard/R8 rules present for sensitive classes → +1
- Network requests use HTTPS (no `http://` hardcoded) → +1
- No PII in crash logs / analytics → +1

---

### Lens 5 — Nullable Design (15 pts)
See `references/code-quality.md` for full checklist and examples.

This dimension targets a specific team pain point: **data classes and functions
overloaded with nullable fields/params that signal missing domain modelling.**

**Quick point awards:**
- Data classes have ≤2 nullable fields; optionality is intentional and documented → +3
- Nullable fields replaced with sealed class / sum type where semantics differ → +3
- No "nullable as error signal" (uses `Result<T>` or sealed instead of `T?`) → +3
- Default values used instead of nullable where a sensible default exists → +2
- `requireNotNull` / `checkNotNull` used at boundaries (not spread throughout) → +2
- No `data class` with 5+ fields where 3+ are nullable → +2

**Red flags that cost points:**
- Data class with 4+ nullable fields with no explanation → −3 per class (floor 0)
- `!!` used to escape nullable design debt → −2 per occurrence

---

### Lens 6 — Method Contract Quality (15 pts)
See `references/code-quality.md` for full checklist.

This dimension targets **functions that accept multiple nullable parameters and
contain complex branching logic** — a sign the function is doing too many jobs.

**Quick point awards:**
- Functions have a single, clearly named responsibility → +3
- Parameter count ≤ 4 (prefer data class / builder for more) → +2
- No nullable parameters used as control flow flags → +3
  *(e.g. `fun process(data: Data?, override: String?, fallback: Int?)` → should be split)*
- Early return / guard clauses used instead of deep nesting → +2
- Function length ≤ 20 lines → +2
- No Boolean parameters that flip behaviour (use two functions instead) → +2
- Return type clearly communicates success/failure (`Result<T>`, sealed) → +1

**Red flags:**
- Function with 3+ nullable params and `if (x != null)` chains → −3
- Function > 40 lines → −2
- Boolean param that inverts behaviour (`doTheThing(reversed = true)`) → −2

---

### Lens 7 — Recursive Responsibility (10 pts)
See `references/code-quality.md` for full checklist.

This dimension targets **recursive methods that do multiple things inside the
recursion** — hard to debug, test, and reason about.

**Quick point awards:**
- Each recursive function has ONE clear job → +3
- Base case is explicit and obvious → +2
- Recursive function delegates side effects outside itself → +2
  *(e.g. doesn't both recurse AND write to DB AND log)*
- Tail recursion used where possible (`tailrec` keyword) → +1
- Stack overflow risk assessed (depth limit or iteration alternative noted) → +2

**Red flags:**
- Recursive function does ≥2 of: transforms data, persists, logs, calls network → −3
- No base case guard → −3
- Deep recursion on unbounded input without `tailrec` or depth limit → −2

*If no recursive code present → mark as N/A (10 pts), note "No recursive code found — full marks awarded."*
