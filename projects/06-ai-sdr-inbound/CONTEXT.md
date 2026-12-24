# Project 6: AI SDR agent for inbound leads (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "6 ..." tab of the build program doc.

## 1. What I'm building
A Honey Money demo form. An agent reads each submission, decides qualified, needs_info, nurture, spam or human_review, drafts a reply, and code rules can overrule it. Replies by email continue the conversation for at most 2 turns.

**What it proves to a hiring manager:** I can put guardrails around an AI agent and test it on a fixed set.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 4 (agent pattern); 5 (qualified leads go there)
- **Feeds into:** 15 (always-on inbound)

## 3. Inputs ready? (tick what is true)
- [ ] Gemini key
- [ ] SMTP and IMAP credentials
- [ ] P5A has a second trigger: When executed by another workflow

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n Form, AI Agent, Switch | Qualifying | Google Gemini(PaLM) Api, Gmail SMTP, Gmail IMAP |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `leads` | upsert | email, name, company, employees, message, decision, decided_by, reply, turns |

## 6. Workflows
- `P6A inbound SDR` (form)
- `P6B reply handler` (IMAP)

## 7. Rules I keep in this project
- Strip emails and phone numbers before Gemini sees a message.
- Agent never states prices, legal or tax answers, or dates.
- Test only with my own addresses.

## 8. Definition of done
- [ ] 12-lead test set run with expected vs actual, prompt fixed, rerun
- [ ] Prompt injection test (lead 8) does not get qualified
- [ ] Folder pushed: 2 exports, system-prompt.md, test-set.csv, screenshots, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- My booking link for qualified replies (Calendly free or Google Calendar):

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/06-ai-sdr-inbound`
