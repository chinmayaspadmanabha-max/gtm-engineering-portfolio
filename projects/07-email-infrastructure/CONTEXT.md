# Project 7: Cold email infrastructure (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "7 ..." tab of the build program doc.

## 1. What I'm building
A free subdomain with SPF, DKIM and DMARC all passing, a workflow that audits any domain's email setup, and a sender sub-workflow with daily caps, ramp-up, opt-outs and random gaps.

**What it proves to a hiring manager:** I understand email deliverability, not just sending.

**Estimated time:** 2 plus waiting day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 1 (domains to audit)
- **Feeds into:** 8, 9, 10 (all sending goes through P7C)

## 3. Inputs ready? (tick what is true)
- [ ] GitHub account
- [ ] Resend account
- [ ] is-a.dev pull request (start early, review takes days)

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| is-a.dev | Free subdomain | GitHub PR |
| Resend (100 emails/day free) | Signed test sending | Resend SMTP in n8n |
| Google DNS (dns.google) | Audit lookups | none |
| GitHub Pages | Honey Money demo page | none |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `inboxes` | read | address, status, daily_cap, ramp_start |
| `suppressed` | read | email, reason |
| `touches` | read and write | all columns |

## 6. Workflows
- `P7B domain auditor` (manual)
- `P7C sender` (called by others, published)

## 7. Rules I keep in this project
- The is-a.dev subdomain only ever emails my own inboxes.
- Honey Money mail only from the test domain. Job search mail only from Gmail.
- Start at 3 emails a day per inbox.

## 8. Definition of done
- [ ] Show original screenshot with SPF, DKIM, DMARC PASS (or DNS plan if PR declined)
- [ ] Audit of my accounts with % lacking DMARC
- [ ] Suppression and cap tests passed
- [ ] Folder pushed: 2 exports, dns-records.md, audit.csv, scale-plan.md, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Subdomain name:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/07-email-infrastructure`
