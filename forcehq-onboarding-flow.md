# ForceHQ — Hirer & Candidate Onboarding Flow

*Screen-by-screen flow distilled from the 4-minute voice-note brief, 17 Dec 2026.
Updated 17 Dec 2026 (afternoon) with Akshay's prototype decisions — see "Decisions locked in the prototype" below. Clickable prototype: ForceHQ Onboarding Prototype (sample data; H1 mirrors a real Mediclinic Dubai oncology-nurse LinkedIn ad as the worked example).* 

## Decisions locked in the prototype (17 Dec 2026)

- **Brand:** real FORCEHQ logo and brand tokens from forcehq.ai + dashboard.
- **H3 selection:** 10 candidates shown, but **only #1 and #4 pre-selected by default** — not all ten. **Tapping anywhere on the whole card toggles selection.** Selected state is unmistakable: thick indigo outline + tint + "✓ Selected for AI interview" badge; Select all / Deselect also available; sticky CTA count updates live ("Send AI interviews to 2").
- **H4 questions:** hirer can add her own screening questions three ways — pick/edit suggested questions, **Upload Excel**, or **Upload PDF** (imported questions preview before sending; removing the file restores the suggested set).
- **Candidate cards:** real photo per candidate (blurred pre-OTP), match %, DHA licence / English / location chips with icons and **country flags** (🇦🇪 Dubai, 🇵🇭 Manila, etc.).
- **Sticky CTAs everywhere:** capped width, centred (never full-width bar buttons), always visible; every screen has bottom padding so content scrolls fully clear of the sticky bar — nothing hides behind it.
- **H7 scorecard:** realigned grid, score ring label unclipped, skill icons (clinical / communication / empathy / role-fit), and **Shortlist / Ask follow-up / Reject pinned sticky** for the whole scroll.
- **H4/H5/H8:** richer than v1 — selected-candidate photo list, WhatsApp/email invite previews and turnaround timeline (H4); stat cards, progress bar, stage trackers, activity feed (H5); premium pricing cards (H8).
- **Candidate side:** "Why you matched" reasons each carry a relevant icon.
- **Still open:** shortlist size 3–5 vs 10 and whether all 10 interviews are free (default-selecting 2 suggests the free batch may be smaller than the shortlist).

## The idea in one line

Not a software tour. A magic-link marketplace loop: **one job, one shortlist, one button.**
The hirer is the paying side; candidate supply is what makes the hirer stay.

**Design principles**
1. Personalisation is the hook — the hirer sees her own LinkedIn ad and candidates matched to that exact role.
2. No forms before value. Show the shortlist first, ask for OTP only to reveal names.
3. One primary CTA per screen.
4. Every completion triggers a notification that pulls the other side back in.
5. Candidate names/contact details are revealed only after hirer sign-in and candidate consent.

**Assumption to confirm:** the brief mentions 3–5 names, then 10 people, then 10 free interviews.
This flow shows **10 matched candidates, with the top 3–5 pinned as best matches**, and the **first 10 AI interviews free**.

---

## A. Hirer journey

### H0 — Outreach (off-platform)
- **Trigger:** ForceHQ spots the hirer's LinkedIn job ad (e.g. oncology nurse, cybersecurity).
- **Touch 1 — Email from AI sales agent:** "We found 10 candidates for your [role] opening in [location]. View your shortlist."
- **Touch 2 — AI sales call:** draws attention to the email and the personalised link.
- **Link:** unique, tokenised, expiring. Identifies hirer + job ad + shortlist. No generic homepage.

### H1 — Personalised landing (pre-login)
- Header mirrors her LinkedIn ad: role title, company, location, key requirements — "This is your opening."
- Below: **"10 candidates matched to this role"** — cards with role, experience, location, key skills, match score. **Names and photos blurred/hidden.**
- Top 3–5 labelled "Best matches."
- Trust strip: how matching works, candidates are real and consented, no card required.
- **CTA:** "Reveal candidates" → H2.
- No navigation, no product tour, no pricing table.

### H2 — OTP sign-in (no password, no form)
- On landing/click, OTP is auto-sent to the known email.
- Screen: "We've sent a 6-digit code to a•••@company.com" + OTP boxes, auto-advance.
- Resend timer, "Use a different email" fallback, code expiry and attempt limits.
- Microcopy: "No password. This just confirms it's you."
- Success → H3. Names reveal with a subtle animation — this is the reward moment.

### H3 — Shortlist revealed
- Same 10 cards, now with names (only for candidates who consented to be shown).
- Each card: name, current role, experience, location, top skills, match reasons ("5 yrs oncology · Dubai-based · DHA licensed"), availability.
- **Only #1 and #4 pre-selected by default** (decided 17 Dec — not all ten). Tapping anywhere on the whole card toggles selection; selected = thick indigo outline + tint + "✓ Selected for AI interview" badge. Select all / Deselect available. Filter chips optional (experience, location) — keep light.
- **Sticky CTA (capped width, centred):** "Send AI interviews to 2 — free", count updates live as cards are tapped.
- Secondary: "Not right? Tell us what to change" → quick feedback chips (skills, location, experience) to refine matching.

### H4 — Confirm & send
- Summary: role, number of candidates, what they receive, expected turnaround ("most complete within 24–48 hrs").
- Optional: screening questions the hirer wants the AI to ask — prefilled suggestions (editable), or **Upload Excel / Upload PDF** with an imported-questions preview before sending. Keep skippable.
- **CTA:** "Send interviews."
- Confirmation state: "Interviews sent. We'll notify you as each candidate completes."

### H5 — Live pipeline (the only "dashboard")
- Simple list/board: Invited → Interviewing → Completed → Reviewed.
- Each candidate row shows status and time. No other modules, no settings maze.
- Empty/progress state sets expectation and shows nudge status ("Reminder sent to 4 candidates").

### H6 — Completion notification (the hook)
- Email/push the moment one finishes: **"[Name] completed their AI interview. Review now."**
- Deep link straight to H7, already signed in (magic link + session).

### H7 — Review
- Scorecard first: overall score, skill breakdown, strengths, concerns, transcript/recording, resume.
- **Actions:** Shortlist / Reject / "Ask a follow-up question" (AI re-interviews async).
- After reviewing one: "3 more completed interviews waiting" → next, keeping momentum.

### H8 — Conversion
- After free interviews are used or first shortlist action: pricing prompt in context —
  "You've used your 10 free interviews. Continue with [plan] to interview more candidates for this role."
- Billing details only now, never before value.
- Option to add another role (repeat H1 pattern with a new ad).

---

## B. Candidate journey

### C0 — Invite (off-platform)
- **Trigger:** candidate is a narrow match for a live role (e.g. oncology nurse, Dubai — one of ~20 matched).
- Email/WhatsApp: "You're matched to a [role] opening in [location]. The employer is reviewing candidates this week."
- Personalised link: identifies candidate + job. No generic job board.

### C1 — Personalised job page (pre-login)
- Role, company type/name (as consented), location, salary range, shift/contract, key requirements.
- **"Why you matched"** — their experience/skills mapped to the role. This is the candidate's hook.
- What happens next in 3 steps: confirm profile → AI interview (15 mins) → employer reviews.
- **CTA:** "I'm interested" → C2. Secondary: "Not for me" with one-tap reason (location, salary, timing) — feeds matching.

### C2 — OTP sign-in
- Same pattern as hirer: OTP auto-sent to known email/phone, masked destination shown.
- No password, no registration form.

### C3 — Confirm profile (prefilled, 60 seconds)
- Prefilled from source data: name, role, experience, location, key skills, licence/certifications where relevant.
- Candidate edits only what's wrong. Upload/confirm resume optional at this stage.
- **Consent toggle (required, plain language):** "Share my name, profile and interview with this employer."
- **CTA:** "Continue to interview."

### C4 — Interview prep
- What to expect: duration, question style, language, deadline.
- Mic/camera check, quiet-place tip, "You can pause between questions" if supported.
- **CTA:** "Start AI interview." Secondary: "Do it later" → reminder scheduling.

### C5 — AI interview
- One question at a time, progress indicator, thinking time, re-record option if allowed.
- No dead ends: connection-drop recovery, resume where left off.

### C6 — Done / waiting
- Confirmation: "Interview submitted. [Employer] typically reviews within 2–3 days."
- Status timeline: Submitted → Under review → Decision.
- Set expectation honestly; no fake "you're shortlisted" language.

### C7 — Outcome notifications
- Shortlisted: next-step details, scheduling link for human round, what to prepare.
- Not selected: respectful closure + "We'll match you to similar roles" opt-in — keeps supply in the marketplace.
- Later (not v1): candidate contribution model, once value is proven.

---

## C. The loop that makes it work

```
LinkedIn ad → AI outreach → Hirer reveals shortlist (OTP)
     → Sends free AI interviews → Candidate invite (personalised)
     → Candidate OTP + consent → AI interview
     → Hirer notified instantly → Reviews scorecard
     → Shortlist / more interviews → Pays to continue
```

Each side's completion is the other side's notification. That loop, not features, is the product.

## D. Edge cases & guardrails

- **Link forwarding:** tokenised links expire; OTP still required to reveal names, so a forwarded link alone exposes nothing personal.
- **OTP abuse:** rate limits, expiry, max attempts, one active code per email.
- **Candidate privacy:** no name/photo/contact before hirer sign-in *and* candidate consent; withdrawal removes them from shortlists.
- **No completions:** automated candidate reminders; hirer sees honest pipeline status; offer refreshed shortlist if response is poor.
- **Wrong match feedback:** one-tap reasons on both sides feed the matching model.
- **Accessibility/mobile:** most traffic will be mobile from email/WhatsApp — design mobile-first, large tap targets, OTP autofill.

## E. Success metrics

- Hirer: link click → OTP completion → interviews sent → first review → paid conversion.
- Candidate: invite open → interested → OTP → interview completion rate and time-to-complete.
- Loop health: % of sent interviews completed within 48 hrs; hirer review rate within 24 hrs of notification.

## F. Open questions for the brief owner

1. Shortlist size: 3–5 or 10? Are all 10 interviews free, or only the first batch?
2. Can the hirer see candidate names before candidates consent, or only profiles?
3. Which channels for candidate invites — email only, or WhatsApp/SMS too?
4. Is the company name shown to candidates up front, or revealed after interest?
5. What does the hirer pay for exactly — per interview, per role, or subscription?
