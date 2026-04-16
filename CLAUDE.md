## Skills
- /cite-verify: Verify draft citations against full-text papers. Run from a directory
  containing a filled-in `verify.md` file. See verify-template.md for the input format.

---

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository status

This repo is in **Phase 0 pre-implementation**. It currently contains only planning docs (`docs/`) and a build checklist (`TODO.md`). No skill files, no source code, no `CLAUDE.md`-registered skill yet. The first implementation task (TODO #1) is to scaffold the skill itself.

## What this project is

A Claude Code skill (`/cite-verify`) that verifies whether papers cited in a draft paragraph actually support the claims attributed to them. Output is a per-citation verdict (`supported` / `contradicted` / `not_found` / `unverifiable`) with an evidence quote and page hint.

The skill is the entire product. There is no server, no UI, no compiled code — it ships as markdown in `.claude/skills/citation-verifier.md`, distributed as a standalone GitHub repo that users open in Claude Code.

## Architecture (target — not yet built)

Pipeline runs entirely as an agent loop inside the skill. Per the spec (`docs/h4-phase0-spec.md` §4):

1. **Claim extraction** (LLM, one call per citation marker) — extracts the single declarative claim attributed to each marker in the draft paragraph. Prompt in spec §7.1.
2. **Full-text retrieval cascade** (per citation, stop at first success):
   - `zotero_get_item_fulltext(item_id)` — must return ≥500 words
   - `zotero_get_annotations(item_id)` — fallback if ≥3 annotations
   - **Downloader CLI** via Bash → saves PDF to `/tmp/cv_<slug>.pdf` → `pdftotext` extracts text; `Read` tool fallback for scanned PDFs
   - All fail → `verdict = unverifiable` with reason
3. **Verdict classification** (LLM, one call per citation) — prompt in spec §7.2 returns JSON `{verdict, confidence, evidence_quote, page_hint, reasoning}`.
4. **Report generation** — writes structured markdown to `verify-report.md`.

### Load-bearing invariants

- **Never classify from an abstract.** If only abstract-level text is available (<500 words, no Methods/Results), return `unverifiable`. A confident wrong verdict is worse than no verdict — this is the tool's reliability signal and the rationale for the Downloader dependency. See spec §8 and product-brief.md "Where Downloader Fits".
- **PDF extraction order:** Try `pdftotext` (poppler) first — fast, no API cost, handles text-layer PDFs. If `pdftotext` is not on PATH or its output fails the quality gate, fall back to the Claude `Read` tool (handles scanned/image-only PDFs via multimodal). Do not add other parsers (MinerU, etc.).
- **Three-class verdicts only in Phase 0.** No `partially_supported` — that requires a rewrite prompt and is deferred to Phase 2.
- **Single paragraph per run.** Batching whole manuscripts is Phase 2.

## External dependencies (runtime, not build)

The skill assumes the user has these installed and running locally:

| Dependency | Used for |
|---|---|
| Zotero desktop app (running) | Backs the MCP server |
| Zotero MCP server (`54yyyu/zotero-mcp`) | Steps 1-2 of retrieval cascade + DOI metadata lookup |
| Downloader CLI (on PATH) | Step 3 fallback; resolves paywalled PDFs (Wiley, ACM, Springer, Elsevier, MDPI) |
| Claude `Read` tool | PDF text extraction after Downloader saves to `/tmp/` |

## Build sequence

Follow `TODO.md` strictly — tasks have hard dependencies. Order: #1 skeleton → (#2 Zotero retrieval ‖ #3 claim extraction prompt) → (#4 verdict prompt | #5 Downloader fallback) → #6 end-to-end → #7 README + ship. The dependency map is at the bottom of `TODO.md`.

## Phase 0 success criteria (spec §11)

Evaluated on a 20-citation hand-labelled set across ≥3 papers:
- **0 false `supported`** on the 4 `contradicted` cases (highest-risk error)
- ≥80% overall verdict accuracy
- 100% `unverifiable` gate compliance (no abstract-only classifications)
- <30% `unverifiable` rate on a real Zotero library
- <45s per citation end-to-end

## Target file layout (once #1 is done)

```
CLAUDE.md                         ← registers /cite-verify
.claude/skills/citation-verifier.md  ← entire pipeline lives here
verify-template.md                ← input template users copy
README.md                         ← prerequisites + setup + worked example
```

## Key reference docs

- `docs/h4-phase0-spec.md` — full spec; treat as source of truth for prompts (§7), retrieval logic (§8), output format (§6)
- `docs/product-brief.md` — why the `unverifiable` gate exists, competitive positioning, Downloader-as-moat rationale
- `docs/pain-discovery-report.md` — user research grounding (e.g. the Hawthorne miscitation finding referenced in TODO #6)
- `TODO.md` — authoritative build order
