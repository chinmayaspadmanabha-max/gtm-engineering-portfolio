# Project 2: Buying signal engine (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "2 ..." tab of the build program doc.

## 1. What I'm building
Every morning n8n reads the job boards (Greenhouse, Lever, Ashby) of all my accounts and emails me only new signals: finance and people hires or hiring outside the US for Honey Money, and GTM, growth or SDR roles for my job search.

**What it proves to a hiring manager:** I can call public APIs, handle three data formats, and spot buying timing without paid tools.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 1 (`accounts` table)
- **Feeds into:** 3 (intent points); 4 (research context); 12 (hiring watch)

## 3. Inputs ready? (tick what is true)
- [ ] `accounts` table filled
- [ ] SMTP credential working (for the digest)

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n | Two workflows | Gmail SMTP |
| Greenhouse, Lever, Ashby public job APIs | Open jobs per company | none, no key needed |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `accounts` | read, then update ats and ats_slug | domain, track, ats, ats_slug |
| `signals` | write | signal_key, domain, track, type, title, location, url, posted_at |

## 6. Workflows
- `P2A board finder` (manual): guesses and saves each company's job board
- `P2B signal engine` (daily 8:30): fetch, classify, drop repeats, email digest

## 7. Rules I keep in this project
- HTTP batching at 1 request a second.
- Check each found board belongs to the right company.

## 8. Definition of done
- [ ] Boards found for as many accounts as possible, the rest filled by hand
- [ ] Second run adds zero new rows (dedup works)
- [ ] 20 signals checked by hand, precision written down
- [ ] Folder pushed: 2 exports, signals.csv, screenshots, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Extra signal words I want to add to the patterns:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/02-signal-engine`
