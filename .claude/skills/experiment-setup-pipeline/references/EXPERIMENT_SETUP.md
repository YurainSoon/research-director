# Experiment Setup

**Idea version:** [path to phase_0_ideation/ideas/IDEA.md as of this audit]
**Audited on:** [YYYY-MM-DD]
**Source literature:** [list every scout_report and tester_literature file that was scanned for hooks, e.g., `scout_report_3.md`, `tester_literature_2.md`]

---

## Datasets

[Datasets selected for evaluating the idea. Each entry must have a verified access route — a working URL or a confirmed installation path. Do not list a dataset whose availability has not been verified.]

### [Dataset name]

- **Used by:** [the prior-work papers from the source literature that use this dataset]
- **Access:** [URL to download page, HuggingFace ID, or installation command — must be verified accessible on the audit date]
- **Why selected:** [one sentence — what aspect of the idea's claims this dataset is positioned to test]
- **Notes:** [licensing, size, splits used by prior work, anything relevant to setup]

[Repeat for each selected dataset. Aim for the set that covers the IDEA's claims; do not pad.]

---

## Metrics

[Evaluation metrics standard for this task as established by the source literature.]

### [Metric name]

- **Used by:** [prior-work papers that report this metric]
- **Definition:** [one-line definition or formula reference; if there are well-known variants, name the variant]
- **Why selected:** [one sentence]

[Repeat for each metric.]

---

## Baselines

[Methods the idea will be compared against. These are concrete, runnable systems — not abstract approaches.]

### [Baseline name]

- **Source paper:** [paper title + venue + year]
- **Code:** [URL to public implementation, or "not available — would need to reimplement"]
- **Why selected:** [one sentence — why this baseline is the relevant comparison; e.g., "closest prior work per scout_report_2.md", "standard reference per landscape synthesis", "simplest meaningful comparison"]

[Repeat for each baseline.]

---

## LLM Configuration

[The LLM(s) the idea's method will use, and any LLMs needed for baselines.]

- **Models:** [list: e.g., "Llama-3-8B (local), GPT-4o (API)"]
- **Access route:** [for each model: API provider + endpoint, or local checkpoint source]
- **Verified accessible:** [YYYY-MM-DD or per-model verification dates]

[If local deployment, describe the execution environment (local machine, remote host via SSH/SSHFS, SLURM cluster, container, etc.). If API, note rate-limit considerations only if they would block the experimental scale implied by the IDEA.]

---

## Available Code

[Public repositories that implement components reusable for this work. Include only repos whose accessibility was verified.]

### [Repo name]

- **URL:** [GitHub URL, verified accessible on the audit date]
- **What it provides:** [one sentence — which component or baseline this repo implements]
- **Last updated:** [from GitHub metadata, to flag stale code]
- **Adaptation notes:** [any known compatibility gaps, e.g., "Python 3.8 only", "expects torch 1.13"]

[Repeat for each reusable repo. If none found, write "No directly reusable repositories identified."]

---

## Removed / Unavailable Items

[Items that appeared in the source literature as candidates but were dropped during availability verification. This section makes the audit auditable — the user and downstream agents can see what was considered and why it was excluded.]

| Category | Item | Reason for removal | Source paper |
|----------|------|-------------------|--------------|
| Dataset / Metric / Baseline / Model / Code | [name] | [e.g., "download link returns 404", "license restricts commercial use", "GitHub repo deleted", "model weights gated and access denied"] | [paper from source literature where this candidate originated] |

[If nothing was removed, write "No candidates were removed during verification."]

---

## Supplementary Searches

[If the auditor invoked the literature-scout for additional searches because the source literature was thin on a category, list each invocation here.]

- **Trigger:** [which category was thin and what gap was being filled]
- **Brief sent to scout:** [verbatim or summarized]
- **Output:** [path to the resulting scout report]

[If no supplementary searches were performed, write "No supplementary searches were needed; the existing scout and tester literature provided sufficient candidates."]
