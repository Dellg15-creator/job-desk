# Job Desk — Hyderabad + India

**Live site:** https://dellg15-creator.github.io/job-desk/

A static dashboard of verified fresher job leads for a 2026 B.Tech CSE (Data Science) graduate: **Data Analyst / BI, MIS / Reporting, QA, and Business Analyst** roles, plus walk-in drives, free events and free analytics hackathons in Hyderabad or online.

Open **`index.html`** (or the GitHub Pages URL) and use the six tabs:

- **Hyderabad** — priority roles in the city, newest verified posting first.
- **India-wide** — remote-from-India and relocation options, plus direct national search links.
- **Walk-ins & events** — free job melas, drives and meetups with call-first warnings.
- **Hackathons** — free analytics/data events with deadlines, team size, prizes, a prep angle and official links.
- **Tracker** — the current status of each lead; applied roles live here only.
- **Resume & ATS** — a local keyword check that never uploads your resume, plus keyword banks for 9 fresher tracks (analyst, MIS, QA, BA, data ops, junior data engineer, junior data scientist, graduate trainee and operations analyst).

Every card carries a source link, a `VERIFIED` / `LIKELY` / `UNVERIFIED` label, experience, pay, the resume version to use, and the one detail to confirm before applying.

## How it updates

A local OpenCode automation runs at **7:00 AM IST every day**. It searches the sources in the watchlist, re-confirms every published role is open, rewrites `data/jobs.js` with `openConfirmed` and `verifiedOn`, writes a private digest, and pushes the refreshed site to this repository. GitHub Pages redeploys automatically.

The public repo contains **only the site** (`docs/`). The private working files — profile, resumes, application tracker and digests — are not published.

If the computer is off at 7:00 AM, the site keeps the last successful update. The next run catches up.

## Run locally

No build step. Open `docs/index.html` in any browser, or serve the folder:

```powershell
cd docs
python -m http.server 8000
```

Then open http://localhost:8000.

## Notes

- Applications, phone calls and event registrations are completed by the job seeker, not by the automation.
- Only currently open roles are published. Closed, expired or unconfirmed postings are removed from the feed; applied roles disappear from the feed and stay in the tracker.
- Newest verified roles rank first; roles without a verified posting date rank lower.
- Hackathons are free at every stage; paid entry, phase-2 fees and "guaranteed internship" offers are excluded.
- No registration, training, assessment, equipment or offer fees.
- No original certificates are handed over.
- A social-media tip is never promoted to `VERIFIED` without an official source.
- Listings change; always trust the source link over the card.
