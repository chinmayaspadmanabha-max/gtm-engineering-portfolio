# Project 14: Campaign analysis agent (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "14 ..." tab of the build program doc.

## 1. What I'm building
Code calculates reply rates with 95% ranges and refuses below 30 sends per variant. Only then an agent explains the result, checks tier as a simpler explanation, and proposes one change to test. I approve or reject, and it is logged.

**What it proves to a hiring manager:** I know when data is too thin to act on.

**Estimated time:** 1 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 8 and 10 (touches with variants); 3 (scores, as the agent's tool)
- **Feeds into:** 15

## 3. Inputs ready? (tick what is true)
- [ ] 3 made-up test files of 200 rows with a known answer: real winner, no difference, tier bias

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n AI Agent with a Data table tool | Explaining | Google Gemini(PaLM) Api, Gmail SMTP |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `touches` | read | variant, replied, reply_type |
| `scores` | agent tool | tier |
| `experiments` | write | name, hypothesis, started, result, decision |

## 6. Workflows
- `P14 campaign analyst` (Monday 9:00)

## 7. Rules I keep in this project
- The model never calculates numbers.
- One change at a time.
- No advice under 30 sends per variant.

## 8. Definition of done
- [ ] Agent tested on 3 known-answer files, score out of 3
- [ ] Folder pushed: export, test files with outputs, experiments.csv, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Whether to analyse one track or both:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/14-campaign-agent`
