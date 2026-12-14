# Day 2: ICP, Clay startup list, HubSpot import

## Day 2 ICP
Target: US B2B startups, seed to Series B, about 10 to 100 employees, founded 2019 or later, with contractors or international hires. Honey Money (fictional portfolio company) sells payroll and contractor pay to them.

Fit is whether the company is the right kind. Signal is whether now is the right time.

Short version
- A: in range, funded, and a visible signal (recent round, hiring in a new country, or hiring a first finance or people role).
- B: fits, but no signal found.
- C: weak fit, kept as a contrast.

Detailed rules
- Fit check, 5 yes/no questions: B2B product company, US HQ, 10 to 100 employees, founded 2019+ and funded or growing, not a competitor. 5 yes is good fit, 3 or 4 is partial, 2 or fewer is poor.
- Signal: strong is a finance or people role open, hiring abroad, or funding in the last 6 months. Medium is 10+ open roles or a new finance or people leader. None is neither.
- A is good fit with a strong signal. B is good fit with a weaker signal, or partial fit with a signal. C is poor fit, or partial fit with no signal.
- Result across 38 companies: 4 A, 22 B, 12 C.

## Learn takeaway (3 lines)
1. HubSpot organizes everything as records (companies, contacts, deals) linked by associations.
2. Pipeline stages should match real buyer steps, because the deal stage drives what gets reported.
3. Custom properties (ICP Tier, Trigger Signal, Account Source) turn a CRM from a contact list into a targeting tool.

## Why I changed target
Tested hourly-workforce local shops first. Clay's data was thin and small shops post few signals. They also have no established contacts or layers of managers, so there is no clear decision maker to find. Switched to B2B startups on 4 Dec. The Day 1 data is kept as companies-v1-austin.csv.

## Certification
Passed the HubSpot Sales Hub Software certification on 10 Dec 2026, valid until 9 Jan 2028. Certificate saved in certifications/hubspot-sales-hub-software.png.

## What I built in Clay
- Searched with free filters (industry, size, location, founded 2019+), then triaged to 38 companies. Job-posting filters are paid-only.
- Ran "Find active job openings" and built formula columns: finance_people_role_seen, roles_outside_us, Trigger Signals, Tier draft.
- Set ICP Tier by hand after the fit check, and added Contact batch (A, B-finance, B-abroad) to run contact search in stages.
- Limit: Clay returns up to 10 jobs per company, so formulas only see those 10. Job Count is the true total.
- Clay size buckets often disagree with real headcount, and some "US" companies are really based in India.

## Clay credits log
- 11 Dec, start: data credits 700 (600 expiring, 100 recurring), actions 500
- After 5-row jobs test: 698 credits, 496 actions
- After jobs on all 38 rows: 683 credits, 466 actions
- 14 Dec, after A-batch contact search: 681.5 credits (581.5 expiring), 463 actions
- End of Day 2: ____ credits, ____ actions
- Cost: jobs about 0.4 credits and 1 action per row, contact search 0.5 credits and 1 action per row

## Contacts finding
While searching for contacts in 10 to 100 employee companies, I could only find CEOs, Founders and Co-Founders. This is probably because smaller companies do not need a Finance Head or an HR head yet. At this size the founder is the buyer. No contact names are stored in this repo.

## HubSpot
- [x] Imported 38 companies from clay-startups.csv with ICP Tier, Trigger Signal and Account Source mapped
- [x] Created 3 simulated deals (Prospecting, Contacted, Meeting Booked) with amount = employees x $10 x 12
- All the leads added to the Honey Money profile are just for simulation. I have not added their contacts.

## JSON note
An object { } has named fields, read by key. An array [ ] is an ordered list, read by position from 0. In Clay, Jobs[0].Title is the first job's title, and Jobs[6].Location is the seventh job's location. A HubSpot record is an object with an id and a properties object. An attempt to write the JSON myself:

```json
{
  "id": "379645847285",
  "properties": {
    "name": "CloudEagle.ai",
    "domain": "cloudeagle.ai",
    "icp_tier": "A",
    "trigger_signal": "Hiring HR Recruiter",
    "account_source": "Clay"
  }
}
```

## SDR drill: openers
Wrote 5 cold-call openers for 5 buyer roles. Structure: who you are plus one signal, then one open pain question. About 15 seconds, no pitch, no meeting ask.

## Mistakes and fixes
- Auto-run was on, so enrichment started on all rows. Fixed by pausing and setting it to Manual.
- A formula referenced a column that did not exist. Fixed with Clay's generated reference.
- Lesson: keyword matching needs word boundaries, because "hr" would also match inside words like "Threat".
- US "City, ST" locations were flagged as abroad. Fixed in the roles_outside_us formula.
- Two wrong domains found before import (topmate.click, tolt.link) and corrected.

## Next
Day 3: write the ICP document (firmographics, triggers, disqualifiers, buyer titles).