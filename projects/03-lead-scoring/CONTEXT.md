# Project 3: Automated lead scoring (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "3 ..." tab of the build program doc.

## 1. What I'm building
Every account gets a score out of 100 (fit up to 60, fresh intent up to 40), a tier A, B or C, and a sentence of reasons. Built in n8n and again in Python, and compared with my own Day 2 tiers.

**What it proves to a hiring manager:** I can turn judgement into rules, write them in two languages, and measure them.

**Estimated time:** 1 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 1 (`accounts`); 2 (`signals`)
- **Feeds into:** 4 (which accounts to research); 8 (who to email); 13 (reply rate by tier)

## 3. Inputs ready? (tick what is true)
- [ ] Both tables filled
- [ ] My Day 2 manual tiers (4 A, 22 B, 12 C)
- [ ] Python installed (Microsoft Store)

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n | Scoring workflow | none |
| Python | score.py check | none |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `accounts` | read | all fit columns |
| `signals` | read | domain, type, posted_at |
| `scores` | upsert | domain, fit, intent, score, tier, reasons |

## 6. Workflows
- `P3 lead scoring` (manual for now)

## 7. Rules I keep in this project
- `fit`, `intent`, `score` must be Number columns.
- Change at most one rule after comparing, and write down why.

## 8. Definition of done
- [ ] Scores for every account, 10 reasons read out loud
- [ ] Python and n8n give the same tiers
- [ ] 3x3 comparison table with my Day 2 tiers
- [ ] Folder pushed: export, score.py, scores.csv, comparison, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- My own 4 fit rules for the job search track:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/03-lead-scoring`
