# Project 5: CRM automation and lead routing (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "5 ..." tab of the build program doc.

## 1. What I'm building
A lead sent to a webhook becomes one clean HubSpot contact, owned by the right rep slot by round robin, with a task due in 1 hour (A) or 24 hours (B). A second workflow emails reps about late tasks.

**What it proves to a hiring manager:** I can work with a CRM through its API without making duplicates.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** HubSpot service key (done in Setup)
- **Feeds into:** 6 (qualified leads); 10 (reply updates); 15 (sync)

## 3. Inputs ready? (tick what is true)
- [ ] 3 HubSpot contact properties: lead_score, lead_segment, owner_slot
- [ ] `counters` table with round_robin = 0

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| HubSpot free CRM | Contacts and tasks | Bearer Auth: Hubspot Service Key |
| n8n | Two workflows | Gmail SMTP |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `counters` | read and update | name, value (number) |

## 6. Workflows
- `P5A lead intake` (webhook POST /lead)
- `P5B late tasks` (hourly)

## 7. Rules I keep in this project
- Upsert by email, never plain create.
- Use only test leads.
- Delete HubSpot's sample contact before screenshots.

## 8. Definition of done
- [ ] Same lead sent twice = one contact
- [ ] Task created with the right due time
- [ ] 8 tricky test leads run, results written down
- [ ] Folder pushed: 2 exports, routing-rules.md, test-leads.json, screenshot, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Whether tasks or deals scopes need adding (watch for 403 errors):

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/05-crm-routing`
