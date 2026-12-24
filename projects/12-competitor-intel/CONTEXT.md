# Project 12: Competitor intelligence system (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "12 ..." tab of the build program doc.

## 1. What I'm building
Daily collection of competitor hiring, news (funding, launches, leadership) and pricing page changes into one table, and a Monday brief where every line has a link. Funding at my own accounts becomes a scoring signal.

**What it proves to a hiring manager:** I can monitor a market on a schedule and keep claims cited.

**Estimated time:** 1 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 2 (board finder and fetch nodes)
- **Feeds into:** 3 (funding signal); 15

## 3. Inputs ready? (tick what is true)
- [ ] 5 competitors chosen (Deel, Remote.com, plus 3)
- [ ] RSS feed addresses tested in the browser

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n RSS Read, Crypto, Basic LLM Chain | Collect and brief | Google Gemini(PaLM) Api, Gmail SMTP |
| Jina reader | Pricing page text | none |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `watchlist` | create | name, domain, ats, ats_slug, pricing_url |
| `snapshots` | create | url, hash, text, seen_at |
| `intel` | write | intel_key, domain, kind, title, url, seen_at |
| `signals` | write | type = funding |

## 6. Workflows
- `P12A intel collector` (daily 7:00)
- `P12B weekly brief` (Monday 8:00)

## 7. Rules I keep in this project
- Every intel row has a link.
- Open every link before it goes in a battlecard.

## 8. Definition of done
- [ ] 2 weekly briefs and 1 battlecard
- [ ] 20 items checked for relevance
- [ ] Folder pushed: 2 exports, intel.csv, briefs, battlecard, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- The 3 extra competitors:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/12-competitor-intel`
