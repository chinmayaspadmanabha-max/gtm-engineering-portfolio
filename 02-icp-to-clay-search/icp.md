# Honey Money: Ideal Customer Profile

## One-line ICP
US B2B startups, seed to Series B, about 10 to 100 employees, founded 2019 or later, with people outside the US.

## Firmographics
- **Geography:** US headquarters, confirmed on the website or LinkedIn. Some non-US companies slipped through Clay's US filter, and many "Delaware" addresses were registered-agent addresses, not real offices.
- **Size:** 10 to 100 employees. Clay's size filter only offers 11-50 and 51-200, so I selected both and checked headcount on LinkedIn, because the 51-200 bucket includes companies over 100.
- **Stage:** seed to Series B, founded 2019 or later.
- **Type:** B2B product company.
- **Data quality:** Clay's employee counts often disagreed with its size bucket. Two domains were wrong (topmate.click and tolt.link) and were corrected before the HubSpot import.

## Fit rules
1. B2B product company (not staffing, agency, media or consumer)?
2. US headquarters, confirmed on the website or LinkedIn?
3. 10 to 100 employees on LinkedIn?
4. Founded 2019 or later, and funded or clearly growing?
5. Has people outside the US, or a stated plan to hire there?

5 yes = good fit, 3 or 4 = partial, 2 or fewer = poor.
Competitors (payroll, contractor payments, employer-of-record) are disqualified outright.

## Trigger signals, ranked
| Signal | Fired in my 38 rows | Strength | Why |
|---|---|---|---|
| Funding round announced | not measured | Weak | A dated event, but it says nothing about cross-border pay, and I did not collect funding data. |
| Hiring in a new country or hiring contractors | 29 of 38 (includes false positives) | Strong | Closest match to the problem Honey Money solves. But it fired for 76% of rows, including companies hiring at home, so alone it cannot separate good accounts. |
| Hiring a first finance, people or ops role | 12 of 38 (finance or people only) | Strong | A buyer is arriving and has to set up payroll. It separates accounts better because it fired for fewer. Ops roles were not tracked. |
| Many open roles at once | 21 of 38 had 10 or more | Medium | Shows growth, but says nothing about payroll or borders. |
| New finance or people leader | not measured | Strong | A new owner of the problem often reviews tools early. Needs a start date to be useful. |
| Job post mentions payroll tools | not measured | Strong | Names the tool they use today, so the opening question writes itself. Needs a keyword scan of job descriptions. |

**Working rule:** the best account has two signals together, an open finance or people role plus hiring outside the US. One signal alone is a hint, not proof of budget.

## Disqualifiers
- Talent and staffing platforms, whose job posts are often client roles (example: HIREXE).
- Consumer apps (example: OpenArt AI, which had an open HR role but is not a B2B product).
- Competitors in payroll, contractor payments or employer-of-record.
- Companies over about 100 employees.
- Companies not headquartered in the US.

Having no signal is not a disqualifier. It only means there is no trigger yet.

## Buyer titles
| Title | Role in the decision (hypothesis) |
|---|---|
| Founder or CEO | Decides at seed and Series A |
| Director of Finance or finance lead | Signs off, may block |
| Head of People or People Ops | Champion and daily user |
| Head of Payroll | Owns the pay process where the role exists |

Contact search at 10 to 100 person startups returned only founders, CEOs and co-founders for every company where it found anyone. Most startups this size have no finance or people head yet, so the founder is the realistic buyer.

## What the Day 2 test showed
**Result:** 4 A, 22 B, 12 C.

**Why I changed target:** I started with hourly-rated local shops such as auto repair and cafes. They had no clear decision maker and posted few signals. Startups publish job posts and funding news online, so there was more to work with.

**What worked**
- Clay's job enrichment and my formulas surfaced real signals cheaply. Contact search cost 0.5 credits per row.
- Splitting fit from signal kept me from tiering on hiring alone.

**What did not**
- Talent platforms post roles for their clients, so their hiring looked like a signal and was not.
- Hiring abroad fired for 76% of rows. The draft tier marked most rows A, so my manual pass did the real work.
- Clay returns only 10 job postings per company, and I did not check posting dates.
- Size and HQ data needed manual checks.

**What I would change**
- Add a posting-date column to separate fresh roles from stale ones.
- Verify HQ before tiering.
- Weight the signal pair above any single signal.

## What I will test in Week 4
1. If I message founders at companies with both signals, they will reply more than founders at companies with only one signal, measured by reply rate per tier.
2. If an opener mentions the specific job post I saw, it will get more replies than a generic opener, measured by reply rate.
3. A-tier accounts will reply more than B-tier accounts, measured by reply rate per tier.

No real replies exist yet, so every tier and ranking above is a hypothesis.