# TODO #2 — Zotero MCP Retrieval Quality Findings

**Date:** 2026-04-15  
**Items tested:** VISIVH9W, WD3SMCTQ, LEZRNGAZ, 35J848LZ, Q2NBAXY3

---

## `zotero_get_item_fulltext` — 5 items

| Item | Paper | Words (est.) | Passes gate? | Notes |
|---|---|---|---|---|
| VISIVH9W | Ishimaru 1997 (olfactory evoked potential) | ~1,500 | ✓ | Methods + Results + Discussion present |
| WD3SMCTQ | Aquino 2019 (fMRI denoising) | ~10,000 | ✓ | bioRxiv preprint; PDF attachment (LCSHDU5X) |
| LEZRNGAZ | Johnston 2021 (abstract representations) | — | ✗ | "No suitable attachment found" — no children at all |
| 35J848LZ | Bierling 2021 (olfactory perception) | ~6,000 | ✓ | preprints.org preprint; PDF attachment present |
| Q2NBAXY3 | Udvary 2020 (neocortical network) | ~8,000 | ✓ | bioRxiv preprint; PDF attachment (LCSHDU5X) |

**Result: 4/5 returned usable full text. 1/5 failed (no attachment).**

Gate check: All 4 successes contain "Methods", "Results", or both. The gate keyword check is reliable for these papers.

---

## `zotero_get_annotations` — 5 items

| Item | Annotations |
|---|---|
| VISIVH9W | 0 |
| WD3SMCTQ | 0 |
| LEZRNGAZ | 0 |
| 35J848LZ | 0 |
| Q2NBAXY3 | 0 |

**Result: 0/5 had annotations.** Retrieval Step C (annotations) will rarely fire in practice — only for users who actively highlight papers in Zotero PDF reader.

---

## `zotero_get_item_metadata` — DOI availability (markdown + bibtex)

| Item | DOI field | URL field | Bibtex DOI |
|---|---|---|---|
| VISIVH9W | absent | PubMed URL | absent |
| WD3SMCTQ | absent | absent | absent |
| LEZRNGAZ | absent | absent | absent |
| 35J848LZ | absent | absent | not checked |
| Q2NBAXY3 | absent | absent | not checked |

**Result: 0/5 had DOI in Zotero metadata fields.** 

Key detail: WD3SMCTQ and Q2NBAXY3 are bioRxiv preprints whose DOIs appear in the fulltext (e.g., `doi: https://doi.org/10.1101/2020.11.13.381087`) but are NOT stored in Zotero's DOI or URL metadata fields. Retrieval Step D (Downloader) will fail for these with `"no DOI or URL in Zotero metadata"` — but that's moot because Step A (Zotero fulltext) already succeeded.

---

## Which retrieval path will dominate?

**Retrieval Step A (Zotero fulltext) will dominate.** When a PDF is attached to a Zotero item, `zotero_get_item_fulltext` reliably returns the full text. 4/5 items succeeded here.

Cascade use frequency (estimated):
1. **Retrieval Step A — Zotero fulltext:** ~70-80% of citations (PDF in Zotero)
2. **Retrieval Step B — Local PDF via children:** Minor additional coverage (edge case: Step A fails but PDF child exists separately)
3. **Retrieval Step C — Annotations:** Rare. Only for users who heavily annotate PDFs.
4. **Retrieval Step D — Downloader:** Meaningful only for items added by DOI/URL where the PDF wasn't automatically attached AND the DOI is stored in metadata. Based on this sample, DOI metadata storage is unreliable even for preprints. Downloader may catch paywalled journal articles added by DOI that didn't auto-attach.

---

## Issues found that affect pipeline design

### Issue 1: Preprint detection gap
Three of 5 items are preprints (bioRxiv / preprints.org) but:
- `itemType` shows `"journalArticle"` for all (not `"preprint"`)
- `url` field is empty
- The preprint URL/DOI is embedded in the fulltext but not in Zotero metadata

**Consequence:** Stage 1 `preprint_flag` detection will miss most preprints in this library. The flag will only fire if the user stored the paper with the URL pointing to arXiv/bioRxiv. Low reliability in practice; flag should be treated as "best effort."

### Issue 2: DOI-less failure mode
For items with no PDF attachment AND no DOI in metadata (e.g., LEZRNGAZ), the entire cascade fails and returns `unverifiable: "no DOI or URL in Zotero metadata"`. This is the correct behavior — no false verdict. But users should be advised to ensure their Zotero items have either a PDF attachment or a DOI/URL stored.

### Issue 3: Full text response size
WD3SMCTQ returned ~13K tokens. Papers near the 30K-word cap should be watched. The 30K cap (Stage 2) should handle this, but token overhead from PDF parsing artifacts (scattered characters from OCR, e.g. the `l\nD\no\nw\nn\no\na\nd\ne\nd` pattern in VISIVH9W) is real — word count estimates may undercount usable words.

---

## Conclusion

**Zotero fulltext is the reliable primary path.** The pipeline design (Steps A → B → C → D) is correctly ordered. The main risk area is Retrieval Step D (Downloader) — it will only help for well-maintained Zotero libraries where DOIs are stored on items without PDF attachments.

TODO #3 (claim extraction prompt) can proceed in parallel. TODO #5 (Downloader) should test with items that have DOIs stored but no PDF attachment — the current test set doesn't exercise this path.
