# Project 1: Clay ICP account workflow (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "1 ..." tab of the build program doc.

## 1. What I'm building
One clean `accounts` table of about 100 companies on two tracks (`honeymoney` and `jobsearch`). Every AI-filled fact has a source link, and I know the Clay credit cost per usable row.

**What it proves to a hiring manager:** I can turn an ICP into a clean, enriched list and measure its accuracy and cost.

**Estimated time:** 1 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** Nothing. This is the first project.
- **Feeds into:** 2 (job boards per account); 3 (fit scoring); 4 (research); 7 (domain audit); 11 (ref codes)

## 3. Inputs ready? (tick what is true)
- [ ] `02-icp-to-clay-search/clay-startups.csv` (38 companies from Day 2)
- [ ] `03-clay-company-search/companies-v1-clean.csv` (the 19 I judged a fit on Day 4)
- [ ] `02-icp-to-clay-search/icp.md` (my ICP rules)
- [ ] My job search criteria: city, size, remote or not

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| Clay (free plan) | Table, formula columns, one AI column | none, Clay login |
| Claude chat + Clay connector | Finding job search companies | already connected |
| Excel | Merging both lists into one CSV | none |
| n8n data tables | Storing `accounts` | none |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `accounts` | create by CSV import | domain, name, track, hq_country, employees (number), founded (number), b2b_product, disqualified, ats, ats_slug, ref_code |

## 6. Workflows
- No n8n workflow. Clay table `P1 accounts`, then a CSV import into n8n.

## 7. Rules I keep in this project
- Run the AI column on 5 rows first and read the credit preview.
- Stop at 100 credits.
- Company data only in the repo. No people.

## 8. Definition of done
- [ ] `accounts` table in n8n with about 100 rows, `employees` and `founded` as numbers
- [ ] `ats`, `ats_slug`, `ref_code` exist as empty text columns
- [ ] 20-row hand check done, accuracy written down
- [ ] Folder pushed: README, accounts.csv, columns.md, prompts.md, screenshot

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Job search area: Bangalore only, all of India, or remote too?:
- Company size range for the job search track:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/01-clay-icp-workflow`
