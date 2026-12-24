# Project 13: Pipeline dashboard (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "13 ..." tab of the build program doc.

## 1. What I'm building
Six SQL questions in DuckDB over my CSV exports (funnel, variant, tier, speed, which step replies, inbox load), and a public Data Studio dashboard with four blocks and a track filter.

**What it proves to a hiring manager:** I can write SQL and report on pipeline honestly.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** Most earlier projects, for data
- **Feeds into:** 14 (the numbers); 15 (case study)

## 3. Inputs ready? (tick what is true)
- [ ] CSV downloads of accounts, scores, research, touches, signals, visits, kept outside the repo
- [ ] DuckDB installed (winget DuckDB.cli)
- [ ] HubSpot deal export for pipeline value

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| DuckDB | SQL | none |
| Data Studio (free) | Dashboard | Google login |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `all of them` | export to CSV | only the columns each query needs |

## 6. Workflows
- No n8n workflow. funnel.sql plus 5 queries I write.

## 7. Rules I keep in this project
- Every Honey Money chart title says Simulated.
- Show the count beside every percentage.
- No names or emails in result files or the dashboard.

## 8. Definition of done
- [ ] 6 queries working
- [ ] Dashboard public and checked in a private window
- [ ] Folder pushed: 6 .sql files, result CSVs, dashboard link, metric-definitions.md, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- My stage probabilities for pipeline value:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/13-pipeline-dashboard`
