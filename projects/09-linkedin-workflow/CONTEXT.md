# Project 9: LinkedIn outbound workflow (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "9 ..." tab of the build program doc.

## 1. What I'm building
I add people by form with what I noticed. Gemini drafts a connection note and first message. A 9:00 digest lists at most 10 people. I send everything by hand on LinkedIn and click a Done link to move their status.

**What it proves to a hiring manager:** I can run LinkedIn outreach without automation that breaks LinkedIn's rules.

**Estimated time:** 1 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** Nothing strict. Uses the Gemini key.
- **Feeds into:** 10 (LinkedIn steps)

## 3. Inputs ready? (tick what is true)
- [ ] Gemini key
- [ ] SMTP credential

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n Form, Basic LLM Chain, Webhook | Queue and digest | Google Gemini(PaLM) Api, Gmail SMTP |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `linkedin_queue` | create and write | key, name, title, company, profile_url, noticed, track, status, note, first_message, next_on |
| `touches` | write | channel = linkedin |

## 6. Workflows
- `P9A add person` (form)
- `P9B morning digest` (9:00)
- `P9C mark done` (webhook GET /li-done)

## 7. Rules I keep in this project
- No tool ever touches LinkedIn. I press every button.
- Gemini gets title and company only, not names or links.

## 8. Definition of done
- [ ] Duplicate profile test passes
- [ ] Double click on Done fixed with a check
- [ ] Folder pushed: 3 exports, status diagram, digest screenshot with invented people, linkedin-rules.md, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- How many people a day I can handle (max 10):

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/09-linkedin-workflow`
