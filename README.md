# Round 1 Construction Project Hunt Skill

An AI skill that guides a student team through **Round 1 (Project Mapping)** of the **Construction Project Hunt 2026** contest.

The contest is a market-research challenge in partnership with MCR Engineers (Canada). In Round 1, teams shortlist Ho Chi Minh City construction projects that could suit **Thermal Caisson (TC)** technology, using desk research and the organizers' worksheet.

## What the skill does

- Explains the Round 1 scope: HCMC only, under construction (foundation not finished) or preparing to commence, and foundation finished = out of scope
- Gives an 8-step workflow, from setting up a shared worksheet to submitting and preparing for Round 2
- Explains how to fill each column of the organizers' worksheet
- Includes Vietnamese search terms for finding projects
- Includes a review checklist to run before submitting
- Tells the AI not to invent projects, links, or foundation depths

## What's inside

```
round-1-construction-project-hunt/
├── SKILL.md                 Main skill file: scope, workflow, honesty rules
├── assets/
│   └── Construction_Project_Hunt_Round_1_Report_Worksheet.xlsx
│                            The organizers' official Round 1 worksheet
└── references/
    └── worksheet-guide.md   Plain-text copy of the worksheet's Read Me
                             and column definitions
```

## How to use it

1. Download or copy the `round-1-construction-project-hunt` folder.
2. Give the folder to your AI tool as a skill. If your tool doesn't support skills, upload `SKILL.md` and `worksheet-guide.md` at the start of a chat and ask it to follow them.
3. Ask things like "help me find Round 1 projects" or "check if this project is in scope".

Keep the folder structure as it is, because `SKILL.md` points to the files in `assets/` and `references/`.

## Important notes

- This skill is a student team's own summary of the contest materials. **The organizers' worksheet and briefing always win** if anything differs.
- Statements about which building types fit best (large commercial buildings such as offices, malls, hotels and hospitals) are the team's reasoning, not an organizer rule.
- Round 1 runs 30/11/2026 - 03/12/2026. Round 2 runs 05/12/2026 - 16/12/2026. The Final Seminar is on 17/12/2026.
