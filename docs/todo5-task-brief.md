# TODO #5 — Downloader Fallback: Task Brief

**Goal:** Validate the full Downloader path in Stage 2 Step D on 3 real paywalled papers.
**Prereqs:** `downloader --version` and `pdftotext --version` both work in your terminal.

---

## What you're testing

The retrieval cascade in `.claude/skills/citation-verifier.md` Stage 2 ends with:

```
Step A: zotero_get_item_fulltext   → fails (no PDF in Zotero for these items)
Step B: local PDF via children     → fails (no attachment)
Step C: annotations                → fails (0 annotations expected)
Step D: Downloader                 → THIS is what we're testing
```

For Step D to be reached, the Zotero item must have a DOI stored in its metadata fields
(not just embedded in fulltext). From TODO #2 findings: 0/5 random items had DOI in metadata.
You need to specifically find or add items that do.

---

## Phase 1: Find (or add) 3 test items

You need one item each from Wiley, Springer, and Elsevier — paywalled, DOI in metadata,
no local PDF attached.

### Option A: Search your existing Zotero library

Look for journal articles from these publishers where you know the DOI is stored.
Check via Zotero item info panel: the "DOI" field must be non-empty.
Then confirm no PDF is attached (no paperclip icon in Zotero).

Wiley DOI prefix: `10.1002/` or `10.1111/`
Springer DOI prefix: `10.1007/` or `10.1038/`
Elsevier DOI prefix: `10.1016/`

### Option B: Add 3 papers by DOI

Use `zotero_add_by_doi` with known paywalled DOIs. After adding, check that:
1. DOI field is populated in Zotero metadata
2. No PDF was auto-attached (if one was, detach it manually in Zotero)

Example DOIs to try (real paywalled papers):
- Wiley: `10.1002/jnr.24950` (Journal of Neuroscience Research)
- Springer: `10.1007/s00221-021-06123-5` (Experimental Brain Research)
- Elsevier: `10.1016/j.neuron.2021.01.001` (Neuron)

Record the 8-character Zotero item IDs for the 3 items you select.

---

## Phase 2: Run the Downloader cascade manually

For each of the 3 items, run these steps in order and record what happens.

### Step A — Zotero fulltext (expect: fail)
```
zotero_get_item_fulltext({item_id})
```
Expected: "No suitable attachment found" or empty. If it returns full text, this item
is not suitable for testing Step D — pick a different one.

### Step B — Local PDF check (expect: fail)
```
zotero_get_item_children({item_id})
```
Expected: no PDF children with local file paths. If a PDF exists, pick a different item.

### Step C — Annotations (expect: fail)
```
zotero_get_annotations({item_id})
```
Expected: 0 annotations (probably). If ≥3, it will stop here — pick a different item.

### Step D — Downloader
Extract the DOI from `zotero_get_item_metadata({item_id})`.

Run:
```bash
mkdir -p /tmp/cv_test
downloader --output-dir /tmp/cv_test/ "{DOI}" 2>&1; echo "EXIT:$?"
```

Exit codes: 0=all success, 1=partial, 2=complete failure.

If EXIT:0, find the downloaded PDF:
```bash
ls /tmp/cv_test/*.pdf
```
Check file size:
```bash
wc -c < /tmp/cv_test/{filename}.pdf
```
Must be ≥1000 bytes.

Then extract text:
```bash
pdftotext -- /tmp/cv_test/{filename}.pdf - 2>/dev/null | head -50
```
Check: does it look like real paper text (not garbled)? Word count ≥500? Contains "Methods" or "Results"?

Cleanup:
```bash
rm -rf /tmp/cv_test/
```

---

## Phase 3: Test the unverifiable gate

Run one additional test where retrieval is expected to fail, to confirm `unverifiable`
fires correctly and no classification is attempted.

**Option:** Take any of the 3 items and temporarily clear its DOI from Zotero metadata.
Then run Step D — it should reach "no DOI or URL in Zotero metadata" and return `unverifiable`.

Or: use a known-dead DOI like `10.1016/j.fake.0000.00.000` and run:
```bash
downloader "10.1016/j.fake.0000.00.000" --output /tmp/cv_test.pdf 2>&1; echo "EXIT:$?"
```
Expected: non-zero exit, "404" or similar in output.
Confirm: the error string matches one of the reason mappings in the skill file.

---

## Phase 4: Document error strings

For each failure mode you observed, record:
- Exact Downloader output (first 2 lines)
- EXIT code
- Mapped reason string from skill file

Reason mapping in skill file:
```
timeout or EXIT:124  → "download timeout (30s)"
"403" in output      → "paywalled, not in resolver coverage"
"404" in output      → "DOI not found or invalid"
other non-zero exit  → "Downloader error: {first line of output}"
```

If the actual error strings don't match (e.g., Downloader uses different wording),
update the mapping in `.claude/skills/citation-verifier.md` Step D.

---

## Results table (fill in)

| Paper | Publisher | DOI | Zotero ID | Step D outcome | pdftotext words | Gate pass? | Notes |
|---|---|---|---|---|---|---|---|
| Paper 1 | Wiley | | | | | | |
| Paper 2 | Springer | | | | | | |
| Paper 3 | Elsevier | | | | | | |
| Unverifiable gate test | — | dead/missing DOI | — | unverifiable? | — | — | |

**Pass criteria:**
- ≥2/3 papers: full text retrieved, word count ≥500, gate passes
- 1/1 unverifiable gate test: fires correctly, no classification attempted
- All observed error strings: mapped correctly in skill file

---

## If Step D fails for all 3

Most likely cause: Downloader doesn't cover these publishers, or your institutional
access isn't configured. Check `downloader --help` for supported publishers and
setup instructions.

Document failures in `docs/todo5-downloader-findings.md` with exact error strings.
This tells us the realistic `unverifiable` rate for Step D in practice.
