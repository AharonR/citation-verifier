# Citation Verifier — Build TODO

> Phase 0 implementation checklist. Work top to bottom; tasks marked with
> dependencies cannot start until their prerequisites are checked off.
> Full spec: `h4-phase0-spec.md`

---

## #1 — Create repo skeleton
> No prerequisites.

- [x] Create new GitHub repo `citation-verifier` (MIT license)
- [x] Add `CLAUDE.md` registering the `/cite-verify` skill
- [x] Add `.claude/skills/cite-verify.md` (full pipeline — audited, shell-injection guards, report atomicity, evidence quote provenance)
- [x] Add `verify-template.md` (input template)
- [x] Verify skill loads in Claude Code without errors

---

## #2 — Test Zotero MCP retrieval quality
> Requires: #1

- [x] Run `zotero_get_item_fulltext` on 5 real Zotero items — does it return usable text (≥500 words)?
- [x] Run `zotero_get_annotations` on same 5 items — how many have annotations?
- [x] Run `zotero_get_item` on same 5 items — does metadata reliably include DOI?
- [x] Document findings: which retrieval path will dominate in practice (Zotero fulltext, annotations, or Downloader)?

Findings: `docs/todo2-zotero-retrieval-findings.md`

---

## #3 — Test claim extraction prompt on 10 synthetic examples
> Requires: #1 (can run in parallel with #2)

- [x] Assemble 10 (draft paragraph, citation marker) pairs manually
- [x] Run claim extraction prompt (spec §7.1) on all 10
- [x] Check: does it extract the right claim? Is it specific enough (quantitative preferred over qualitative)?
- [x] Fix prompt if needed; document any edge cases (multi-claim sentences, implicit attribution)

Result: 10/10 correct extraction, 9/10 correct specificity. No prompt changes needed.
Findings: `docs/todo3-claim-extraction-findings.md`

---

## #4 — Test verdict classification prompt on 20 synthetic examples
> Requires: #3

- [x] Assemble 20 (claim, paper excerpt) pairs:
  - 8 `supported`
  - 6 `not_found`
  - 4 `contradicted`
  - 2 scope-mismatch (expect `not_found`)
- [x] Run verdict prompt (spec §7.2) on all 20
- [x] Verify: 0 false `supported` on the 4 `contradicted` cases
- [x] Verify: ≤1 wrong on the 2 scope-mismatch cases
- [x] Tune prompt if targets not met; document changes

Result: 20/20 accuracy. 0 false `supported`. No prompt changes needed.
Findings: `docs/todo4-verdict-prompt-findings.md`

---

## #5 — Wire up Downloader fallback and test on 3 paywalled papers
> Requires: #2

- [x] Implement retrieval cascade (spec §8): Zotero fulltext → local PDF (pdftotext + Read tool) → annotations → Downloader CLI
- [x] Test on arXiv paper — Downloader path succeeds, full text extracted
- [x] Test unverifiable gate — fires correctly on auth failure (Springer/Oxford)
- [x] Verify: `unverifiable` gate fires correctly on retrieval failure (no abstract-only classification)
- [x] Document Downloader error strings → map to `unverifiable` reason messages

Result: conditional pass. arXiv works. Paywalled publishers require auth cookie setup in Downloader. Error string mappings corrected. Wiley file extension edge case noted.
Findings: `docs/todo5-downloader-findings.md`

---

## #6 — Run end-to-end on a real paragraph with known citation issues
> Requires: #4 and #5

- [x] Find a Hawthorne effect paper that mis-cites the original (Leung 2003 BJOG cites Wickström & Bendix 2000 as confirming the Hawthorne effect; W&B explicitly argues it is "ambiguous and disputable")
- [x] Run full pipeline: claim extraction → retrieval → verdict → report
- [x] Record per citation: retrieval path taken, verdict, latency
- [x] Check verdict accuracy against known ground truth
- [x] Verify `unverifiable` gate holds throughout (no abstract-only classifications)
- [x] Fix any prompt or retrieval issues before proceeding

Result: all 5 hard criteria pass. CONTRADICTED correctly returned for Wickström & Bendix. Unverifiable gate held. One interesting edge case: hedging mismatch on MisCiting (correct behaviour — see findings).
Findings: `docs/todo6-e2e-findings.md`

---

## #7 — Write README and ship to GitHub
> Requires: #6

- [x] Write `README.md`: prerequisites, setup steps, usage instructions
- [x] Add worked example: real paragraph + real `verify-report.md` output (Hawthorne case)
- [x] Push repo public
- [ ] Add "Built with Downloader" link to Downloader repo README

---

## Dependency map

```
#1 Create repo skeleton
  ├── #2 Test Zotero MCP retrieval        (parallel)
  │     └── #5 Wire Downloader fallback
  │             └── #6 End-to-end test ◄─── both #4 and #5 required
  └── #3 Test claim extraction prompt     (parallel)
        └── #4 Test verdict prompt
                └── #6 End-to-end test
                      └── #7 README + ship
```
