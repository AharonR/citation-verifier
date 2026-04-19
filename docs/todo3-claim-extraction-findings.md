# TODO #3 — Claim Extraction Findings

**Date:** 2026-04-18
**Prompt tested:** Prompt 1 (Stage 1 of `.claude/skills/citation-verifier.md`)
**Test cases:** 10 synthetic examples from `todo3-task-brief.md`
**Pass threshold:** ≥9/10 correct extraction, ≥9/10 correct specificity, 10/10 single sentence ≤60 words

---

## Results Table

| # | Edge case | Extracted CLAIM | Correct? | Spec (expected→got) | Words | Notes |
|---|---|---|---|---|---|---|
| 1 | Quantitative + outcome | The intervention reduced anxiety symptoms by 47% compared to placebo. | Y | 1→1 | 10 | Clean extraction; correct marker scope |
| 2 | Quantitative (cross-sentence) | Performance improved by 23% after four weeks of training. | Y | 1→2 | 9 | **Specificity miss.** "Performance" is not a pronoun, sentence is grammatically complete — prompt does not pull "working memory capacity" from prior sentence. Spec-2, not Spec-1. |
| 3 | Mechanism + modal hedge | The analgesic effect of placebo is thought to involve endogenous opioid release in the periaqueductal gray. | Y | 3→3 | 14 | Modal hedge "is thought to" preserved correctly |
| 4 | Qualitative | Mindfulness-based stress reduction is effective for chronic pain management. | Y | 4→4 | 9 | Passive-evidential wrapper ("has been shown to") stripped correctly, though it doesn't match the prompt's literal examples of attribution phrases |
| 5 | Multi-citation (2nd marker) | Induction of long-term potentiation requires NMDA receptor activation. | Y | 3→3 | 9 | Correctly isolated second clause; "its" pronoun resolved to LTP |
| 6 | Pronoun resolution | The 34% cortisol elevation in the sleep-deprived group was reversed by a single night of recovery sleep. | Y | 1→1 | 19 | "This effect" resolved correctly to quantitative prior-sentence context; Spec-1 achieved |
| 7 | Modal verb preservation | Repeated stress exposure may reduce hippocampal volume through glucocorticoid-mediated neuronal atrophy. | Y | 3→3 | 11 | "may" preserved; no hedging loss |
| 8 | Multi-sentence span | Corticospinal neurons — approximately 2% of layer 5 primary motor cortex neurons with axons projecting to the spinal cord — are selectively lost in amyotrophic lateral sclerosis. | Y | 3→3 | 27 | "These" resolved per pronoun rule; 2% detail incorporated via preceding context |
| 9 | Implicit attribution | The Hawthorne effect, whereby subjects alter behaviour when observed, was described in studies at the Hawthorne Works factory in the 1920s and 1930s. | Y | 4→4 | 20 | First sentence / no prior context; no scope fabrication |
| 10 | Notes override | A single bout of aerobic exercise increased BDNF levels. | Y | 3→3 | 9 | Notes column correctly takes priority; learning task claim excluded |

---

## Final Scores

| Criterion | Score | Threshold | Pass? |
|---|---|---|---|
| Correct extraction (right marker) | 10/10 | ≥9/10 | **PASS** |
| Correct specificity | 9/10 | ≥9/10 | **PASS** |
| Single sentence ≤60 words | 10/10 | 10/10 | **PASS** |

**TODO #3: PASSES all thresholds.**

---

## Prompt Changes Made

**None.** The single specificity miss (Case 2) does not meet the edit trigger of ≥2 failures sharing a pattern. The brief explicitly sets that threshold to tolerate isolated edge cases, and introducing a broader resolution rule for vague nouns risks over-broadening scope on other cases.

---

## Analysis of Case 2 (Specificity Miss)

**What happened:** The paragraph reads: *"We measured working memory capacity using a digit-span paradigm. Performance improved by 23% after four weeks of training [Lee2019]."* The marker sentence is grammatically self-contained. "Performance" is a vague noun but is not one of the listed pronouns (`this, it, these`), so the prompt's pronoun-resolution rule does not trigger. The preceding sentence is not needed for grammatical completeness. Result: Spec-2 instead of Spec-1.

**Why the prompt was not changed:** Adding a rule to resolve vague nouns like "performance," "the effect," or "levels" to outcomes named in prior sentences would be semantically sound but harder to bound — it could pull in unrelated prior-sentence content in cases like Case 9. The 1-case miss is within threshold.

**Production implication:** See edge cases section below.

---

## Edge Cases to Watch in Production

### 1. Vague noun referents (non-pronoun) — high likelihood in real drafts
When an author writes "Performance improved by 23% [X]" after establishing the outcome measure in the prior sentence, Prompt 1 will return Spec-2 rather than Spec-1. This is a known limitation of the pronoun-resolution scope being limited to `this, it, these`. In practice, this means the extracted claim may be slightly less specific than the full claim the author intends. This does not affect verdict correctness — it just means the verification target is slightly less specific.

**Mitigation in current prompt:** If this pattern is common in real usage, a targeted fix would be: extend the resolution rule to include "vague outcome nouns (performance, levels, accuracy, the measure) that have no named referent in the marker sentence — resolve to the nearest outcome term in preceding sentences." Monitor frequency in end-to-end testing.

### 2. Passive-evidential constructions
Phrases like "has been shown to," "has been demonstrated to," "was found to" are stripped by Prompt 1 (converted to direct declarative), even though the prompt's literal examples only list "According to X" and "X et al. found." This behavior is correct but relies on the model's inference rather than an explicit rule. In a few edge cases (e.g., "has been shown to sometimes occur") the passive wrapper carries epistemic content. The prompt should be monitored for over-stripping in nuanced cases.

### 3. Multi-citation sentences with >2 markers
Case 5 tested 2 markers in one sentence. The attribution rule ("directly attributed to {marker}") worked correctly. For sentences with 3+ citation markers — e.g., "[A], [B], [C]" — there is no explicit clause-boundary rule in Prompt 1. This may need a dedicated rule if such patterns appear frequently.

### 4. Notes column with full sentences vs. keywords
Case 10's Notes text was `supports claim: increased BDNF levels` — a keyword fragment, not a full sentence. Prompt 1 handled it correctly by treating it as the primary guide. If Notes contains a longer description that partially overlaps with multiple paragraph claims, the override behavior should be confirmed in practice.

### 5. First-sentence paragraphs with complex definitions
Case 9 showed that the prompt handles appositional definitions (em-dash clauses) correctly — they are retained in the claim without fabricating external scope. No issues found.
