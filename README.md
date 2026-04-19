# Citation Verifier

A Claude Code skill that checks whether papers cited in a draft paragraph actually support the claims attributed to them.

For each citation it returns a verdict — `supported`, `not_found`, `contradicted`, or `unverifiable` — with a verbatim evidence quote and page location. It reads full text, not abstracts. If the full text is unavailable, it says so rather than guessing.

## What it catches

- Paper cited for a claim it never makes
- Paper hedges ("may reduce"); draft states it as fact ("reduces")
- Paper's actual finding is the opposite of what the draft claims
- Scope mismatch: paper is in rats, draft implies humans; paper is dataset-specific, draft makes a general claim

## Prerequisites

| Dependency | Install |
|---|---|
| [Claude Code](https://claude.ai/code) | Required to run the skill |
| [Zotero](https://www.zotero.org/) desktop app | Must be running during verification |
| [Zotero MCP server](https://github.com/54yyyu/zotero-mcp) | Connects Claude Code to your Zotero library |
| [Downloader](https://github.com/AharonR/Downloader) | Resolves paywalled PDFs (Springer, Elsevier, Oxford, IEEE, arXiv, PubMed) |
| [poppler](https://poppler.freedesktop.org/) (`pdftotext`) | Fast text extraction from PDFs |

**Install poppler:**
```bash
# macOS
brew install poppler

# Ubuntu / Debian
sudo apt install poppler-utils

# Verify
pdftotext --version
```

**Install and configure Zotero MCP** — follow the [zotero-mcp setup guide](https://github.com/54yyyu/zotero-mcp). After setup, confirm `zotero_get_item_fulltext` works in Claude Code.

**Build Downloader:**
```bash
git clone https://github.com/AharonR/Downloader
cd Downloader
cargo build --release -p downloader-cli
# Binary at: target/release/downloader
```

**Configure Downloader auth cookies (optional — extends paywalled coverage):**

Without cookies, Downloader only reliably retrieves open-access papers (arXiv, PubMed PMC). To unlock Springer, Elsevier, and Oxford Academic, capture your institutional browser session:

```bash
/path/to/Downloader/target/release/downloader auth capture --save-cookies
```

This opens a browser window. Log in to each publisher through your institution's SSO. The CLI saves the session cookies automatically. Repeat for each publisher you want to cover.

> **Cookie expiry:** Session cookies typically expire within 24–72 hours (Elsevier, Springer) or up to 30 days (Oxford). Re-run `auth capture --save-cookies` if citations start returning `unverifiable: authentication required` after previously working.

Without cookies: ~20–30% success rate on paywalled papers. With institutional cookies: ~60–80%.

## Setup

1. Clone this repo and open it in Claude Code:
   ```bash
   git clone https://github.com/AharonR/citation-verifier
   cd citation-verifier
   ```

2. Confirm the skill loads — in Claude Code, type `run cite-verify` with no `verify.md` present. You should see a validation error, not "unknown skill."

3. Copy the input template:
   ```bash
   cp verify-template.md verify.md
   ```

## Usage

**1. Fill in `verify.md`**

Open `verify.md` and replace the example content with your paragraph and citations:

```markdown
## Draft paragraph

[Paste your paragraph here. Mark each citation with [MarkerName] inline.]

The intervention reduced anxiety symptoms by 47% compared to placebo [Smith2022],
with effects persisting at 6-month follow-up [Jones2021].

## Citations

| Marker    | Zotero item ID | Label (optional) | Notes |
|-----------|----------------|------------------|-------|
| Smith2022 | AB12CD34       | Smith et al. 2022 |      |
| Jones2021 | EF56GH78       | Jones & Lee 2021  |      |
```

**Zotero item ID:** 8-character key from Zotero's Item Info panel (e.g. `NQYXRN8B`), or a full `zotero://` URI.

**Notes column (optional):** Specify exactly which claim the citation supports if a sentence has multiple possible readings. Example: `supports claim: reduced anxiety by 47%`. This is especially useful when a sentence attributes different claims to different markers.

**2. Run the verifier**

In Claude Code (from the `citation-verifier` directory):
```
run cite-verify
```

The skill will ask for permissions to access Zotero MCP, Bash, and the Read tool before starting.

**3. Read the report**

Results are written to `verify-report.md` in the same directory. Each citation gets a section:

```markdown
## Smith et al. 2022 [Smith2022]
**Claim verified:** "The intervention reduced anxiety symptoms by 47% compared to placebo."
**Verdict:** SUPPORTED ✓
**Confidence:** high
**Evidence:** "Treatment with X reduced HAM-A scores by 47.3% versus 12.1% for placebo..."
**Location:** Results, p. 4
**Retrieval:** Zotero full-text
```

## Retrieval cascade

The skill tries to obtain full text in this order, stopping at the first success:

1. **Zotero full text** — uses your locally indexed PDF via `zotero_get_item_fulltext`
2. **Local PDF** — reads the PDF attachment directly via `pdftotext` (then Claude Read tool as fallback for scanned PDFs)
3. **Annotations** — if you've highlighted the paper in Zotero, uses those (partial context; confidence capped at medium)
4. **Downloader** — downloads the paper by DOI and extracts text

If all four fail, the verdict is `unverifiable` with the reason stated. No classification is attempted from abstract-only text — a confident wrong verdict is worse than no verdict.

## Verdicts

| Verdict | Meaning |
|---|---|
| `SUPPORTED` | Paper directly states the claim as written |
| `NOT FOUND — no relevant passage` | Paper doesn't address this claim |
| `NOT FOUND — scope mismatch` | Paper addresses the topic but in a narrower scope (different population, hedged language, different timeframe, etc.) |
| `CONTRADICTED` | Paper's actual finding directly opposes the claim |
| `UNVERIFIABLE` | Full text could not be retrieved; no classification attempted |

Each verdict includes a confidence level (`high` / `medium` / `low`) and a verbatim evidence quote with location.

## Tips

**Ensure PDFs are attached in Zotero.** The most reliable path is Zotero full text (Step 1). If your item has a PDF attached, that path succeeds ~80% of the time. Items added by DOI without a PDF attachment will fall through to Downloader.

**Use the Notes column for multi-claim sentences.** If one sentence attributes different claims to two markers (e.g., `X was found [Smith2022] and Y was confirmed [Jones2021]`), add a Notes entry for each marker specifying its claim. Without this, the claim extractor may pick the wrong half.

**The hedge is part of the claim.** If your paragraph says "may reduce," that hedge will be preserved in the extracted claim, and the verdict will check whether the paper also hedges. If your paragraph says "reduces" but the paper says "may reduce," you'll get `NOT FOUND — scope mismatch`, not `SUPPORTED`. This is correct behaviour — fix the draft, not the tool.

**Re-run after adding PDFs.** If a citation comes back `unverifiable` because there's no PDF, add the PDF to Zotero and re-run. The skill processes each citation independently so you can re-run the full paragraph after fixing one item.

**If Downloader fails on paywalled papers,** set up auth cookies (see Prerequisites above). The unverifiable reason will say `authentication required` or `all resolvers failed` — both mean cookies are needed, not that the DOI is wrong.

## Worked example

**Paragraph under review:**

> Observer participation in the original Hawthorne studies increased worker output, demonstrating that being watched or studied improves performance [MisCiting]. This effect has been interpreted as established evidence that social observation drives productivity gains [Original].

**Citations table:**

| Marker | Paper | Zotero key |
|---|---|---|
| MisCiting | Leung et al. (2003) BJOG — cites Wickström & Bendix as authority for the Hawthorne effect | NQYXRN8B |
| Original | Wickström & Bendix (2000) — the paper being mis-cited | PSB49HFA |

**Output (`verify-report.md`):**

---

### Leung et al. 2003 (BJOG) [MisCiting]
**Claim checked:** "Being observed (the Hawthorne effect) caused an unexpected improvement in clinical outcomes during the study period."
**Verdict:** NOT FOUND ✗ — Scope mismatch
**What the paper actually says:** "We hypothesise the Hawthorne effect to be a major contributing factor in the reduction of birth trauma and birth asphyxia related to instrumental deliveries during the study period."
**Location:** Discussion, p. 321
**Reasoning:** Paper establishes a statistically significant improvement (RR 0.27) but attributes the Hawthorne effect only hypothetically ('we hypothesise'); the claim states 'caused' as established fact — hedging mismatch under scope check #3.
**Retrieval:** Zotero full-text

---

### Wickström & Bendix 2000 [Original]
**Your claim:** "The Hawthorne effect has been interpreted as established evidence that social observation drives productivity gains."
**Verdict:** CONTRADICTED ✗
**Paper's finding:** "Instead of referring to the ambiguous and disputable Hawthorne effect when evaluating intervention effectiveness, researchers should introduce specific psychological and social variables that may have affected the outcome under study but were not monitored during the project."
**Location:** Abstract / opening paragraph
**Reasoning:** Paper explicitly characterises the Hawthorne effect as 'ambiguous and disputable,' states the literature does not support it as a general phenomenon, and recommends abandoning the term.
**Retrieval:** Zotero full-text
**Action:** This paper directly opposes your claim. Remove or replace this citation.

---

**What happened:** Leung (2003) cites Wickström & Bendix as the authority for the Hawthorne effect being real. Wickström & Bendix argue it is "ambiguous and disputable" and should be abandoned. The tool catches the contradiction at the source.

This is from the Letrud & Hernes (2019, PLoS ONE) dataset: 155 out of 196 articles that cited Wickström & Bendix used it as *confirmation* of the Hawthorne effect — the opposite of what the paper argues.

## Limitations (Phase 0)

- **One paragraph per run.** Batch processing of full manuscripts is Phase 2.
- **Three verdict classes only.** `partially_supported` (hedged or narrower than cited) is Phase 2 — it requires a rewrite suggestion to be actionable.
- **Downloader coverage.** Paywalled papers require institutional access or auth cookie configuration in Downloader. Papers without a DOI in Zotero metadata and no local PDF will return `unverifiable`.
- **Preprint detection is best-effort.** Zotero stores preprints as `journalArticle` if added by URL rather than by DOI. The `preprint` flag fires only when `itemType == "preprint"` or the URL contains `arxiv.org`/`biorxiv.org`.

## Accuracy (Phase 0 validation)

Tested on 20 synthetic (claim, paper excerpt) pairs across three verdict classes:

| Metric | Result | Threshold |
|---|---|---|
| Overall verdict accuracy | 20/20 (100%) | ≥ 80% |
| False `supported` on `contradicted` cases | 0/4 | 0 |
| Scope-mismatch accuracy | 4/4 | ≤ 1 wrong |

End-to-end test on real miscitation: CONTRADICTED correctly returned for Wickström & Bendix (2000), the paper cited as confirmatory evidence for the Hawthorne effect in 155 published articles. See `docs/todo6-e2e-findings.md`.

## ICMJE 2025 note

ICMJE 2025 requires authors to ensure "all references are real, relevant, and accurately cited" and that "summaries correctly represent the original research findings." This tool provides automated pre-submission verification of the claim-to-source relationship — the specific check ICMJE now requires in writing.

## Built with

- [Zotero MCP](https://github.com/54yyyu/zotero-mcp) by 54yyyu
- [Downloader](https://github.com/AharonR/Downloader)
