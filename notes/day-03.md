\# Day 3 | 17 Dec 2026



\## Learn: signal-based outbound

\[PASTE YOUR EXISTING LEARN SECTION HERE: the five checks and why "strong". Keep it exactly as you wrote it.]



\### Ranking the six signals

Funding: Weak. Hiring in a new country: Strong (fired for 29 of 38 rows). First finance or people role: Strong (12 of 38). Many open roles: Medium (21 of 38). New finance or people leader: Strong. Payroll tools in a job post: Strong. The reasoning for each is in 02-icp-to-clay-search/icp.md.



\## JSON: Clay job record

The cell holds an object with `Jobs`, an array of up to 10 job objects, and `Job Count`, a number.



| Field | Type | Example path | Example value |

|---|---|---|---|

| Jobs | array of objects | `Jobs` | up to 10 jobs |

| Job Count | number | `Job Count` | 15 (Lucidity) |

| Company Name | text | `Jobs\[0].Company Name` | Lucidity |

| Title | text | `Jobs\[0].Title` | Senior Finance Associate |

| Description | text (HTML) | `Jobs\[0].Description` | long HTML, not pasted |

| Location | text | `Jobs\[0].Location` | Bengaluru, Karnataka, India |

| Posted At | text (date-time) | `Jobs\[0].Posted At` | 2026-11-13T09:06:41 |

| Closed At | text (date-time) | `Jobs\[0].Closed At` | 2027-01-04T11:24:06 |

| Url | link | `Jobs\[0].Url` | LinkedIn job posting link |



Not exported: Recruiter Name and Recruiter Url, because they are personal data.



\### Questions

1\. Freshness: Posted At. My Lucidity example was posted on 13 Nov 2026, about 4 weeks before I ran the enrichment on 11 Dec. Closed At is a date too. Mine is in the future (4 Jan 2027), so it looks like a scheduled closing date and not proof the role is closed.

2\. Third job's location: Jobs\[2].Location (counting starts at 0).

3\. Only 10 jobs: Clay limits how much a cell stores, so the enrichment returns the first 10 jobs. Job Count holds the real total (65 for Hyqoo). My formulas only see the 10, so a finance role further down would be missed.



\## SDR drill

Wrote a one-page pitch: 02-icp-to-clay-search/one-page-pitch.md. Opener rule: who I am, one signal, one open question, no pitch, no meeting ask. For competitors I kept names only. They become keywords for the Week 2 signal tracker.



\## Build

Wrote the ICP document: 02-icp-to-clay-search/icp.md.



\## Deliverable

Commit: Day 3: ICP document, signal ranking, one-page pitch, Clay JSON notes



\## Tomorrow

Day 4: Clay 101 Find Companies and Find People, then a table mapping each ICP field to a Clay filter.

