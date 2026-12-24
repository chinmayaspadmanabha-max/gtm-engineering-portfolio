# Project 15: End-to-end GTM engine (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "15 ..." tab of the build program doc.

## 1. What I'm building
A conductor workflow runs signals, scoring, research, sequence and HubSpot sync each weekday at 8:30, logs every step, emails a morning report, has an off switch and an error workflow that can pause sending. Then 5 days live, 6 failure drills, a case study and a 3-minute video.

**What it proves to a hiring manager:** I can run all of it as one maintainable system and explain it to a hiring manager.

**Estimated time:** 3 plus 5 days live day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** All earlier projects
- **Feeds into:** My job applications and interviews

## 3. Inputs ready? (tick what is true)
- [ ] Every project's workflow published with When executed by another workflow
- [ ] `config` table with paused, max_research, track

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n Execute Sub-workflow, Error Trigger | Conductor and alerts | all credentials above |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `config` | create, read | paused, max_research, track |
| `runs` | write | run_at, workflow, status, items, note |

## 6. Workflows
- `P15 GTM engine` (weekdays 8:30)
- `P15 error handler` (Error Trigger)

## 7. Rules I keep in this project
- Turn off old separate schedules so nothing runs twice.
- Auto-pause if P10A or P7C fails twice in a day.
- Mark what is simulated in every number.

## 8. Definition of done
- [ ] contracts.md table filled
- [ ] 6 drills with expected vs actual
- [ ] 5-day live log
- [ ] CASE_STUDY.md and video
- [ ] Root README rewritten, repo pinned

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- What I would buy first with a real budget:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/15-gtm-engine`
