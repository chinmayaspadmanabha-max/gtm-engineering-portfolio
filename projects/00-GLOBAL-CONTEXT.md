# Global context: GTM engineering build program

> Paste this file together with a project's CONTEXT.md at the start of a new chat. Update the setup boxes as things change.

## About me
- Fresher in Bangalore, commerce graduate, 4 years as a presentation specialist on the McKinsey account.
- Target: GTM engineer, SDR or growth role at a B2B SaaS startup.
- Windows 11, PowerShell. Beginner with Git, JSON and APIs, learning fast.
- About 5 hours a day.
- I build everything by hand to learn it. AI reviews, explains and quizzes me. It does not build for me yet.

## Plans and budget
- Zero budget. Free tiers only.
- Claude Pro (chat, and Claude Code later, after Project 10).
- ChatGPT Go.
- Clay free plan: 100 data credits, 500 actions, 200 rows per table.

## Two tracks in every table
| Track | What it is | Who gets emails |
| --- | --- | --- |
| `honeymoney` | Fictional B2B payroll and contractor-pay product for US startups (10 to 100 people, founded 2019+, hiring abroad). Real public company data. | Only my own test inboxes |
| `jobsearch` | I am the product. Startups hiring GTM, growth or SDR people. | Real people, max 10 new a day, honest, signed by me |

## Setup status (tick what is done)
- [x] n8n self-hosted in Docker at localhost:5678
- [x] n8n backed up and updated (Setup step 1)
- [x] Gemini API key saved in n8n as Google Gemini(PaLM) Api
- [x] HubSpot service key saved as Bearer Auth `Hubspot Service Key`, test GET works
- [x] Separate outreach Gmail under my real name, 2-Step Verification on
- [x] `Gmail SMTP` credential, test email sent
- [x] `Gmail IMAP` credential saved and tested
- [ ] Claude Code connected to n8n (skipped on purpose for now)
- [x] Data tables: `signals`, `scores` (fit, intent, score as Number)
- [ ] Data table: `accounts` (made in Project 1 by CSV import)
- [x] Repo `gtm-engineering-portfolio` with `projects/` folder pushed

## Existing work in the repo
- `01-hubspot-crm-setup`: HubSpot CRM, 3 custom properties, 6-stage pipeline
- `02-icp-to-clay-search`: 38-company Clay table, A/B/C tiers (4/22/12), icp.md, one-page-pitch.md
- `03-clay-company-search`: Clay Find Companies, 32 imported, 19 judged a fit, filters.json
- `certifications`: HubSpot Sales Hub Software (valid to Jan 2028)
- `notes`: daily notes

## Rules for every project
- No API keys, passwords or tokens in any file. Run the secret check before every push.
- No people's names, emails or phone numbers on GitHub. Company data only.
- Honey Money emails never reach a real person.
- Real replies are read and answered by me.
- Plain rules for anything with a right answer. AI only for judgement.

## The 15 projects
| # | Project | Folder |
| --- | --- | --- |
| 1 | Clay ICP account workflow | `projects/01-clay-icp-workflow` |
| 2 | Buying signal engine | `projects/02-signal-engine` |
| 3 | Automated lead scoring | `projects/03-lead-scoring` |
| 4 | AI account research agent | `projects/04-research-agent` |
| 5 | CRM automation and lead routing | `projects/05-crm-routing` |
| 6 | AI SDR agent for inbound leads | `projects/06-ai-sdr-inbound` |
| 7 | Cold email infrastructure | `projects/07-email-infrastructure` |
| 8 | Personalised outbound engine | `projects/08-outbound-engine` |
| 9 | LinkedIn outbound workflow | `projects/09-linkedin-workflow` |
| 10 | Multi-channel outbound system | `projects/10-multi-channel` |
| 11 | Website visitor identification | `projects/11-visitor-id` |
| 12 | Competitor intelligence system | `projects/12-competitor-intel` |
| 13 | Pipeline dashboard | `projects/13-pipeline-dashboard` |
| 14 | Campaign analysis agent | `projects/14-campaign-agent` |
| 15 | End-to-end GTM engine | `projects/15-gtm-engine` |

Full step-by-step guide: the "GTM Engineering Build Program: 15 Projects" doc.
