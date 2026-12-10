# Application tracker: example and schema

**This is the schema reference, not your tracker.** Your real tracker lives in your own job-search folder at `wiki/applications.md`. The `track-application` skill creates it and keeps it up to date. You rarely edit it by hand. See `references/workspace-layout.md`.

The two rows below are **fictional**. Northstar and BlueCart are not real companies. Skills never treat these rows as real history.

**Privacy.** A filled tracker holds companies you applied to, and the first names and roles of your contacts. Keep it in your own folder. Never put it in a public repo.

**What reads it.** `wiki/learnings.md` holds the prose lessons. This table holds the structured rows that `followup` (when to chase) and `patterns` (what converts) count.

---

| Num | Company | Role | Type | Status | Applied | Responded | Interview | Source | Score | Verdict | Knockouts | Outcome reason | Contact | Follow-ups | Last follow-up |
|-----|---------|------|------|--------|---------|-----------|-----------|--------|-------|---------|-----------|----------------|---------|-----------|----------------|
| 1 | Northstar | Regional Sales Manager | Enterprise sales | interview | 2026-06-10 | 2026-06-15 | 2026-06-28 | referral-warm | 4.2 | GO | passed | - | Priya, recruiter | 1 | 2026-06-20 |
| 2 | BlueCart | Finance Controller | Controllership | rejected | 2026-06-05 | - | - | job-board | 3.1 | CAUTION | passed | Level mismatch: role scoped two levels below target | - | 0 | - |

---

## Field rules

- **Num:** sequential, never reused.
- **The row key:** Company + Role + Applied. No two rows share a key. Skills find a row by this key when they update it, so two roles at one company never get mixed up.
- **Type:** a role archetype from `me/targets.md` (for example "Enterprise sales" or "Controllership"), or `Other`. Starter archetypes per function are in `references/function-archetypes.md`. Older v2 trackers may use AI, Consumer, Enterprise, Fintech or Telco. Those rows stay valid.
- **Status:** one of `evaluated`, `applied`, `screening`, `responded`, `interview`, `offer`, `rejected`, `discarded`, `skip`. Use these exact words. The `patterns` and `followup` skills classify on them.
  - `discarded` means it went dead with no formal rejection.
  - `skip` means you chose not to continue: you never applied, or you withdrew. A withdrawal has "withdrew: reason" in Outcome reason.
- **Applied:** `YYYY-MM-DD` you sent the application.
- **Responded:** `YYYY-MM-DD` of the first real reply, not an automatic acknowledgement. `-` until then. It also shows the row reached screening, even if it later closed.
- **Interview:** `YYYY-MM-DD` of the first interview, scheduled or held. `-` until then. It also shows the row reached interview, even if it later closed.
- **Source:** how the application started. One of:
  - `recruiter-outbound`: a recruiter or headhunter came to you.
  - `referral-warm`: someone who knows your work vouched for you to the hiring team.
  - `referral-list`: a weak-tie forward. An alumni list, a name passed on, or a forward without vouching.
  - `career-site`: you applied directly on the company's own careers page.
  - `job-board`: you applied through a job board such as LinkedIn Jobs, Naukri or Indeed.
  - `cold-direct`: **older rows only.** A direct application where the channel was not recorded. v2 trackers used this one value for both career sites and job boards. These rows stay valid and are reported as their own group. New rows use `career-site` or `job-board`.
  Keep the two referral kinds apart, and keep career sites and job boards apart. Each pair can convert very differently, and only separate values let your tracker show it.
- **Score:** the `evaluate` skill's score, X.X out of 5, if the role was evaluated, else `-`. One scale everywhere: 3.5 or higher GO, 2.5 to 3.4 CAUTION, below 2.5 SKIP.
- **Verdict:** `GO`, `CAUTION` or `SKIP`, copied from the evaluation report, after any override. A failed knockout or an anti-match hit can turn a high average into a no, so the verdict is stored, never worked out from the Score. `-` if not evaluated.
- **Knockouts:** `passed`, or `failed: <which one>`, copied from the evaluation report. `-` if not checked. Older trackers have neither column. Skills add both with `-` in old rows, and `apply` checks the job again rather than guess them from a Score.
- **Outcome reason:** required on `rejected`, `discarded` and `skip`. The stated reason, or "no reason given". This is what `patterns` counts. Never guess a reason and write it as fact.
- **Contact:** the contact's first name and role only, for example "Priya, recruiter". Never an email address or a phone number.
- **Follow-ups:** how many follow-ups you actually sent, not drafted. Starts at `0`. `followup` treats 2 or more as COLD and stops drafting.
- **Last follow-up:** `YYYY-MM-DD` of the last follow-up you sent, else `-`.
- **Empty cells:** `-` means "not known yet", never a guess. Older trackers may use a long dash. Skills treat both as empty.
- **Milestone dates stay.** A status change never clears Applied, Responded or Interview.
- **Honesty rule:** record only what happened. A drafted follow-up is not a sent follow-up. A pending decision is not a loss.
