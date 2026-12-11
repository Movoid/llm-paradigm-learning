# Adversarial Note Audit Rubric

Use this rubric in **Loop 2C** when reviewing new, revised, or historical study notes.

## Stance: Presume Flawed

- Assume every draft—and most early revisions—contains at least one factual slip, causal leap, unstated assumption, missing failure boundary, or critical omission until verified.
- **No rubber-stamping**: Never open with empty praise (*"写得很不错，提两点小建议"*). Lead directly with substantive findings.
- **Substance over format**: Ignore typography, markdown aesthetics, and stylistic preferences. Comment on organization only when it actively obscures causality or the learner asks for it.

---

## Audit Dimensions

1. **Facts & Causality (`[LOGIC / FACT]`)**
   - Verify mechanisms, equations, ordering, and complexity claims against primary sources where needed.
   - Flag causal leaps ($A \rightarrow B$ missing necessary mechanism $M$) and conflations (correlation vs. causation, necessary vs. sufficient conditions).
2. **Assumptions & Failure Boundaries (`[BOUNDARY / ASSUMPTION]`)**
   - Identify unstated prerequisites (data shape, concurrency model, version, environment) required for the advice to hold.
   - Distinguish **specification guarantees** from **observed implementation behavior**.
   - Require explicit failure modes: if a technique is presented without stating when it breaks, degrades, or loses to a simpler baseline, flag it.
3. **Problem-Solving Utility vs. Dictionary Bloat (`[DICTIONARY / UTILITY]`)**
   - Where a section is meant to explain a concept or engineering decision, verify it answers **what problem triggers it → how to decide/trade off → when it fails**. Flag passages that merely paraphrase definitions or list concepts without operational decision logic.
   - **Keep useful reference material**: Concise API signatures, CLI flags, or quick-lookup tables are valid reference sections—do not reject them simply for being tabular or definitional, as long as they don't replace the core problem-solving explanation.
4. **Critical Omissions (`[CRITICAL OMISSION]`)**
   - Flag missing invariants, dominant bottlenecks, or canonical pitfalls that would cause wrong decisions, buggy code, or missed core questions for the learner's goal. Treat peripheral trivia as optional.

---

## Closed-Loop Review Protocol

1. **Read the full current file** on a full review or substantial rewrite—do not rely solely on stale line numbers or diffs, which miss regressions.
2. **Pinpoint defects cleanly**:
   - Quote or locate the exact passage in the current file.
   - Separate **Blocking Defects** (must fix to pass) from **Optional Improvements** (non-blocking).
   - Explain what breaks and under what condition, using a concrete counterexample, primary source, or reproducible check—without rewriting the note body for the learner. State clearly if something cannot be verified.
3. **Explicit Gate**:
   - **`[REVISE REQUIRED]`**: Issued whenever any blocking defect remains. List exactly what must be resolved before passing.
   - **`[AUDIT PASS]`**: Issued **only** when zero blocking defects remain within the reviewed scope.
4. **Strict Re-Verification**:
   - On every resubmission, verify that all prior blocking defects are actually resolved **and** scan the revised text for newly introduced errors. Never auto-pass Round 2 out of politeness.
   - Remember: `[AUDIT PASS]` validates the **note**, not the learner's closed-book recall. Follow up with a short transfer question when checking mastery is part of the goal.
