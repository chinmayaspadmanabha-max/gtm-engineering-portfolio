# Project 11: Website visitor identification (context pack)

> Paste this whole file into the Claude chat when you start this project. Fill in section 9 first, and tick the boxes in section 3 that are true. The full steps are in the "11 ..." tab of the build program doc.

## 1. What I'm building
My Honey Money page sends each visit to n8n. Tagged links (?ref=code) name the account exactly. IPinfo Lite names the network, which only hints at a company. I measure the match rate with 15 volunteers.

**What it proves to a hiring manager:** I can capture intent and report its real limits.

**Estimated time:** 2 day(s) at about 5 hours a day.

## 2. Where it sits
- **Needs first:** 1 (`ref_code` filled); 7 (Honey Money page on GitHub Pages)
- **Feeds into:** 3 (possible intent signal); 13 (visits)

## 3. Inputs ready? (tick what is true)
- [ ] IPinfo free token
- [ ] cloudflared installed (winget)
- [ ] Strong n8n password

## 4. Tools and credentials
| Tool | Used for | n8n credential or login |
| --- | --- | --- |
| GitHub Pages | Page with tracker | none |
| cloudflared tunnel | Public URL while testing only | none |
| IPinfo Lite | Network owner | Query Auth: token |

## 5. Data tables
| Table | How this project uses it | Columns |
| --- | --- | --- |
| `accounts` | read | domain, ref_code |
| `visits` | write | page, kind, method, domain, network, seen_at |

## 6. Workflows
- `P11 visitor ID` (webhook POST /visit, CORS set to my Pages address)

## 7. Rules I keep in this project
- Never store IP addresses.
- Tell volunteers what is recorded.
- Close the tunnel (Ctrl+C) after testing.

## 8. Definition of done
- [ ] 15-person experiment table filled
- [ ] Folder pushed: export, page code, experiment table, privacy.md, README

## 9. My status right now (fill in before pasting)
- **Date:**
- **Done so far in this project:**
- **Last thing that worked:**
- **What broke or confused me (paste the exact error text):**
- **Time I have today:**

**Decisions I still need to make:**
- Which 15 people to ask:

## 10. How I want Claude to help this session
- Act as a senior GTM engineer coaching me. I build by hand.
- Go a few clicks at a time and wait for my screenshot before the next step.
- When I'm stuck, give a hint first, then the answer if I ask.
- Explain errors in plain words.
- End the session with the 3 "Explain it back" questions for this project.

Repo folder: `projects/11-visitor-id`
