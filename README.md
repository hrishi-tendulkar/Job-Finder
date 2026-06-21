# 🎓 Job Finder for Teachers

> A job search app for K-12 public school teachers in California. Finds matching openings daily, and writes the cover letter and tailored resume for any of them in one click.

**Status:** Built end-to-end and live. No marketing push yet — this exists to test the idea, not as a business.
**Live:** [web-production-776ea.up.railway.app](https://web-production-776ea.up.railway.app/)

![Landing](./screenshots/01-landing.png)

---

## Why I built this

Teachers in California looking for a new classroom job have a slow, painful workflow:

1. Open roles are scattered across EDJOIN, SchoolSpring, Frontline, and each district's own portal. None of these sites filter well by credential, grade band, or commute.
2. Applying *well* means rewriting your cover letter to each school's actual priorities (Title I focus, MTSS framework, dual-language program) and rewording your resume to match the job description. That's 2–3 hours per application.

So teachers either send the same generic packet everywhere — which gets low responses — or only apply to a handful of jobs a month.

Generic AI cover letter tools don't help much, because they don't know what makes a Title I school different from a charter, or why a credential authorization matters. The opportunity is a job tool built around how teachers actually get hired.

## What it does

- Every morning, pulls jobs from California district sources and scores them against the teacher's credential, grade level, subject, city, and commute. Each job gets a fit badge — **Strong**, **Good**, or **Stretch** — with three or four bullets explaining the fit.
- When a teacher clicks **Interested**, the app generates a full application package: a cover letter written for that school, resume tailoring notes, and a one-page brief about the school (mission, student population, current initiatives).
- Tracks each application through Saved → Applied → Interviewing → Offer.
- Onboards a new teacher in 5 steps. The only required inputs are a resume and a location.

![Application package](./screenshots/02-application-package.png)

## Decisions I made — and why

**Pricing limits volume, never features.** All tiers get the full quality. Free gets 3 packages lifetime, Regular ($20/mo) gets 10/month, Premium ($29/mo) is unlimited.
*Why:* The product wins or loses on whether teachers believe the generated packages are actually good. Putting the best output behind a paywall hides the exact thing that proves the app works.

**Fit shown as Strong / Good / Stretch — not a 0–100 score, and never red.**
*Why:* A numeric score invites false precision and pointless comparison anxiety. Red signals "don't apply," which isn't the app's call to make.

**When matches looked weak, fixed the inputs instead of the model.** Early on, very few jobs were scoring "Strong" and the explanations read generic. The obvious move was to relax the rubric. The actual problem was that the model wasn't seeing complete profile data.
*Why:* Loosening the rubric would have made the feed full of fake Strong matches and broken teacher trust permanently. The fix was getting better profile information up front (letter of intro, teaching philosophy, credential detail), not tweaking the model prompt.

**Four-stage matching pipeline so AI only runs on the top candidates.** SQL gates → fast heuristic scoring → city-first selection → Claude scoring on the final 15–20 jobs.
*Why:* Running Claude on every job for every teacher every night is expensive and pointless — most jobs fail simple gates anyway. Doing the cheap filtering first keeps the cost per teacher low enough to run nightly.

**A teacher can generate their first cover letter immediately after uploading their resume.** The app reads the resume and creates a starter profile automatically. The teacher can edit it later.
*Why:* Forcing a teacher to author a long profile before they can see what the product produces is the surest way to lose them in the first session.

**No "review 4 saved jobs" nudges.** Saved jobs stay visible during the current session, then quietly move to Applications the next time the teacher comes back.
*Why:* The app is supposed to feel like relief, not another thing nagging you. The save is self-contained.

## How it's built

- **Frontend:** Server-rendered Flask templates + a static portal in vanilla JS
- **Backend:** Flask (Python)
- **AI:** Anthropic Claude — for fit scoring, school research, cover letters, and resume tailoring
- **Data:** Supabase (Postgres + Auth + Storage)
- **Hosting:** Railway (auto-deploys on push to `main`)
- **Payments:** Polar.sh

The matching pipeline scans roughly 1,600 California jobs, then narrows to the top 15–20 per teacher before any AI call. Background workers also detect ghost listings (jobs still posted but no longer real) and rescore matches when a teacher updates their profile.

## What I learned

When AI output looks wrong, suspect the inputs before the prompt. I spent time trying to "fix" matching by adjusting the rubric — what was actually broken was that the model wasn't getting full profile data. Tuning the prompt would have made things worse: the feed would have filled with fake Strong matches, and teachers would have stopped trusting the app. The transferable habit: when something looks miscalibrated, check what the model is actually seeing before changing what you're telling it to do.

---

*Source code is private. Available on request — reach out via LinkedIn.*
