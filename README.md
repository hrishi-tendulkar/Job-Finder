# 🎓 Job Finder for Teachers

> A daily-refreshed job feed and one-click application package for K-12 public school teachers in California.

**Status:** Feature-complete. Deployed and operating end-to-end. Pre-marketing — no GTM push yet.
**Live:** [web-production-776ea.up.railway.app](https://web-production-776ea.up.railway.app/)

![Job Finder — landing](./screenshots/01-landing.png)

---

## The problem

Open teaching roles are scattered across EDJOIN, SchoolSpring, Frontline, and individual district portals — none of which filter well by credential, grade band, or commute. Applying *well* means tailoring a cover letter to each school's actual priorities (Title I focus, MTSS framework, dual-immersion program) and rewriting the resume to the JD's language. That's 2-3 hours per application.

So teachers either send generic packets everywhere (low signal, low yield) or only apply to a handful of roles a month.

## The wedge

Generic job boards don't understand teacher credentials. Generic AI cover-letter tools don't know what a "Title I school using MTSS" actually means. The opening is a teacher-specific scoring rubric paired with a school-research step that gives the model the context to write something that doesn't sound like AI slop.

## What it does

- Surfaces daily-refreshed California teaching jobs, scored against the teacher's credential, grade band, subject, city, and commute. Sorted Strong → Good → Stretch, with 3-4 bullets explaining each fit.
- Generates a complete school-specific application package (cover letter, resume tailoring notes, school research brief) in one click from any job card.
- Fires the school research brief automatically when a job is marked Interested — so it's ready when the teacher opens Applications.
- Tracks the application journey (Saved → Applied → Interviewing → Offer) with materials and notes per role.
- 5-step onboarding wizard with optional, skippable enrichment. No required fields beyond resume + location.

![Application package detail](./screenshots/02-application-package.png)

## Key product decisions

**Volume-capped pricing, never feature-gated.** Free (3 lifetime), Regular ($20/mo for 10), Premium ($29/mo unlimited) — every tier gets the full feature set.
*Why:* Teachers need to experience the full quality of a generated package before they'll pay. Gating the best output behind a paywall hides exactly the thing that proves the product works.

**Fit badge (Strong / Good / Stretch) instead of a numeric score. No red, ever.**
*Why:* A 0-100 score invites false precision and comparison anxiety. Red implies "don't apply" — which is not the product's call to make.

**When matching looked broken, fixed it upstream — not in the prompt.** Early Strong rates were too low and summaries read generic. The instinct was to relax the rubric. The actual root cause was incomplete profile data reaching the model.
*Why:* Inflating Strong rates by loosening the rubric destroys teacher trust permanently. Target Strong rate is 5-15%; above 25% signals rubric drift. The fix was profile enrichment (letter of intro, teaching philosophy, credential detail), not prompt tuning.

**Four-stage matching pipeline — SQL gates → heuristic → city-first selection → Claude.** Narrow ~1,600 CA jobs to the 15-20 most relevant *before* any LLM call.
*Why:* Running Claude on every job × every user is unaffordable and unnecessary. Most jobs fail hard gates anyway. Cost-per-match has to be low enough to run nightly for every active user.

**Onboarding auto-writes a starter profile from the extracted resume.** First package can be generated the moment the teacher uploads. Profile editing remains available but isn't a prerequisite.
*Why:* Blocking the product's core value at the highest-stakes moment — the first session — is the surest way to lose a new user.

**Interested cards stay in the current session, then move to Applications next session — with no "review N saved jobs" toast.**
*Why:* Nagging prompts violate the "emotion = relief" design principle. The save stays self-contained.

## Stack

- **Frontend:** Server-rendered Flask templates + a static portal (vanilla JS, custom design system)
- **Backend:** Flask (Python)
- **AI/LLM:** Anthropic Claude API — fit scoring, school research, cover letters, resume tailoring
- **Data:** Supabase (Postgres + Auth + Storage)
- **Hosting:** Railway (push-to-`main` auto-deploy)
- **Payments:** Polar.sh as Merchant of Record
- **Notable:** 4-stage pipeline ends in Claude only for the top 15-20 candidates per teacher. Background workers handle ghost-posting detection (EDJOIN staleness, 3-pass worker, paginated PostgREST over 1000-row pages) and auto-rescoring on profile save.

## Status

End-to-end product is built and live. The matching pipeline, application package generation, school research, applications tracker, onboarding, and Polar.sh billing across Free / $20 / $29 tiers are all working. No GTM yet — this exists as a product hypothesis test, not a marketed business.

---

### What I learned

When an LLM's output looks miscalibrated, check whether the model is actually seeing the inputs you think it is *before* touching the prompt. The rubric here was correct from week one — what was broken was that incomplete profile data was making it through to Claude. Tuning the prompt or relaxing thresholds would have produced a feed full of fake Strong matches and burned trust permanently. The transferable habit: when AI output is wrong, suspect the inputs first.

---

*Source code available on request. Reach out via LinkedIn.*
