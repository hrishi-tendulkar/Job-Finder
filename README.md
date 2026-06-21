<!-- TAGLINE -->

TeachLane — a daily job feed and one-click application kit for California public school teachers.

<!-- BLURB -->

A web app for K-12 public school teachers in California looking for their next classroom. Every morning it pulls fresh openings from district sites, ranks them by what the teacher actually cares about (credential, grade, subject, commute), and writes a real cover letter for any school they're interested in — after researching the school first. It's deployed and feature-complete. I built it because the teachers I talked to were spending evenings copy-pasting the same generic letter into ten district portals, and none of the existing job boards knew the difference between a 3rd grade teacher and a high school chemistry teacher. Live at [teachlane.app](https://web-production-776ea.up.railway.app/).

<!-- FULL README BELOW -->

# TeachLane

*A daily job feed and one-click application kit for California public school teachers.*

**Status:** Feature-complete and deployed. Pre-launch — small private tester group, no marketing push yet.
**Live:** [web-production-776ea.up.railway.app](https://web-production-776ea.up.railway.app/)

![Applications view](./screenshots/01-applications.png)

## Why I built this

Teachers in California looking for a new classroom have a miserable time. The jobs are scattered across EDJOIN, district websites, county office portals, and a couple of legacy systems that look like they were built in 2003. None of them filter well. A 3rd grade teacher in Oakland looking for a job within a 20-minute drive ends up scrolling through high school chemistry openings in Fresno.

So they do what anyone would do — they write one generic cover letter and paste it into ten applications. Which doesn't work, because schools can tell. A good application talks about *that school's* program — whether it's a Title I school, what their reading curriculum is, whether they run a dual-language strand. Doing that properly takes about two hours per application. Most teachers can't sustain that, so they apply to fewer jobs than they should, or they send generic packets and get ignored.

The AI cover-letter tools that exist don't help much either. They don't know what teaching is. They write the same paragraph whether you're applying to a magnet school in Palo Alto or a Title I school in Stockton.

I wanted to see if I could build something that actually understood teacher jobs end-to-end — finding them, ranking them, and writing a real application for the ones a teacher cared about. The aim is to get a teacher from "I should apply" to "I sent a real, school-specific application" in about 20 minutes.

## What it does

- Pulls fresh teaching jobs from across California every day and ranks them by the teacher's credential, grade band, subject, city, and commute.
- Labels each job **Strong**, **Good**, or **Stretch** with three or four plain-English reasons for the label. No 0–100 scores.
- When the teacher clicks "Interested," it researches that specific school — mission, student population, the programs they run — and shows the teacher a one-page brief.
- Uses that research to draft a real cover letter for that school, plus notes on which parts of the teacher's resume to lean into.
- Tracks the full application journey — saved, applied, interviewing, offer — with the materials and notes for each role in one place.
- Onboarding is a five-step wizard. The only required inputs are a resume and a location. Everything else is optional.

![School research and tailored package](./screenshots/02-school-research.png)

![Applications tracker](./screenshots/03-applications-tab.png)

## How I made it

**Volume-capped pricing instead of feature gates.** Every paid tier gets the full product; the only thing that changes is how many application packages you can generate per month. Reason: teachers need to see one real, tailored package before they'll pay. Hiding the good output behind a paywall hides the thing that proves the product works.

**Three labels, no number score.** I started with a 0–100 fit score. It made teachers anxious and invited weird comparisons ("why is this an 82 and that one an 84?"). Switched to Strong / Good / Stretch with reasons. Better.

**Fixed bad matches by fixing the teacher's profile, not the scoring rubric.** Early on, too few jobs were coming back as Strong. The instinct was to loosen the rubric. The actual problem was that the profile data reaching Claude was thin — we hadn't asked the teacher enough about themselves. The fix was getting more out of onboarding, not tuning the prompt.

**Cheap filters first, Claude last.** Running Claude on every California teaching job for every user would be expensive and pointless — most jobs fail an obvious gate (wrong subject, wrong grade, too far). The matcher narrows ~1,600 jobs down to about 15–20 with simple SQL and heuristics, then Claude only scores the finalists. This was a cost decision; it also happens to be faster.

**No "you have 3 saved jobs" nudges.** When you mark a job Interested, it stays in your matches for the session and moves to Applications the next time you log in. No notification badges, no nags. I want this to feel like relief, not another inbox.

## How it's built

- **Frontend:** Server-rendered Flask templates and a static portal in vanilla JavaScript. No SPA framework.
- **Backend:** Flask (Python).
- **AI:** Anthropic Claude — for ranking, school research, cover letters, and resume tailoring.
- **Data:** Supabase (Postgres, auth, storage).
- **Hosting:** Railway. Push to `main` deploys.
- **Payments:** Polar.sh as merchant of record.

The piece I'd point at is the matching pipeline: four stages, with the LLM call last, only against the top 15–20 jobs. There's also a background worker that detects ghost postings (jobs that are technically still listed but have been filled or pulled) so the feed doesn't fill up with dead links.

## What I learned

When a model's output looks miscalibrated, the first thing to check is whether the model is actually seeing the inputs you think it is. I spent a long time trying to make matches better by rewriting the scoring prompt. None of it moved the needle, because the real problem was that the teacher profile getting passed in was missing half the things a human reviewer would consider — what grades they'd taught, what credentials they held beyond the primary one, what they cared about in a school. Once I fixed onboarding to actually capture that, the same prompt started producing matches that felt right. Before you tune the model, check the inputs.

---

*Try it: [web-production-776ea.up.railway.app](https://web-production-776ea.up.railway.app/)*

*Source code is private. Available on request — reach out via [LinkedIn](https://www.linkedin.com/in/hrishitendulkar/).*
