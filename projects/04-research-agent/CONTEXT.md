# Project 4: AI account research agent (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "4 ..." tab of the build program doc.

## 1. What I'm building
An AI agent reads up to 4 pages of each A-tier company's site and writes a short brief with a hook and a source link. A plain rule rejects briefs with weak evidence. Then Claude with Clay finds one buyer per account.

**What it proves to a hiring manager:** I can build an agent with tools and measure its errors. Start applying after this one.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 3 (`scores`)
- **Feeds into:** 8 (email hooks); 6 (agent pattern reused)

## 3. Inputs ready? (tick what is true)
- [ ] Gemini API key saved in n8n
- [ ] A-tier accounts in `scores`

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n AI Agent | Research loop | Google Gemini(PaLM) Api |
| Jina reader (r.jina.ai) | Reading web pages as text | none |
| Claude chat + Clay | Finding buyers | already connected |
| Hunter (free, 50 credits) | Job search emails by hand | Hunter login |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `scores` | read | domain, tier, reasons |
| `signals` | read | per domain |
| `research` | upsert | domain, summary, pain, hook, evidence_url, buyer_title, confidence |
| `contacts` | write | email, first_name, title, domain, track, linkedin_url, status |

## 6. Workflows
- `P4 research agent` (manual, loop with 15 second wait)

## 7. Rules I keep in this project
- Honey Money contacts get my own plus-address only, never a real email.
- No people data on GitHub.
- Send Gemini company facts only.

## 8. Definition of done
- [ ] Briefs for A-tier accounts
- [ ] 10 briefs graded out of 40, prompt improved once, both scores reported
- [ ] Contacts found and stored
- [ ] Folder pushed: export, system-prompt.md, eval.csv, 3 sample briefs, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Which buyer titles to target for the job search track:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/04-research-agent`
