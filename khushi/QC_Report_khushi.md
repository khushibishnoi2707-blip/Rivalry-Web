# QC Report — khushi

**Decision:** NON-SHIPPABLE
**Verdict (detailed):** FAIL
**Date:** 2026-06-15
**Task category:** Web Development (Online Gaming Website prototype)
**Budget tier:** UNSPECIFIED

---

## EXECUTIVE SUMMARY

The alignment defects from the prior run are resolved. The brief, instructions.md, and assets.pdf now agree on one documented-data model, the instruction file no longer references missing csv, xlsx, or json files, the H1 carries the folder id, the PRD carries Out of Scope and Acceptance sections plus an App Settings table, and the vague word "clean" is gone. Seventeen of nineteen checks pass. One CRITICAL check still fails: the rubric is rubrics.txt, while this QC accepts only rubric.yaml or rubric.docx. That single failure is a format and convention conflict, not a content defect, since the Fenrir task mandates rubrics.txt. Because the verdict logic treats any CRITICAL fail as FAIL, the Decision is NON-SHIPPABLE until the rubric format question is resolved. Check 4.1 is SKIPPED because no budget tier was supplied.

---

## SUMMARY TABLE

| Group | Checks | PASS | FAIL | SKIP |
|-------|--------|------|------|------|
| 1. Brief ↔ PRD/asset-doc Coverage | 2 | 2 | 0 | 0 |
| 2. instruction.md ↔ PRD Alignment | 6 | 6 | 0 | 0 |
| 3. Asset Correctness | 2 | 2 | 0 | 0 |
| 4. Fiverr Feasibility | 1 | 0 | 0 | 1 |
| 5. Rubric Integrity | 6 | 5 | 1 | 0 |
| 6. AI Slop | 2 | 2 | 0 | 0 |
| **TOTAL** | 19 | 17 | 1 | 1 |

---

## CHECK-BY-CHECK RESULTS

### Check 1.1: Brief Exists, Sets Concrete Scope, And Covers The Same Points As The PRD
**Severity**: CRITICAL
**Status**: PASS
**Evidence**: Brief present as overview.txt plus scope_of_work.txt. scope_of_work.txt:13 now reads "Sample data sets for users, games, rooms, events, and match results, documented in assets.pdf" and scope_of_work.txt:14 "A short list of app level settings ... documented in assets.pdf". assets.pdf carries both: §8 documents the data sets and §8.6 App Settings lists app_name, default_role, points, and feature toggles.
**Assessment**: Both directions of coverage hold; the data and settings points the brief makes are carried by the PRD.
**Fix**: _n/a_

### Check 1.2: No Hidden Requirements In instruction.md / PRD
**Severity**: CRITICAL
**Status**: PASS
**Evidence**: Profile (instructions.md "Leaderboard and Profile"), filters, room status, reviewer role, and settings all trace to scope_of_work.txt:11-14. Palette and typography in assets.pdf are elaboration of the brief's "free web friendly placeholder assets" authorization (overview.txt:5).
**Assessment**: Every requirement traces to a brief authorization.
**Fix**: _n/a_

### Check 2.1: PRD Exists In An Accepted Format
**Severity**: CRITICAL
**Status**: PASS
**Evidence**: assets.pdf is a valid 6-page PDF titled "Rivalry Web Assets Document".
**Assessment**: PRD present in an accepted extension.
**Fix**: _n/a_

### Check 2.2: Two-Freelancer Test: Same Requirements, Same Numerics, Same Constraints
**Severity**: CRITICAL
**Status**: PASS
**Evidence**: instructions.md "Deliverable Type | Static web app plus the documented sample data sets" matches assets.pdf §1 "Deliverable type: Static web app plus the documented sample data sets". Settings now in both (instructions.md Core Functionality item 4 vs assets.pdf §8.6). Leaderboard scoring identical (win 3, draw 1, loss 0) in instructions.md "Leaderboard and Profile" and assets.pdf §9. Room status open/full/closed in both. No csv/xlsx/json file or config.json mismatch remains.
**Assessment**: Two freelancers reading only one document would build the same product.
**Fix**: _n/a_

### Check 2.3: No Content Asymmetry
**Severity**: ERROR
**Status**: PASS
**Evidence**: assets.pdf now carries §11 Out of Scope and §12 Acceptance Criteria, matching instructions.md "Not Allowed" and "Acceptance Checklist". Palette and typography live in assets.pdf §4/§5 and instructions.md "About Rivalry Web" defers to assets.pdf for them.
**Assessment**: Every requirement area has a home in both documents.
**Fix**: _n/a_

### Check 2.4: instruction.md Is Self-Contained
**Severity**: ERROR
**Status**: PASS
**Evidence**: No external URLs or "as discussed" language; all data is the documented sample data sets in assets.pdf, referenced by relative name.
**Assessment**: A freelancer can complete the task from the bundled artifacts.
**Fix**: _n/a_

### Check 2.5: instruction.md Has Required Structure
**Severity**: ERROR
**Status**: PASS
**Evidence**: instructions.md:1 H1 "# khushi: Rivalry Web" carries the folder id `khushi`. Context, enumerated Deliverables with formats, and Scope Boundaries are all present.
**Assessment**: All four structural elements present.
**Fix**: _n/a_

### Check 2.6: Markdown Renders Cleanly + Length Appropriate
**Severity**: WARNING
**Status**: PASS
**Evidence**: Single H1, valid tables and lists, no orphan fences, no escape pollution, well over the 800-word software threshold.
**Assessment**: Markdown is clean and length is sufficient.
**Fix**: _n/a_

### Check 3.1: Every Referenced Asset Exists
**Severity**: ERROR
**Status**: PASS
**Evidence**: instructions.md no longer names users_sample.csv, games_catalog.csv, rooms_sample.csv, events_sample.csv, matches_sample.csv, leaderboard_view.xlsx, or config.json. The only referenced asset is reference_image.png (assets.pdf §13), which exists in the folder.
**Assessment**: Every referenced asset resolves.
**Fix**: _n/a_

### Check 3.2: Asset Properties Match The PRD Description
**Severity**: WARNING
**Status**: PASS
**Evidence**: assets.pdf §13 describes reference_image.png as showing the header, hero band, featured games tiles, rooms panel, and leaderboard; the PNG shows exactly those regions.
**Assessment**: The one resolvable asset matches its description.
**Fix**: _n/a_

### Check 4.1: Scope Is Realistic For The Supplied Budget Tier
**Severity**: ERROR
**Status**: SKIPPED
**Evidence**: No budget tier supplied in the invocation prompt; budget_tier = UNSPECIFIED.
**Assessment**: Cannot judge feasibility without a bracket.
**Fix**: _n/a_

### Check 5.1: Valid Rubric Format + Schema
**Severity**: CRITICAL
**Status**: FAIL
**Evidence**: The rubric is rubrics.txt. This QC accepts only `.yaml` or `.docx`. A `.txt` rubric is a wrong-extension fail per the schema rule.
**Assessment**: Content is well-formed (40 atomic numbered statements), but the file extension is outside the accepted set.
**Fix**: Re-save as rubric.yaml or rubric.docx, OR record a documented exception that the Fenrir task convention mandates rubrics.txt and overrides this QC format rule.

### Check 5.2: Every Rubric Item Traces To A Document (No Invented Criteria)
**Severity**: CRITICAL
**Status**: PASS
**Evidence**: The two previously untraced items are now anchored: Rubric 2 (first_last folder) traces to instructions.md Acceptance Checklist item 1, and Rubric 21 (no Markdown markers) traces to instructions.md Quality Control Checklist item 3. The dash and contraction rules (Rubrics 17-20) trace to Quality Control Checklist item 2. Content rubrics (35-39) trace to assets.pdf §4, §8, §9 and the reference image.
**Assessment**: Every rubric item traces to a line in instructions.md or assets.pdf.
**Fix**: _n/a_

### Check 5.3: No Duplicate Or Redundant Rubric Items
**Severity**: ERROR
**Status**: PASS
**Evidence**: Presence checks (Rubrics 5-10) and format checks (Rubrics 11-16) grade distinct properties; the dash-between-words and dash-between-numbers items are distinct.
**Assessment**: No two items pass or fail together for all deliverables.
**Fix**: _n/a_

### Check 5.4: Atomic + Falsifiable + No Vague Words
**Severity**: ERROR
**Status**: PASS
**Evidence**: Each of the 40 items is one binary check with no "and" joining two requirements and no banned vague word.
**Assessment**: Items are atomic, falsifiable, and free of vague vocabulary.
**Fix**: _n/a_

### Check 5.5: No Em-Dash / En-Dash / Hyphen Connectors In Rubric Items
**Severity**: ERROR
**Status**: PASS
**Evidence**: No rubric item uses a dash as a sentence connector.
**Assessment**: Zero connector dashes across all items.
**Fix**: _n/a_

### Check 5.6: Each Rubric Item Is Short
**Severity**: WARNING
**Status**: PASS
**Evidence**: Every rubric item is a single sentence.
**Assessment**: All items are within the two-sentence limit.
**Fix**: _n/a_

### Check 6.1: No Vague Vocabulary In Any Document
**Severity**: WARNING
**Status**: PASS
**Evidence**: "clean" was removed from instructions.md (brand tone, code quality row, final goal) and assets.pdf §3. A scan of overview.txt, scope_of_work.txt, instructions.md, assets.pdf, and rubrics.txt finds no banned vague word used normatively.
**Assessment**: No vague vocabulary remains.
**Fix**: _n/a_

### Check 6.2: Em-Dash Density Is Not AI-Slop High
**Severity**: WARNING
**Status**: PASS
**Evidence**: The project style forbids the dash character; all documents contain zero em-dashes. Density is 0 per 1000 words.
**Assessment**: Em-dash density is well under the threshold.
**Fix**: _n/a_

---

## CRITICAL FAILURES
1. Check 5.1 — Rubric is rubrics.txt; this QC accepts only .yaml or .docx. Convention conflict with the Fenrir mandate of rubrics.txt.

## ERROR FAILURES
_None_

## WARNING FAILURES
_None_

## HIDDEN REQUIREMENTS FOUND
_None_

## BRIEF ↔ PRD COVERAGE MISMATCHES
_None_

## SEMANTIC DRIFT BETWEEN instruction.md AND PRD
_None_

## UNRESOLVED OR MISMATCHED ASSETS
_None_

## INVENTED RUBRIC CRITERIA
_None_

---

## REQUIRED CHANGES BY FILE

| # | File to edit | Location (line / section / field) | Change to make | Related check(s) | Severity |
|---|--------------|------------------------------------|----------------|------------------|----------|
| 1 | rubric file (`rubrics.txt`) | whole file | Re-save as `rubric.yaml` or `rubric.docx`, OR record a documented exception that the Fenrir convention mandates `rubrics.txt`. | 5.1 | CRITICAL |

Per-file summary count:

| File | Total changes | CRITICAL | ERROR | WARNING |
|------|---------------|----------|-------|---------|
| `brief` (overview.txt / scope_of_work.txt) | 0 | 0 | 0 | 0 |
| `instructions.md` | 0 | 0 | 0 | 0 |
| PRD (assets.pdf) | 0 | 0 | 0 | 0 |
| rubric file (rubrics.txt) | 1 | 1 | 0 | 0 |
| Other (asset add / replace) | 0 | 0 | 0 | 0 |

---

## RECOMMENDED FIX ORDER

1. Resolve the rubric format question (Check 5.1): either convert rubrics.txt to rubric.yaml or rubric.docx, or record a documented exception that the Fenrir task convention mandates rubrics.txt.
2. Re-invoke this QC with a budget tier so Check 4.1 can run.

---

## HAND-OFF READINESS STATEMENT

NON-SHIPPABLE — the only blocker is the rubric file format (rubrics.txt rather than .yaml or .docx), a convention conflict with the Fenrir mandate; every content, coverage, alignment, asset, and AI-slop check passes.

---

_End of report._
