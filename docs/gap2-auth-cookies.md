# Gap 2 — Auth Cookies for Paywalled Publishers

**Status:** Not configured. Run the steps below to unlock Springer, Elsevier, and Oxford coverage in the Downloader fallback (Step D).

---

## Why this matters

Without browser cookies, Step D succeeds only for open-access sources (arXiv, PubMed PMC). Paywalled publishers fail as follows:

| Publisher | Without cookies | With institutional cookies |
|---|---|---|
| Elsevier / ScienceDirect | EXIT:0, HTML paywall page → `unverifiable` | PDF downloaded |
| Springer | EXIT:2, `all resolvers failed` → `unverifiable` | PDF downloaded |
| Oxford Academic | EXIT:2, `authentication required` → `unverifiable` | PDF downloaded |
| Wiley | EXIT:0, PDF downloaded (magic-byte check handles ext) | Same |
| arXiv / PubMed | EXIT:0, PDF downloaded | Same |

Estimated Step D success rate: ~20–30% without cookies, ~60–80% with institutional access.

---

## Steps

**1. Capture cookies for each publisher**

Run from your terminal (requires institutional access via browser):

```bash
/Users/ar2463/Documents/GitHub/Downloader/target/release/downloader auth capture --save-cookies
```

This opens a browser window. For each publisher, log in through your institution's SSO portal. The CLI saves the session cookies automatically.

Repeat for each of: Elsevier, Springer, Oxford Academic.

**2. Verify cookies work**

Test the three previously-failing DOIs:

```bash
DOWNLOADER=/Users/ar2463/Documents/GitHub/Downloader/target/release/downloader

# Elsevier
mkdir -p /tmp/cv_test_elsevier
$DOWNLOADER --output-dir /tmp/cv_test_elsevier "10.1016/j.neuron.2019.04.031" 2>&1; echo "EXIT:$?"
ls /tmp/cv_test_elsevier/
head -c 5 /tmp/cv_test_elsevier/* | grep -q '%PDF' && echo "IS_PDF" || echo "NOT_PDF"

# Springer
mkdir -p /tmp/cv_test_springer
$DOWNLOADER --output-dir /tmp/cv_test_springer "10.1007/s00221-021-06123-5" 2>&1; echo "EXIT:$?"
ls /tmp/cv_test_springer/

# Oxford
mkdir -p /tmp/cv_test_oxford
$DOWNLOADER --output-dir /tmp/cv_test_oxford "10.1093/cercor/bhz038" 2>&1; echo "EXIT:$?"
ls /tmp/cv_test_oxford/
```

Expected after auth: EXIT:0, file present, magic-byte check returns `IS_PDF`.

**3. Update findings doc**

Add results to `docs/todo5-downloader-findings.md` under a new "Gap 2 resolution" section. Update the success-rate estimates if they differ from the ~60–80% projection.

---

## Note on cookie expiry

Session cookies expire (typically 24–72h for Elsevier/Springer, up to 30 days for Oxford). Re-run `auth capture --save-cookies` if Step D starts returning `authentication required` again after working.
