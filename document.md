# CRP assembly workflow page: notes and open questions

Companion to `index.html`. The page follows the `Baseline_gas` tab of `Rough_personnel_schedule-2.xlsx`; this file records how the sheet was read and what still needs an answer from the team.

## How the page reads the sheet

- Each task's headcount comes from its cell fill color (legend in Q4:Q12). Per-row sums match column O (“# Ppl”) on all 28 rows.
- Ten task cells use grey theme colors outside the legend; their values were fixed from the row totals, plus one assumption: cells with the same fill have the same value (needed for row 25, where I25 and J25 are both grey). The detailed table independently confirms EC install = 1.5 (AD5).
- **Half-person entries (0.5, 1.5, 2.5).** Each half is drawn as one dotted figure.
  - Rows with one half (6 rows): one dotted figure at that task. The sheet does not say what that person does for the rest of the row.
  - Rows with two halves (5 rows): the page *assumes* one person covers both, so it draws a single dotted figure. It is placed at the task with fewer whole people, so no active station appears empty.
- The big number on the page is the number of figures drawn (whole people plus one per dotted figure). The sheet total is shown beneath it.
- “Sheet:” labels in the side panel are copied verbatim from the cells, including the sheet's spelling “Grantry”.

## Open questions for the team

Answers to these may change what the page shows.

1. **What does a 0.5 in “# Ppl” mean?** 11 rows contain a half: 5 have two halves (Monday morning steps 1 and 2, Monday afternoon step 1, Tuesday morning step 1, Friday afternoon step 1) and 6 have a single half (Monday afternoon step 2, Thursday morning steps 1 and 2, Thursday afternoon step 1, Friday morning steps 1 and 2). The page draws a dotted person for a half. Where a row has two halves it *assumes* one dotted person splits their time between both; where a row has one, the sheet does not say what that person does for the rest of the row (a move? a break?). Question for the sheet author: in Monday afternoon step 2 (CE install 2 + Insert CRPa′ 2.5 = 4.5), is a fifth person on the floor, and doing what? Also: the ten grey task cells are not in the color legend, and seven of them render as the same grey (#BFBFBF) while meaning 0.5 (I2, J3) or 1 (I4, I24, I25, J27, K11). Could they be recolored with legend colors?
2. **Lone work in the evening.** One person does the cold test, boil-off and purge from 17:00 to 22:00. Is that allowed during cryogenic operations (oxygen-deficiency hazard)? Is that person also one of the five daytime people, which would make a 14-hour day?
3. **Cold box fill runs through lunch with one person** (Wednesday 8:00–17:00).
4. **Gantry crane lift at 0.5 people.** Is a crane lift with half a person's time acceptable?
5. **Missing assembly sub-step.** The detailed table lists “Third: AB + Jumpers” (40 min, 2 people), but no schedule row includes it. If it happens on the assembly table on Monday or Thursday morning, it fits as its own row (2 + 2.5 = 4.5 people on Monday, 2 + 1 = 3 on Thursday, about 190 of 240 min), but would exceed 5 people if run alongside an existing row.
6. **No slack in the afternoon.** The afternoon assembly sub-steps add up to 4.5 h in a 4 h slot. It only fits if CF tighten (30 min) runs alongside the edge-card step (120 min).
7. **Errors in the detailed-table headers.** “First (120 min)” covers sub-steps that add up to 80 min, and the “1/2 Day (3.17 hrs)” header leaves out the Fourth sub-step that the 3.17 h includes.
8. **“Move CRPa to Racks”** and the other move cells have no headcount. Who does the moves?
9. **Cold box timing.** The baseline has no warm-up row (the other tabs do), and no “open cold box” step. What temperature or dew point must be reached before Thursday's warm test and Friday's removal? Cell K27:K28 is an empty merged cell, and I27:I28 (work bench, Thursday afternoon) holds only a stray backtick; are labels missing?
10. **Naming.** Are CRPa and CRPb two full CRPs, or two halves of one CRP (making one CRP per week)?
11. **“Gas” baseline.** Does “Baseline_gas” mean the units are tested in cold nitrogen gas above an LN₂ pool rather than immersed? The step text says “cryogen”, but the map shows an LN dewar and the glossary lists LN₂.
12. **Frame tables.** The sheet has one “Lift Table: CF” column; the map shows a separate frame-install table and frame-prep table. Which is right?
13. **When do crates leave packed storage?** The sheet does not say.
14. **Where is the composite frame installed?** “CF install” (F4:H4, F26:H26) sits in the “Lift Table: Assembly” column, not “Lift Table: CF”, but the page moves the CRP to the frame tent for it, following the workflow slides. Which is right?
15. **Database desk location.** The page draws “CRP Entry” at a desk on the map. If data entry happens in an office outside the high bay, the sheet total in the high bay is lower on 8 rows, and the drawn count on 6.

## Repository notes

- The committed workbook includes all 15 tabs and an internal SharePoint path in `xl/workbook.xml`. Confirm this is acceptable if the repository is public.
- Other tabs describe off-nominal weeks (Fail Cold test, Fill delay, CE trouble, Mon./Fri. off, holidays); the page shows only the baseline.
- `.gitignore` excludes macOS `._*` and `.DS_Store` files.
