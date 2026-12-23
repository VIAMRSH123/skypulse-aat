# Placeholder inventory

The graded deliverables still contain template text where the four team members' names and USNs
belong. This file records exactly where, so the placeholders can be replaced **in the source
files** (Word, PowerPoint, the Presenter Guide's source) and the PDFs re-exported. Nothing here has
been filled in or guessed, and no deliverable was edited.

Found by searching the text of each file (`pdftotext -layout` for the PDFs, `python-pptx` for the
deck). Page numbers below are **PDF page indices** (the first page of the file is 1), not the
printed page numbers; where they differ the printed number is given.

## Placeholder tokens

| Token | Stands for |
|---|---|
| `AAAA` | Member 1, CEO |
| `BBBB` | Member 2, CTO |
| `CCCC` | Member 3, Head of Flight Operations (COO) |
| `DDDD` | Member 4, Head of Finance & Partnerships (CFO) |
| `1BM23CSxxx` | A USN (all four members) |
| `Name` / `USN` | Blank row labels on the deck's title slide |
| `Member 1` to `Member 4` | The same four people, as speakers in the Presenter Guide |

The mapping of AAAA to Member 1 and so on is read from the role tables in the report and the
Presenter Guide (slide 8 of the guide lists CEO as Member 1, CTO as Member 2, COO as Member 3 and
CFO as Member 4).

## `SkyPulse_AAT_Report.pdf` (and `.docx`)

| PDF page (printed) | Location | Placeholder text |
|---|---|---|
| 1 (cover) | "By" block | `AAAA (1BM23CSxxx)`, `BBBB (1BM23CSxxx)`, `CCCC (1BM23CSxxx)`, `DDDD (1BM23CSxxx)` |
| 3 (1) | Section 1.2, Table 1.1 "Principals of SkyPulse" | Four rows, each `AAAA`/`BBBB`/`CCCC`/`DDDD` with USN `1BM23CSxxx` |
| 22 (20) | Section 8.4, Table 8.2 "Management team" | `AAAA` (CEO) |
| 23 (21) | Section 8.4, Table 8.2, continued | `BBBB` (CTO), `CCCC` (Head of Flight Operations), `DDDD` (Head of Finance & Partnerships) |

That is 8 placeholder tokens on the cover, 8 in Table 1.1, 1 on page 22 and 3 on page 23.

## `SkyPulse_AAT_Presentation.pptx`

| Slide | Location | Placeholder text |
|---|---|---|
| 1 | "Presented by" box | Four lines of `Name` and `USN` with no values |
| 8 | Organisational plan, four role boxes | `CEO: AAAA`, `CTO: BBBB`, `COO: CCCC`, `CFO: DDDD` |

## `SkyPulse_Presenter_Guide.pdf`

The guide assigns slides to "Member 1" to "Member 4". Its own cover note says: *Replace
"Member 1–4" with your team's names.* Occurrences by PDF page:

| PDF page | Where |
|---|---|
| 1 | Speaker-allocation table (slides 1-3, 4-5, 6-7, 8-10, 11) and the replace-names note |
| 2 | Section headers for slides 2-4 and the slide 2 and 3 script labels |
| 3 | Slide 4 script label |
| 4 | Slide 5 header and script label |
| 5-10 | Slide 6 and 7 headers and script labels (one each per page) |
| 11 | Slide 8 header and the role table (Member 1 to 4 against CEO, CTO, COO, CFO) |
| 12 | Slide 8 script, which also names speakers inline as `[Member 1]`, `[Member 2]`, `[Member 3]` |
| 13-15 | Slide 9 and 10 headers and script labels |
| 17-18 | Slide 10 script label and slide 11 script label |

The page counts above come from matching the strings `Member N` and `[Member`; a script label
and a header on the same page are counted together.

## Not placeholders

`SkyPulse_Financial_Model.xlsx` was searched cell by cell (`openpyxl`, all sheets) and contains
none of these tokens. The report text outside the four places above contains none either.

## For VB

The four names, four USNs and the member-to-role mapping are the only inputs needed. They are not
recorded anywhere in this repository, so they have to come from you.
