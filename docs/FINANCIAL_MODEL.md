# Financial model guide: `SkyPulse_Financial_Model.xlsx`

How the workbook is wired, read cell by cell with openpyxl (formulas) and checked by recalculating a
**copy** in LibreOffice. The workbook itself was not opened for writing or re-saved.

All money is in ₹ lakh unless a row says otherwise. Columns C to G are Y1 to Y5 (FY27-28 to FY31-32);
column H holds a source or note. The workbook has 9 sheets and 389 formulas. `Assumptions` and `Sources`
hold none.

## Flow

```
Assumptions ──> Revenue ──────────────┐
     │                                 ├──> P&L ──> Cash Flow ──> Balance Sheet
     └────────> Costs & Capex ────────┘      │          │
                                              └──> Investment Analysis
Assumptions + Costs & Capex + P&L + Cash Flow ──> Sources & Uses
```

Only `Assumptions` takes inputs (blue cells; yellow cells are the key levers). Change a value there and the
rest recalculates.

## Sheets

| Sheet | Purpose | Driven by (Assumptions rows) |
|---|---|---|
| `Assumptions` | Every input, five years wide, with a source note per row. Sections: Operations (rows 6-10), Pricing & contracts (12-17), Variable cost per delivery (19-23), Fixed operating costs (25-36), Capital expenditure (38-41), Funding & valuation (43-47). | n/a (inputs) |
| `Revenue` | Fleet size, deliveries, and the four revenue streams. | Hubs (6) x drones per hub (7) gives fleet. Deliveries = fleet x deliveries/drone/day (8) x operating days (9). Emergency share (10) splits them. Fees (12, 13), subscribers (14) x monthly fee (15) x 12, and district contracts (16) x value (17). |
| `Costs & Capex` | Variable cost, fixed operating cost, capex and depreciation. | Variable cost per delivery = sum of rows 19-23, times total deliveries. Hub staff (hubs x rows 25-30), rent (31), insurance (fleet x 32), corporate team (33), marketing (% of revenue, 34), regulatory (35), cloud (36). Capex: drones (fleet x 38), hubs (6 x 39), platform (40). Depreciation (41). |
| `P&L` | Revenue to PAT: gross profit, EBITDA, depreciation, PBT, tax, PAT, margins. | Tax rate (43). |
| `Cash Flow` | PAT plus depreciation, less capex, plus funding; closing cash and an OK/SHORTFALL check. | Founders' capital (44), SISFS grant (45), equity raised (46). |
| `Balance Sheet` | Cash, net fixed assets, share capital, grant reserve, retained earnings, and a BALANCED/ERROR check. | Funding rows 44-46 via cumulative sums. |
| `Investment Analysis` | Free cash flow, NPV, terminal value, enterprise value, IRR, payback; break-even; unit economics against road transport. | Discount rate (47). Road cost 2,902, road time 240 min and drone time 50 min are hard-coded inputs on this sheet (rows 26-28), not on `Assumptions`. |
| `Sources & Uses` | Launch-phase (Y1 + Y2) funding sources against applications, with a check. | Funding rows 44-46; applications come from `Costs & Capex`, `P&L` and `Cash Flow`. |
| `Sources` | 12 numbered references behind the assumptions. Text only. | n/a |

## Mechanics worth knowing

- **Fleet and capex.** Y1 capex covers the whole opening fleet and hubs (`Costs & Capex!C18:C19`
  link to `Revenue!C6` and `Assumptions!C6`). Y2 to Y5 buy only the increment over the previous year.
- **Depreciation** is cumulative capex divided by asset life (`Costs & Capex` row 24). No asset is ever
  fully depreciated within five years.
- **Tax** (`P&L` row 15) is `MAX(0, MIN(PBT, cumulative PBT)) x rate`. No tax is paid until cumulative losses
  are absorbed.
- **Cash Flow** has no working capital line and no debt.
- **Terminal value.** `Investment Analysis!C12` is `Y5 FCF x 5 x Y5 discount factor`. For the IRR the Y5
  cell (`G10`) is `G6 x 6`, meaning Y5 FCF plus 5x FCF.
- **Break-even** (row 20) is `(fixed costs + depreciation - subscription revenue - contract revenue) / (average fee
  per delivery - variable cost per delivery)`. Margin of safety is `(actual - break-even) / actual`.
- **Row 25 label.** "Fully loaded cost per delivery" is headed "per emergency delivery" but divides by
  *total* deliveries (`Revenue!C7`).
- **Cached values.** The file as stored carries no cached results (openpyxl `data_only` returns `None`
  for every formula cell), so a viewer that does not recalculate shows blanks. Excel and LibreOffice
  calculate on open.

## Recalculated outputs

A copy of the workbook was recalculated in LibreOffice (headless) to confirm the model reproduces the
figures quoted on slide 10 of the deck:

| Output | Cell | Recalculated |
|---|---|---|
| Total revenue Y1 to Y5 | `Revenue!C15:G15` | 221.4, 573.9, 1,153.8, 1,899.0, 2,977.7 |
| PAT Y1 to Y5 | `P&L!C16:G16` | -104.1, -29.8, 140.9, 342.3, 695.4 |
| Enterprise value | `Investment Analysis!C13` | 1,227.7 (₹12.3 Cr) |
| IRR | `Investment Analysis!C14` | 74.1% |
| Payback | `Investment Analysis!C15` | Y5 FY31-32 |
| Fully loaded cost per delivery, Y1 and Y5 | `Investment Analysis!C25`, `G25` | ₹1,644 and ₹740 |
| Margin of safety, Y3 | `Investment Analysis!E22` | 23.0% (negative in Y1 and Y2) |
| Total sources | `Sources & Uses!B10` | 1,170 (₹11.7 Cr) |
| Checks | `Cash Flow` row 14, `Balance Sheet` row 16, `Sources & Uses!B18` | all OK / BALANCED |

These match the README's headline figures. Cross-document comparison is a separate backlog item (B4).
