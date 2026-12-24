# Project 8: Personalised outbound engine (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "8 ..." tab of the build program doc.

## 1. What I'm building
Gemini drafts short emails from research briefs, a 7-check code gate rejects weak drafts, I approve each one, and P7C sends it. Variants A and B alternate. This starts my real job search campaign.

**What it proves to a hiring manager:** I can write at scale without sending rubbish, with a human in the loop.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 4 (briefs, contacts); 7 (sender)
- **Feeds into:** 10 (step 1, 3, 5 emails); 14 (variant data)

## 3. Inputs ready? (tick what is true)
- [ ] `research` and `contacts` filled
- [ ] A small table of my projects with real numbers and links

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| n8n Basic LLM Chain | Writing | Google Gemini(PaLM) Api |
| Send and wait for response | My approval | Gmail SMTP |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `contacts` | read | status = active |
| `research` | read | per domain |
| `touches` | write via P7C | variant, subject, body |

## 6. Workflows
- `P8 outbound engine`

## 7. Rules I keep in this project
- `Safety lock` code node blocks any honeymoney email that isn't my test inbox.
- Job search: max 10 new people a day, honest, opt-out line, suppress same day.
- Approval links work only on the PC running n8n.

## 8. Definition of done
- [ ] 20 Honey Money test emails rated 1 to 5, prompt fixed
- [ ] First real job search sends approved and logged
- [ ] Folder pushed: export, prompts.md, quality-gate.js, 5 samples, results table, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Which projects I mention in job search emails:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/08-outbound-engine`
