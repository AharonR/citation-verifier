# /cite-verify — Citation Verifier

This skill reads `verify.md` from the current directory, verifies each citation against
its full text, and writes `verify-report.md`.

Tools used — request permissions before starting:
- `mcp__zotero__zotero_get_item_metadata`
- `mcp__zotero__zotero_get_item_fulltext`
- `mcp__zotero__zotero_get_item_children`
- `mcp__zotero__zotero_get_annotations`
- `Bash` (Downloader CLI, file checks)
- `Read` (PDF extraction)
- `Write` (report)

Process citations one at a time. After each verdict is written, keep only the compact
JSON result (not the full paper text) in working memory before processing the next citation.

---

## STAGE 0 — Parse and Validate

1. Read `verify.md`.
2. Extract: draft paragraph, and all rows from the Citations table (Marker, Zotero item ID, Label, Notes).
3. Validate:
   - Every marker in the paragraph must appear in the table. If not: stop and report the missing marker.
   - No duplicate marker keys.
   - Zotero item ID must be non-empty.
4. If `verify-report.md` already exists, rename it to `verify-report.bak.md` (Bash: `mv -f verify-report.md verify-report.bak.md`). This preserves the last good report in case the current run fails mid-way.
5. Create `verify-report.md` and write the report header:

```
# Citation Verification Report
Generated: {date}
Paragraph: "{first 120 characters of paragraph}..."
Citations to verify: {N}

---
```

6. Log: `Loaded {N} citations. Starting verification.`

**STOP. Do not proceed to Stage 1 until all {N} markers validated.**

---

## STAGE 1 — Claim Extraction (per citation)

Log: `Citation {i}/{N}: {marker} — extracting claim...`

Call `mcp__zotero__zotero_get_item_metadata(item_id)`:
- Accept 8-char key or full `zotero://` URI (extract the 8-char key from URI if needed).
- Extract: title, authors, year, DOI, url, extra, itemType.
- **Preprint check:** if `itemType == "preprint"` OR `url` contains `"arxiv.org"` or `"biorxiv.org"`, set `preprint_flag = true`. Otherwise `preprint_flag = false`.
- Log: `  → preprint_flag = true` (only if true)

Run Prompt 1:

```
You are analyzing an academic draft paragraph to identify what specific claim
a particular citation is meant to support.

DRAFT PARAGRAPH:
{paragraph}

CITATION MARKER: {marker}
Cited paper: {title} ({authors}, {year})
{if Notes is non-empty}User note: {Notes}{endif}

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

**Required check:** CLAIM must be one sentence. If output contains multiple sentences or
exceeds 60 words, re-run Prompt 1 once with added instruction: "Output only ONE sentence."

**STOP. Do not proceed to Stage 2 until CLAIM is extracted.**

---

## STAGE 2 — Full-Text Retrieval (per citation, stop at first success)

Log each sub-step. Maintain a `retrieval_steps_tried` list and append each step name
("Zotero fulltext", "Local PDF", "Annotations", "Downloader") as it is attempted —
regardless of outcome. This list is written to the compact result record and used in the
unverifiable report block.

**Full-text quality gate** (used for Retrieval Steps A, B, and D only — not for annotations):
Text passes if: `word_count ≥ 500` AND text contains at least one of:
"Methods", "Results", "Discussion", "Findings", "Materials and Methods", "Experimental".
If text fails gate: cascade to next step.

**30K-word cap:** If retrieved text exceeds 30,000 words, extract in this order:
Methods section, Results section, Discussion, Abstract — fill up to 30,000 words.
Log: `[text truncated to 30K words; prioritized Methods + Results]`

---

**Retrieval Step A — Zotero full text:**
```
Call mcp__zotero__zotero_get_item_fulltext(item_id)
Log: "  → Zotero fulltext: {word_count} words"
If passes full-text quality gate:
  retrieval_method = "Zotero full-text"
  partial_context = false
  Go to Stage 3
Else: Retrieval Step B
```

---

**Retrieval Step B — Local PDF via children:**
```
Call mcp__zotero__zotero_get_item_children(item_id)
For each PDF attachment:
  - Accept linkMode == "imported_file" OR "linked_file" (both can be local)
  - Check file_path is a local filesystem path (starts with / or ~, not zotero://)
  - If valid:
      Guard: if file_path contains any of $ ` ; | < > ( ) then skip to Read tool fallback.
      Bash (timeout=30000ms): pdftotext -- "{file_path}" - 2>/dev/null; echo "PDFTOTEXT_EXIT:$?"
      Strip the last line ("PDFTOTEXT_EXIT:N") from stdout.
      extracted_text = stdout minus the sentinel line.
      If EXIT:0 AND extracted_text passes full-text quality gate:
        Log: "  → Local PDF (pdftotext): {word_count} words"
        retrieval_method = "Local PDF (pdftotext)"
        partial_context = false
        Go to Stage 3
      Else (EXIT:127 = not on PATH; other non-zero exit; gate fails):
        Read PDF with Claude Read tool
        Log: "  → Local PDF (Read tool): {word_count} words"
        If passes full-text quality gate:
          retrieval_method = "Local PDF (Read tool)"
          partial_context = false
          Go to Stage 3
        (If Read tool also fails gate: try next attachment)
If no valid local PDF found OR all attachments exhausted without passing gate: Retrieval Step C
```
Note: `command not found` is on stderr (suppressed by `2>/dev/null`); EXIT:127 is the only observable signal for pdftotext not being on PATH.

---

**Retrieval Step C — Zotero annotations (partial context track):**
```
Call mcp__zotero__zotero_get_annotations(item_id)
If ≥ 3 annotations returned:
  Log: "  → Annotations: {count} found (partial context)"
  retrieval_method = "Annotations only (partial)"
  partial_context = true
  Go to Stage 3
  (Annotations bypass the full-text quality gate. Confidence will be capped at
  medium by Prompt 2. This may miss passages the researcher did not highlight.)

Else: Retrieval Step D
```

---

**Retrieval Step D — Downloader fallback:**
```
(Metadata already fetched in Stage 1 — reuse those fields; do not call
zotero_get_item_metadata again unless Stage 1 metadata is unavailable.)
Extract identifier in order:
  1. metadata.DOI field
  2. metadata.extra field: search for "DOI:" or "arxiv:" prefix
  3. metadata.url field: match arxiv.org, doi.org, or persistent URL

If identifier found:
  Guard: if identifier contains any of $ ` ; | < > ( ) then:
    verdict = unverifiable; reason = "identifier contains unsafe characters"; Go to Stage 4
  slug = marker lowercased, alphanumeric only (e.g. smith2022)
  outdir = /tmp/cv_{slug}
  Bash: mkdir -p {outdir}
  Bash (use Bash tool timeout parameter = 30000ms; macOS has no built-in timeout command):
    /Users/ar2463/Documents/GitHub/Downloader/target/release/downloader --output-dir {outdir} "{identifier}" 2>&1; echo "EXIT:$?"
   The PATH version at /Users/ar2463/.cargo/bin/downloader is an older build that does not support --output-dir.)
  If the Bash call exceeds 30s (tool timeout), treat as: reason = "download timeout (30s)";
    cleanup: Bash: rm -rf {outdir}; Go to Stage 4

  Exit code interpretation:
    EXIT:0 = all items succeeded
    EXIT:1 = partial success (some failed) — treat as failure for single-item download
    EXIT:2 = complete failure

  Parse output: if EXIT:0, find downloaded file:
    Bash: ls {outdir}/ 2>/dev/null | head -1
    If no file found: cleanup; verdict = unverifiable; reason = "Downloader returned no file"
    pdf_path = {outdir}/{filename}
    Bash: head -c 5 "{pdf_path}" | grep -q '%PDF' && echo "IS_PDF" || echo "NOT_PDF"
    If NOT_PDF: cleanup; verdict = unverifiable; reason = "Downloader returned non-PDF (likely paywall HTML)"
    Bash: wc -c < "{pdf_path}"
    If bytes < 1000: cleanup; verdict = unverifiable; reason = "PDF empty (< 1KB)"

  If file OK:
    Bash (timeout=30000ms): pdftotext -- "{pdf_path}" - 2>/dev/null; echo "PDFTOTEXT_EXIT:$?"
    Strip sentinel line; extracted_text = remaining stdout.
    If EXIT:0 AND extracted_text passes full-text quality gate:
      Log: "  → Downloader (pdftotext): {word_count} words"
      Bash: rm -rf {outdir}   ← cleanup
      retrieval_method = "Downloader + pdftotext"
      partial_context = false
      Go to Stage 3
    Else:
      Read {pdf_path}   ← Read tool fallback
      Bash: rm -rf {outdir}   ← cleanup (always, regardless of Read outcome)
      Log: "  → Downloader (Read tool): {word_count} words"
      If passes full-text quality gate:
        retrieval_method = "Downloader + Read tool"
        partial_context = false
        Go to Stage 3
      Else:
        verdict = unverifiable
        reason = "full text unavailable after download (gate failed)"
        Go to Stage 4

  Downloader error mapping (non-zero exit or no PDF):
    Bash call timeout (tool timeout exceeded)             → reason = "download timeout (30s)"
    EXIT:1 or EXIT:2, "authentication required" in output → reason = "paywalled, not in resolver coverage"
    EXIT:1 or EXIT:2, "all resolvers failed" in output   → reason = "DOI not found or resolver unavailable"
    EXIT:1 or EXIT:2, other                              → reason = "Downloader error: {first line of output}"
  Note: The strings "NeedsAuth" and "404" do NOT appear in actual Downloader output (verified 2026-04-18).
  The actual auth-required message contains "authentication required"; resolver failures contain "all resolvers failed".
  → verdict = unverifiable; Bash: rm -rf {outdir}; go to Stage 4

If no identifier found:
  → verdict = unverifiable; reason = "no DOI or URL in Zotero metadata"
  Go to Stage 4
```

**STOP. Do not proceed to Stage 3 without either a valid retrieval result or a
declared `verdict = unverifiable`.**

---

## STAGE 3 — Verdict Classification (per citation)

Log: `  → Classifying ({retrieval_method})...`

If `verdict = unverifiable` (set in Stage 2): skip to Stage 4.

Run Prompt 2:

```
You are a fact-checker verifying whether an academic paper supports a specific claim
from a draft manuscript.

CLAIM TO VERIFY:
{claim}

CONTEXT TYPE: {if partial_context}PARTIAL (annotations only — may miss relevant passages){else}FULL TEXT{endif}

PAPER TEXT:
{full_text}

---

SCOPE-MATCHING CHECK (required before classifying as `supported`):

Each item below specifies its own verdict consequence. Do not apply a blanket rule.

1. Population/species: Does the paper restrict findings to a specific subgroup,
   organism, or model system? If yes and the draft implies a broader scope → not_found.
   Note any species/model mismatch in reasoning even if it does not change the verdict.

2. Anatomical or mechanistic specificity: If the claim names a specific brain region,
   receptor, circuit, or molecular target, the paper must demonstrate or strongly imply
   that specific structure. A broader system ≠ a specific subregion or pathway → not_found
   (scope mismatch).

3. Hedging: Modal verbs in the paper (may, might, could, tends to, appears to) while
   the draft states as fact → not_found (unless draft uses the same hedge).

4. Timeframe: If paper reports at 12 weeks and draft claims 6-month persistence → not_found.

5. Magnitude: If numbers differ materially → not_found.

6. Statistical significance: If draft claims "significant" and paper reports p > 0.05
   → contradicted (not not_found — this is a direct factual opposition).

7. Benchmark dataset scope: If the paper's performance metric (accuracy, precision, F1,
   sensitivity) was measured on a specific named dataset and the draft makes no dataset
   restriction → not_found (scope is dataset-specific).

---

VERDICT DEFINITIONS:

- `supported`: Paper directly states this claim AS STATED. All 7 scope checks pass.

- `contradicted`: Paper presents a finding that directly opposes this claim.

- `not_found`: No passage addresses the claim, OR scope mismatch detected above.

---

PAPER TYPE:
If the paper is a meta-analysis or systematic review, note this in reasoning and
reduce confidence by one level (high → medium). The verdict is based on synthesis,
not direct primary evidence.

---

EVIDENCE QUOTE RULES:
- Exact verbatim text only. No paraphrasing or summarizing.
- For `contradicted`: include the paper's finding AND any qualifier showing the contradiction.
- If evidence spans non-contiguous sentences: join with " [...] ".
- If only paraphrase possible: write [paraphrase from p. X] and reduce confidence one level.
- For `not_found` with `no_relevant_passage`: if truly no relevant passage exists, set
  evidence_quote to null. Do not fabricate or force-fit an unrelated quote.
- SELF-CHECK (required): Before outputting evidence_quote, verify the exact string appears
  verbatim in the PAPER TEXT above. If you cannot locate it character-for-character, set
  evidence_quote to null and set confidence to "low".

---

CONFIDENCE:
- `high`: unambiguous evidence, scope matches exactly on all 7 checks, no hedging, not a review.
- `medium`: evidence supports verdict but scope is slightly narrower, paper hedges slightly,
  or paper is a meta-analysis/review.
- `low`: only one weak signal; tangential relation; significant inference required.

{if partial_context}
IMPORTANT: You are classifying from annotations only (partial text). Cap confidence at "medium".
Add "classified_from_partial" to citation_flags.
{endif}

---

Output ONLY valid JSON — no markdown backticks, no explanation before or after:
{
  "verdict": "supported" | "contradicted" | "not_found",
  "not_found_reason": "no_relevant_passage" | "scope_mismatch" | null,
  "confidence": "high" | "medium" | "low",
  "evidence_quote": "exact verbatim quote (1-4 sentences)" | null,
  "page_hint": "page, section" | null,
  "reasoning": "one sentence; must explain confidence and note any species/scope flags",
  "citation_flags": ["classified_from_partial", "species_mismatch", "review_paper",
                     "preprint"] or []
}

evidence_quote may be null ONLY when verdict is not_found AND not_found_reason is
no_relevant_passage AND there is genuinely no passage to quote.
```

**JSON validation:**
1. Attempt to parse the JSON.
2. If invalid (malformed, missing required fields, wrong enum values): re-run Prompt 2 once
   with: "Return ONLY the raw JSON object, no markdown, no text outside the braces.
   Fix any syntax errors in your previous output."
3. If still invalid: `verdict = unverifiable`; `reason = "JSON parsing error in classification"`.

**Post-validation confidence enforcement (mechanical override):**
If `partial_context = true` AND parsed `confidence == "high"`:
- Set `confidence = "medium"`.
- Ensure `"classified_from_partial"` is in `citation_flags`.
(Prompt 2 is instructed to cap at medium, but this step enforces it mechanically in case the model ignores the instruction.)

**STOP. Do not proceed to Stage 4 until verdict JSON is valid or unverifiable fallback is set.**

---

## STAGE 4 — Append Citation Section to Report

Immediately after verdict (do not wait for all citations), append to `verify-report.md`.
Log: `  → {verdict.upper()}{if confidence} ({confidence}){endif} [{elapsed}s]`
(For unverifiable, confidence is omitted from the log line.)

Then **retain only the compact result record** for use in Stage 5:
  marker, label, claim, verdict, not_found_reason, confidence (or null),
  evidence_quote, page_hint, reasoning, citation_flags, retrieval_method,
  reason (for unverifiable), retrieval_steps_tried, preprint_flag.
The full paper text is not needed again — do not keep it.

---

**supported:**
```markdown
## {Label} [{Marker}]
**Claim verified:** "{claim}"
**Verdict:** SUPPORTED ✓
**Confidence:** {confidence}
**Evidence:** "{evidence_quote}"
**Location:** {page_hint}
**Reasoning:** {reasoning}
**Retrieval:** {retrieval_method}
{if citation_flags} **Flags:** {citation_flags joined with ", "}{endif}
**Note:** This verdict applies only to the specific claim above.
```

**not_found — no relevant passage:**
```markdown
## {Label} [{Marker}]
**Claim checked:** "{claim}"
**Verdict:** NOT FOUND ✗ — No relevant passage
**Evidence:** {evidence_quote or "No relevant passage found in full text."}
**Location:** {page_hint or "—"}
**Reasoning:** {reasoning}
**Retrieval:** {retrieval_method}
**Action:** This paper does not address the claim. Remove the citation or find one that does.
```

**not_found — scope mismatch:**
```markdown
## {Label} [{Marker}]
**Claim checked:** "{claim}"
**Verdict:** NOT FOUND ✗ — Scope mismatch
**What the paper actually says:** "{evidence_quote}"
**Location:** {page_hint}
**Reasoning:** {reasoning}
**Retrieval:** {retrieval_method}
{if citation_flags} **Flags:** {citation_flags joined with ", "}{endif}
**Actions:**
1. Revise your claim to match the paper's actual scope
2. Or find a paper that matches your intended scope
```

**contradicted:**
```markdown
## {Label} [{Marker}]
**Your claim:** "{claim}"
**Verdict:** CONTRADICTED ✗
**Paper's finding:** "{evidence_quote}"
**Location:** {page_hint}
**Reasoning:** {reasoning}
**Retrieval:** {retrieval_method}
**Action:** This paper directly opposes your claim. Remove or replace this citation.
```

**unverifiable:**
```markdown
## {Label} [{Marker}]
**Verdict:** UNVERIFIABLE
**Reason:** {reason}
**Retrieval attempted:** {retrieval_steps_tried joined with " → ", e.g. "Zotero fulltext → Annotations → Downloader"}
{if preprint_flag}⚠️ Preprint detected — if a published version exists, re-run with that Zotero item.{endif}
**Action:** Retrieve full text manually and re-run, or check institutional access.
```

---

## STAGE 5 — Final Summary

After all {N} citations, append to `verify-report.md`:

```markdown
---

## Summary

| Citation | Verdict | Sub-type | Confidence | Retrieval | Flags |
|---|---|---|---|---|---|
{one row per citation}

**Coverage:** {verified} of {N} citations classified ({unverifiable} unverifiable).
**Requires action:** {list markers with contradicted, not_found, OR unverifiable verdicts; or "none"}

*Verdicts apply to the specific claims listed above, not the full citation.*
```

Log: `Done. Report written to verify-report.md`

Bash: `rm -f verify-report.bak.md`   ← delete backup only after successful completion
