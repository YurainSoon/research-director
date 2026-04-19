# Tester Adversarial Literature — v[n]

<!-- n matches the corresponding tester_report version number. -->

**Search context:**
[Brief description of the attack angles that motivated these searches.
E.g., "Searching for prior work that already combines X with Y" or
"Searching for evidence that assumption Z does not hold."]

---

## Papers

### [Paper title] ([venue, year])

**Found while investigating:** [Which attack angle or claim prompted this search.]

**What they did:** [Core contribution in one sentence.]
**Key finding relevant to our idea:** [The specific result, claim, or evidence
from this paper that bears on the idea under test. This is what makes the paper
adversarially relevant — not just topically related.]

**Hooks:**
- arXiv ID: [ID or "not available"]
- Datasets: [list, or "not reported"]
- Baselines: [list, or "not reported"]
- Metrics: [list, or "not reported"]
- Code: [URL or "not available"]
- Notes: [Anything relevant to experimental setup — data availability, reproducibility, cost]

**Conflict verification (Step 3.5):**

<!-- Required for every candidate paper, including those ultimately rejected.
     The Main Agent and Refiner read this to audit your reasoning. -->

- **Fetched beyond snippet:** [yes — and where: abstract page / PDF / specific
  section / page] — [or: no, verdict must be `insufficient-access`]
- **Paper's actual claim (direct quote or specific citation):**
  > [Exact quote from abstract, introduction, or method. Include the location —
  > e.g., "Abstract", "§3.2", "page 4".]
- **IDEA.md claim under attack (verbatim):**
  > [Exact sentence(s) from phase_0_ideation/ideas/IDEA.md.]
- **Conflict type:** [Preemption / Assumption falsification / Importance undermining]
- **Conflict argument:**
  [For Preemption: show the 1:1 mapping between the paper's mechanism and the
   idea's proposed mechanism, and explain why residual differences do not matter.
   For Assumption falsification: state the assumption, the paper's result, and
   the inferential link.
   For Importance undermining: show the problem does not exist / is solved /
   is too narrow, using the paper's actual claims.]
- **Straw-man self-check:**
  [One or two sentences. "If this conflict were actually superficial, it would
   look like X. My evidence rules that out because Y." If you cannot rule it
   out, the verdict must be `superficial`.]
- **Verdict:** `verified-conflict` | `superficial` | `insufficient-access`
- **If verdict is not `verified-conflict`:** [Briefly note which attack in the
  tester report this candidate was considered for, and what remains of that
  attack after this paper was rejected — e.g., "Attack #3 now rests on logical
  argument alone" or "Attack #5 discarded as a result".]

---

[Repeat the block above for each paper considered during adversarial search —
including papers that were rejected at verification.]

---

## Search Summary

**Queries used:** [List the main search queries/strategies used, so future
searches can avoid redundancy.]

**Coverage notes:** [Any areas where search was inconclusive or limited —
e.g., "Could not find empirical evidence for or against assumption X;
this may require experimental validation rather than literature search."]
