# Tester Report — v[n]

<!-- n is a global version counter. Count existing tester_report_*.md files in
     phase_0_ideation/stress_test/ and increment by one. Do not reuse numbers. -->

**Idea version tested:**
[Copy the title line from IDEA.md at the time of testing.]

**Evaluation dimensions:**
Novelty · Assumption correctness · Importance · Logical consistency

---

## Attack Points

### Attack [sequential number] — [short label]

**Dimension:** [Novelty / Assumption correctness / Importance / Logical consistency]

**Severity:** [Fatal / Serious / Minor]
<!-- Fatal: if true, the idea collapses entirely.
     Serious: significantly weakens the idea but does not collapse it.
     Minor: a flaw worth noting but does not threaten the core contribution. -->

**Target claim:** [Quote or paraphrase the specific claim from IDEA.md being attacked.]

**Attack:**
[What the problem is. Be precise: name the assumption, gap, contradiction, or
prior work that constitutes the threat.]

**Evidence:**
[What supports this attack — a specific paper found during adversarial search,
a logical argument, a known empirical result, or a counter-example. If based on
a paper found during search, reference it by the label used in the accompanying
tester_literature report — and that paper must have a `verified-conflict`
verdict in its Step 3.5 verification block. Surface similarity to prior work
is not evidence; if no paper passed verification, the attack must rest on a
logical argument or established empirical result alone.]

**What would confirm this is fatal:**
[The minimum experiment, analysis, or evidence that would definitively expose
this weakness.]

---

[Repeat the Attack block for each identified weakness. Number sequentially.]

---

## Summary

**Total attack points:** [count]

| Severity | Count | Attack #s |
|----------|-------|-----------|
| Fatal    | [n]   | [list]    |
| Serious  | [n]   | [list]    |
| Minor    | [n]   | [list]    |

## Overall Assessment

[A brief (2–3 sentence) statement of the idea's overall resilience. Which
dimension is weakest? Where is the idea strongest? This is not a recommendation
— the Main Agent makes the pass/fail decision.]
