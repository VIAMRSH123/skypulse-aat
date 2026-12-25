# Daily Commit Backlog

A queue of real work for this repo, top-priority first. A scheduled Claude Code agent takes the
**top unchecked item**, does it properly, verifies it, and commits.

This repo is **submitted coursework** (AAT, Management and Entrepreneurship 23CS7PCMNE, BMSCE) made of
binary deliverables only: `.docx`, `.pdf`, `.pptx`, `.xlsx`. There is no code and no test suite.

## Rules

1. **One item per run.** Finish it or leave it uncommitted.
2. **Additive only.** Never edit, re-export, re-save or "improve" any of the five deliverables. The
   graded work must stay byte-identical. Changes go in `README.md` and `docs/`.
3. **Verify before committing.** Confirm `git status` shows no deliverable modified. Every figure
   quoted in a doc must be read from the deliverable it is attributed to, and that file named.
4. **Never fabricate.** No team names, USNs, funding outcomes or market figures that are not already
   in the files. Placeholders (see B2) are for a human to fill.
5. **No filler commits.** If no item can be done honestly, make no commit and say why.
6. Stage named paths only (no `git add -A`). Conventional commit messages, with a body saying why.
7. Tick the item and append to the Log below in the same commit.

---

## Queue

- [x] **B1 — Expand `README.md`.** Today it is a four-row file table. Add: the one-paragraph
      venture summary (drone-based cold-chain delivery of blood, anti-snake venom and drugs in
      Karnataka, hub-and-spoke from district hospitals), the report's 12 sections and page numbers
      (report PDF is 32 pages, Presenter Guide 20), the 11-slide deck (note: the title says 10-slide
      but `ppt/slides/` holds 11 slides), and the headline financial figures taken verbatim from
      slide 10 of the deck. Say which file to open for which purpose.
- [x] **B2 — Placeholder inventory (document only, do not fill).** The deliverables still contain
      template text: `AAAA`/`BBBB`/`CCCC`/`DDDD` and `1BM23CSxxx` in the report (10 matches in the
      PDF), `Name  USN` on slide 1 and `CEO: AAAA`/`CTO: BBBB` etc. on slide 8, and `Member 1–4` in the
      Presenter Guide. Record the exact locations in a short `docs/PLACEHOLDERS.md` so VB can replace
      them in the source files. Do not edit the deliverables.
- [x] **B3 — Financial model guide, `docs/FINANCIAL_MODEL.md`.** The workbook has 9 sheets
      (Assumptions, Revenue, Costs & Capex, P&L, Cash Flow, Investment Analysis, Balance Sheet,
      Sources & Uses, Sources) and ~390 live formulas on the calculation sheets. Describe each sheet's
      purpose and which inputs on `Assumptions` drive it. Verify by reading the cells (openpyxl), not
      by guessing. Do not save the workbook.
- [ ] **B4 — Cross-check figures across the four documents.** Compare: total funding ₹11.7 Cr,
      Y3 break-even, 74% IRR, EV ₹12.3 Cr @ 18%, cost per delivery ₹1,644 → ₹740 vs ₹2,902, Y5
      revenue ₹29.8 Cr, and the four stress-test results, across report, deck, Presenter Guide and
      workbook. Write the result (matches and any discrepancies) to `docs/CONSISTENCY_CHECK.md`.
      Report discrepancies; do not resolve them in the graded files.
- [ ] **B5 — `.gitignore`** for Office lock files (`~$*`), `.DS_Store` and `*.tmp`. Only if the
      README/docs work above leaves a real reason; otherwise skip rather than pad.

## Needs a human (VB), do not attempt

- Fill in team names and USNs (B2 lists where).
- The report's confidentiality statement says it must not be shared without the founders'
  permission, yet the repo may be public. VB to decide whether the repo should stay public.
- Whether the real citations in the report's References section should be linked in the README.

## Log

2026-11-03 - audit - docs: add commit backlog for skypulse-aat
2026-11-29 - B1 - docs: expand README with venture summary, report/deck/guide structure and headline figures
2026-12-23 - B2 - docs: inventory template placeholders left in the deliverables
2026-12-25 - B3 - docs: add financial model guide from verified workbook formulas
