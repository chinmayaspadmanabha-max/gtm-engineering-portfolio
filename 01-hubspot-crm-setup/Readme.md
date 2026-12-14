# 01 - HubSpot CRM Setup

## What this is
A free HubSpot CRM set up for Honey Money, a fictional payroll platform for US small businesses with hourly and shift workers. This is Day 1 of my 28-day GTM engineering portfolio.

## What I built
- 3 custom company properties: ICP Tier, Trigger Signal, Account Source
- A 6-stage deal pipeline: Prospecting, Contacted, Meeting Booked, Proposal, Closed Won, Closed Lost
- 10 real small businesses around Austin, TX (restaurants and auto repair shops), added by hand
- 3 deals linked to companies and spread across pipeline stages

## ICP tier rules
- **A:** hourly or shift workforce, roughly 10 to 100 employees, and a visible hiring or growth signal
- **B:** good fit but no clear signal, or slightly larger or smaller
- **C:** weak fit, kept as a contrast example

## What I learned
- Small shops rarely post jobs publicly. Indeed mostly shows large employers, so finding trigger signals for small businesses needs better sources, such as Google Maps, Craigslist and company Careers pages.
- Clay's free plan blocks the job-posting filter, and its industry search returned mostly media sites and large brands, not small local employers.
- A deal links to a company through an association. I opened deals before knowing a contact, which is how real SDR work often starts.
- A CSV export is a flat table. The same data in the HubSpot API is nested JSON inside a `properties` object.

## Files
- `companies.csv`: export of all companies with custom properties
- `properties.png`: custom property list
- `pipeline.png`: deal stages
- `deal-board.png`: 3 deals on the pipeline board

## Next
Day 2: buyer titles and how to find the decision maker at these businesses.


## Certifications
- [HubSpot Sales Hub Software](certifications/hubspot-sales-hub-software.png), issued 10 Dec 2026, valid to 9 Jan 2028