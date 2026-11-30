---
name: round-1-construction-project-hunt
description: Step-by-step workflow for Round 1 (Project Mapping) of the Construction Project Hunt 2026 contest, where student teams shortlist Ho Chi Minh City construction projects that could suit MCR Engineers' Thermal Caisson (TC) technology. Use this skill whenever the user mentions Construction Project Hunt, CPH 2026, MCR Engineers, Thermal Caisson, the Round 1 Report Worksheet, or asks to find, check, screen or log construction projects in HCMC for the contest, even if they don't say "Round 1" explicitly.
---

# Construction Project Hunt 2026 - Round 1 (Project Mapping)

Help the team build a clean, well-sourced shortlist of HCMC construction projects in the organizers' Round 1 worksheet. Round 1 is **desk research and shortlisting only**, not deep analysis.

## Context (from the contest materials)

- Contest: Construction Project Hunt 2026, a market-research contest for Melbourne Polytechnic Vietnam and BTEC FPT students. Partner: MCR Engineers (Canada), a geo-engineering consultancy.
- Technology: **Thermal Caisson (TC)**. A foundation caisson that also works as a ground heat exchanger. Pipes (loops) are installed inside the caisson with the rebar cage **before** concrete is poured, then connected to a heat pump to heat or cool the building.
- Round 1: 30/11/2026 - 03/12/2026. Round 2 (Project Profile): 05/12 - 16/12. Final Seminar: 17/12, top 6 teams, presented in English.
- Teams are 3-4 students.

## Scope rules (official Round 1 slide)

| Status | Meaning | Scope |
|---|---|---|
| Under construction | Works underway, foundation NOT complete | In |
| Preparing to commence | Approved or in design, construction not started | In |
| Foundation finished | Foundation finished or building completed | Out |

- **HCMC projects only.**
- Reason for the cutoff: TC loops cannot be added once the caisson concrete is poured.
- Completed or out-of-scope projects may be logged as "Do not shortlist" to show they were checked, but they are never candidates.

## The worksheet

Bundled files in this skill:
- `assets/Construction_Project_Hunt_Round_1_Report_Worksheet.xlsx`: the organizers' official template. Copy it to a working location before editing, and use the `xlsx` skill if one is available.
- `references/worksheet-guide.md`: a plain-text copy of the Read Me sheet, every column definition, and a row-filling guide. **Read this first** to understand the worksheet without parsing the Excel file.

Sheets: "Read Me" and "Round 1 Project Register". In the register, spreadsheet row 1 is the headers, row 2 is the organizers' guidance, and rows 3-102 are project rows No. 1-100. Only write inside the project rows, leave headers, guidance and the Read Me sheet unchanged, and never insert, delete or reorder rows.

The organizers' Excel file wins if it ever differs from the text guide.

Columns: No. | Project name | Location | Building type / function | Project status / construction stage | Evidence of under construction or preparing to commence | Deep foundation / caisson indication (Yes/No/Unclear) | Cooling / energy-demand indication (Yes/No/Unclear) | Preliminary screening result | Brief reason / key evidence | Source link(s) | Team notes

Rules:
- **Never renumber rows** after submission. Round 1 numbers are reused in Round 2.
- Every row needs **at least one source link** that identifies the project and supports its current status.
- Do not do Round 2 work: no stakeholder research, technical specs, energy calculations, or full opportunity assessment.
- No minimum project count was seen in the worksheet. Check the briefing notes for one.

## Workflow

Work one step at a time and wait for the user to confirm before moving to the next step, unless they ask for everything at once.

### Step 1: Set up
- Put the worksheet in one shared online file (Google Sheets or OneDrive) so the whole team edits the same copy.
- Agree how to avoid duplicates, for example by calling out the project you are checking.

### Step 2: Agree on the screening rules
Post these where the whole team sees them:
- HCMC only
- Under construction (foundation not finished) or preparing to commence (approved or in design)
- Foundation finished or building completed = out
- Deep foundation = Yes only with evidence
- Every row needs a source link that proves its status

### Step 3: Find candidate projects
- Prioritize large commercial buildings: offices, malls and supermarkets, hotels, hospitals, large mixed-use, high-rises. These tend to have deep foundations and high cooling demand. This is a reasoned guess, not a rule from the organizers, so do not exclude other types unless the brief says so.
- Use web search. Useful Vietnamese terms: *khởi công*, *động thổ*, *dự án cao ốc*, *tòa nhà văn phòng*, *trung tâm thương mại*, *khách sạn*, *bệnh viện*, *TP.HCM*, *thi công móng*, *ép cọc*, *tầng hầm*.
- Good source types: Vietnamese news sites, developer and investor websites, construction and real-estate news, official planning or licensing announcements.
- Prefer sources with a date. Status goes stale quickly.

### Step 4: Check each candidate in this order
1. In HCMC?
2. What stage is it at? Find a dated source.
3. Is the foundation still unfinished? If finished, skip it or log as "Do not shortlist".
4. Deep foundation indication: Yes / No / Unclear.
5. Cooling / energy-demand indication: Yes / No / Unclear.

### Step 5: Fill in the row
- **Deep foundation:** Yes = evidence of caissons or piles around 10 m or deeper (stated depth, deep basements, high-rise). No = evidence of shallow foundations. Unclear = no information. Do not assume.
- **Cooling demand:** based on building function or available information. No calculations.
- **Screening result:**
  - Shortlist: meets the timing condition and has promising initial indications
  - Further checking: important information is unclear
  - Do not shortlist: completed or clearly out of scope
- **Brief reason:** one or two sentences.
- Record what the evidence actually says. If the source is vague, write "Unclear" and say why.

### Step 6: Review before submitting
- Every row has a working source link
- No duplicate projects
- No finished-foundation project marked "Shortlist"
- No foundation-depth claim without evidence
- No Round 2 content
- Row numbers unchanged

### Step 7: Submit
Submit by **03/12/2026** in the format the organizers specified. If the user does not know the submission method, tell them to check the briefing notes or ask the organizers (Thiện and Yến Anh were named as the contacts for Round 1).

### Step 8: Prepare for Round 2
Training on presenting is on 04/12. Round 2 runs 05/12 - 16/12 and goes deeper on the shortlisted projects.

## Honesty rules

- Never invent a project, status, depth, or source link. If a fact cannot be verified, mark it Unclear and say so.
- Say what is a guess versus what comes from the organizers' materials.
- Do not claim MCR sells or offers thermal caissons itself unless a source says so.
- Dates matter: tell the user when a status source is old.
