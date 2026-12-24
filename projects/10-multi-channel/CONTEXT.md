# Project 10: Multi-channel outbound system (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "10 ..." tab of the build program doc.

## 1. What I'm building
One sequence engine decides each contact's next step (email day 0, LinkedIn day 2, email day 5, LinkedIn day 9, email day 14). A reply watcher stops the sequence on any reply, opt-out or bounce and updates HubSpot.

**What it proves to a hiring manager:** I can sequence channels safely and stop on reply.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 5 (HubSpot); 7 (sender); 8 (emails); 9 (LinkedIn queue)
- **Feeds into:** 13 (touches and replies); 15 (daily run)

## 3. Inputs ready? (tick what is true)
- [ ] P8 changed to start with When executed by another workflow and take a step number
- [ ] Prompts for steps 3 and 5

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n | Engine and watcher | Gmail IMAP, Gmail SMTP, Bearer Auth: Hubspot Service Key |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `contacts` | read and update status | status |
| `touches` | read and write | touch_key, step, channel, sent_at, replied |
| `suppressed` | write | opt-outs |
| `linkedin_queue` | upsert | next_on |

## 6. Workflows
- `P10A sequence engine` (9:15)
- `P10B reply watcher` (IMAP)

## 7. Rules I keep in this project
- Opt-outs are caught by pattern, never left to AI.
- I read and label real job search replies myself. They never go to Gemini.
- I answer every real reply myself.

## 8. Definition of done
- [ ] 6-contact test matrix with faked dates: expected = actual
- [ ] Running the engine twice sends nothing new
- [ ] Folder pushed: 2 exports, sequence.md, test-matrix.csv, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- What useful new fact step 3 adds:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/10-multi-channel`
