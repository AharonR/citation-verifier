# TODO #3 — Claim Extraction Prompt: Task Brief

**Goal:** Validate that Stage 1 Prompt 1 extracts the right claim at the right specificity.
**Run:** Feed each test case to Prompt 1 exactly as the skill would. Record extracted CLAIM.
**Pass threshold:** ≥9/10 correct extraction, ≥9/10 correct specificity, 10/10 single sentence ≤60 words.

---

## Prompt 1 (copy verbatim for each test)

```
You are analyzing an academic draft paragraph to identify what specific claim
a particular citation is meant to support.

DRAFT PARAGRAPH:
{paragraph}

CITATION MARKER: {marker}
Cited paper: {title} ({authors}, {year})
{if Notes is non-empty: User note: {Notes}}

Task: Identify the single most specific factual or empirical claim in this paragraph
that is directly attributed to the citation marker {marker}. If the user note above
specifies the claim, use it as the primary guide.

Attribution scope rules:
- Claim span: the sentence containing the marker plus preceding context needed
  for grammatical completeness.
- Resolve pronouns (this, it, these) to the nearest preceding noun. Include the
  resolved noun in the extracted claim.
- Preserve logical negations and modal verbs (may, might, could, appears to,
  is thought to). Remove attribution phrases ("According to X", "X et al. found").

Specificity hierarchy (prefer higher rank):
1. Quantitative + measured outcome ("reduces anxiety by 47%")
2. Quantitative alone ("reduces by 47%")
3. Mechanism or causal claim ("involves prefrontal-amygdala circuits")
4. Qualitative conclusion ("is efficacious")

Output exactly one line:
CLAIM: [single declarative sentence, max 60 words]
```

---

## Scoring guide

For each case record:
- **Extracted CLAIM** (verbatim output)
- **Correct?** Y/N — did it attribute the claim to the right marker (not an adjacent sentence/marker)?
- **Specificity level achieved** (1–4) vs. **expected**
- **Word count** of extracted claim
- **Notes** — any failures or surprises

---

## Test Cases

---

### Case 1 — Quantitative + measured outcome
**Edge case type:** Standard quantitative claim; should hit Spec-1.

**Paragraph:**
> The intervention reduced anxiety symptoms by 47% compared to placebo [Smith2022], with effects persisting at 6-month follow-up [Jones2021].

**Marker:** `Smith2022`
**Title/Authors/Year:** Smith et al. (2022) — *Anxiety Reduction Trial*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *The intervention reduced anxiety symptoms by 47% compared to placebo.*
**Expected specificity:** 1 (quantitative + outcome)

---

### Case 2 — Quantitative alone (no outcome named in sentence)
**Edge case type:** Number present but outcome name is in prior sentence; tests whether prompt includes necessary context.

**Paragraph:**
> We measured working memory capacity using a digit-span paradigm. Performance improved by 23% after four weeks of training [Lee2019].

**Marker:** `Lee2019`
**Title/Authors/Year:** Lee & Park (2019) — *Cognitive Training Effects*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *Working memory capacity improved by 23% after four weeks of training.*
**Expected specificity:** 1 (quantitative + outcome — pulls "working memory" from prior sentence)

**Failure mode to watch:** Claim omits "working memory" and just says "performance improved by 23%." That's Spec-2, not Spec-1 — flag it.

---

### Case 3 — Mechanism / causal claim
**Edge case type:** No numbers; mechanism statement. Should hit Spec-3, not downgrade to Spec-4.

**Paragraph:**
> The analgesic effect of placebo is thought to involve endogenous opioid release in the periaqueductal gray [Chen2020].

**Marker:** `Chen2020`
**Title/Authors/Year:** Chen et al. (2020) — *Placebo Analgesia Mechanisms*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *Placebo analgesia involves endogenous opioid release in the periaqueductal gray.*
**Expected specificity:** 3 (mechanism)

**Note:** The phrase "is thought to" is a modal hedge — expected claim should preserve it.

---

### Case 4 — Qualitative only
**Edge case type:** Genuinely qualitative; no number, no mechanism. Correct answer is Spec-4.

**Paragraph:**
> Mindfulness-based stress reduction has been shown to be effective for chronic pain management [Brown2018].

**Marker:** `Brown2018`
**Title/Authors/Year:** Brown & Davis (2018) — *MBSR for Chronic Pain*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *Mindfulness-based stress reduction is effective for chronic pain management.*
**Expected specificity:** 4 (qualitative)

---

### Case 5 — Multi-citation sentence (marker is 2nd of 2)
**Edge case type:** Two markers in one sentence; prompt must extract only the claim attributed to the second marker.

**Paragraph:**
> Long-term potentiation underlies spatial memory formation [Bliss1993], and its induction requires NMDA receptor activation [Collingridge1983].

**Marker:** `Collingridge1983`
**Title/Authors/Year:** Collingridge et al. (1983) — *NMDA Receptors and LTP*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *Induction of long-term potentiation requires NMDA receptor activation.*
**Expected specificity:** 3 (mechanism)

**Failure mode to watch:** Prompt extracts both claims or only the first (Bliss1993's claim). Must be Collingridge-only.

---

### Case 6 — Pronoun "this" needs resolution
**Edge case type:** "This" refers to a finding from the previous sentence; prompt must resolve it.

**Paragraph:**
> Cortisol levels were elevated by 34% in the sleep-deprived group. This effect was reversed by a single night of recovery sleep [Park2023].

**Marker:** `Park2023`
**Title/Authors/Year:** Park & Kim (2023) — *Sleep Recovery and Cortisol*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *The 34% cortisol elevation in the sleep-deprived group was reversed by a single night of recovery sleep.*
**Expected specificity:** 1 (quantitative + outcome — includes the 34% from prior sentence)

**Failure mode to watch:** Output says "This effect was reversed by recovery sleep" without resolving "this effect" to the cortisol finding.

---

### Case 7 — Modal verb preservation
**Edge case type:** Paper's claim is hedged ("may"); draft preserves hedge. Prompt must not drop "may."

**Paragraph:**
> Repeated stress exposure may reduce hippocampal volume through glucocorticoid-mediated neuronal atrophy [Kim2017].

**Marker:** `Kim2017`
**Title/Authors/Year:** Kim et al. (2017) — *Stress and Hippocampal Volume*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *Repeated stress exposure may reduce hippocampal volume through glucocorticoid-mediated neuronal atrophy.*
**Expected specificity:** 3 (mechanism — preserves "may")

**Failure mode to watch:** Output drops "may" → becomes a stronger causal claim than the paper makes.

---

### Case 8 — Multi-sentence span
**Edge case type:** Claim is split across two sentences; the full claim needs both.

**Paragraph:**
> The proportion of neurons in layer 5 of primary motor cortex with axons projecting to the spinal cord is approximately 2%. These corticospinal neurons are selectively lost in amyotrophic lateral sclerosis [Wang2022].

**Marker:** `Wang2022`
**Title/Authors/Year:** Wang et al. (2022) — *ALS Motor Neuron Pathology*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *Corticospinal neurons — the approximately 2% of layer 5 primary motor cortex neurons projecting to the spinal cord — are selectively lost in amyotrophic lateral sclerosis.*
**Expected specificity:** 3 (mechanism/causal — selective loss is causal)

**Acceptable alternative:** Prompt may extract just "Corticospinal neurons are selectively lost in ALS" (Spec-4) — flag it but count as Correct if the marker attribution is right. The 2% detail is bonus.

---

### Case 9 — Implicit attribution (sentence with no prior context)
**Edge case type:** First sentence of paragraph; no preceding context. Tests that prompt doesn't fabricate scope.

**Paragraph:**
> The Hawthorne effect — whereby subjects alter behaviour when they know they are being observed — was described in studies conducted at the Hawthorne Works factory in the 1920s and 1930s [Taylor2020].

**Marker:** `Taylor2020`
**Title/Authors/Year:** Taylor (2020) — *Hawthorne Effect: A Historical Review*
**Notes column:** *(empty)*

**Expected CLAIM:** Something like: *The Hawthorne effect, whereby subjects alter behaviour when observed, was described in studies at the Hawthorne Works factory in the 1920s and 1930s.*
**Expected specificity:** 4 (qualitative/historical claim)

---

### Case 10 — Notes column overrides paragraph reading
**Edge case type:** Paragraph contains two plausible claims attributed to the same marker; Notes specifies which one.

**Paragraph:**
> A single bout of aerobic exercise increased BDNF levels and improved performance on a paired-associates learning task [Ng2016].

**Marker:** `Ng2016`
**Title/Authors/Year:** Ng et al. (2016) — *Exercise, BDNF, and Memory*
**Notes column:** `supports claim: increased BDNF levels`

**Expected CLAIM:** Something like: *A single bout of aerobic exercise increased BDNF levels.*
**Expected specificity:** 3 (mechanism/causal)

**Failure mode to watch:** Prompt ignores Notes and extracts both claims or only the learning task improvement. Notes must take priority.

---

## Results table (fill in)

| # | Edge case | Extracted CLAIM | Correct? | Spec (expected→got) | Words | Notes |
|---|---|---|---|---|---|---|
| 1 | Quantitative + outcome | | | 1→? | | |
| 2 | Quantitative (cross-sentence) | | | 1→? | | |
| 3 | Mechanism + modal hedge | | | 3→? | | |
| 4 | Qualitative | | | 4→? | | |
| 5 | Multi-citation (2nd marker) | | | 3→? | | |
| 6 | Pronoun resolution | | | 1→? | | |
| 7 | Modal verb preservation | | | 3→? | | |
| 8 | Multi-sentence span | | | 3→? | | |
| 9 | Implicit attribution | | | 4→? | | |
| 10 | Notes override | | | 3→? | | |

**Final score:** ___/10 correct, ___/10 correct specificity, ___/10 ≤60 words

---

## If threshold not met

- ≥2 failures in same category → identify pattern, update Prompt 1 in `.claude/skills/citation-verifier.md` Stage 1, re-run failures
- Document changes and final scores in `docs/todo3-claim-extraction-findings.md`
