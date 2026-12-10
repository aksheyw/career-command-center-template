# JD evaluation framework

**Purpose:** a fixed way to judge a job description (JD) before you apply.
**Used by:** the `evaluate` skill, and as a quick check inside `apply`.
**User files it reads:** `${CLAUDE_PROJECT_DIR}/me/profile.md`, `me/targets.md` and `me/stories.md`. This file holds only the method.

---

## Order of checks

1. **Knockouts** (yes-or-no filters). A failure here can end the evaluation.
2. **Discipline versus domain.**
3. **"What I repeatedly do" and the anti-match list.**
4. **The seven blocks** (A to G).
5. **Scores and verdict.**

Knockouts come first because they are the filters hiring systems really apply. Recruiter surveys report that most systems do not auto-reject on layout. They do screen on location, work authorisation and required degrees.

---

## Knockout criteria

| Check | Where the answer lives |
|---|---|
| Location or remote rule | `me/targets.md` (cities, remote preference) |
| Work authorisation | `me/profile.md` |
| Required degree, licence, certification | `me/profile.md` |
| Required language | `me/profile.md` |
| Hard minimum (years, level, clearance) | `me/profile.md` |
| User's own deal-breakers | `me/targets.md` |

Output:

```
KNOCKOUTS
Location: [pass / fail / unclear]
Work authorisation: [pass / fail / unclear]
Degree or licence: [pass / fail / not required]
Language: [pass / fail / not required]
Hard minimum: [pass / gap of N / not stated]
Deal-breakers: [none hit / which one]
```

"Unclear" means the JD or the profile does not say. Ask the user. Do not guess.

---

## Discipline versus domain

- **Discipline** is what the person does all day. Read it from the responsibilities and the scope words.
- **Domain** is the industry or product word in the title.

Prepare and score for the discipline. A role titled "Payments Product Lead" can be a platform infrastructure role. A role titled "Sales Manager, Healthcare" can be mostly channel management.

---

## "What I repeatedly do" and the anti-match list

Both live in `me/targets.md`.
- **What I repeatedly do:** one or two sentences about the work the user has done again and again. Fit is judged against this, not against an employer's label or one past project.
- **Anti-match list:** kinds of role the user has decided not to pursue. A hit overrides a high score.

If either is missing, the skill drafts it from `me/profile.md`, marks it [TO CONFIRM], and asks the user before using it.

---

## Scoring dimensions (1 to 5 each)

| Dimension | 1 (poor) | 3 (acceptable) | 5 (strong) |
|---|---|---|---|
| **CV match** | under 30% of requirements met | 50% to 70% met | over 85% met, each with a proof point |
| **Direction fit** | no step toward the target in `me/targets.md` | sideways move, decent company | a clear step toward the target |
| **Pay** | below the user's floor | around market | above target, or strong upside |
| **Culture and team** | red flags | neutral or unknown | strong signs of a good team |
| **Red flags** | several concerns | minor concerns | clean, live posting, healthy company |
| **Overall** | would not apply | worth it with caveats | strong match, do it first |

**Verdict:**
- Average 3.5 or higher: **GO**
- Average 2.5 to 3.4: **CAUTION** (name the concerns, ask the user)
- Average below 2.5: **SKIP** (say why)
- A failed knockout or an anti-match hit overrides the average.
- If there is no target range in `_private/compensation.md`, pay is not scored. Average the other five and say so.
- These bands are the one scale for the whole plugin: `evaluate`, `apply` and the tracker's Score column all use X.X out of 5 and these band names.

---

## The seven blocks

### Block A: Role classification

Read the user's function and archetypes from `me/targets.md`. If they are missing, use the starter set for that function in `${CLAUDE_PLUGIN_ROOT}/references/function-archetypes.md`.

```
ROLE CLASSIFICATION
Function: [product / sales / finance / operations / consulting / marketing / HR / general management / other]
Role type: [from the user's list or the starter set]
Discipline: [what the job does all day]
Domain: [industry word]
Seniority: [individual contributor / manager / senior manager / director / VP / head]
Remote: [yes / no / hybrid]
Team size: [stated or "not stated"]
User fit level: [strong / moderate / weak]
```

The role type tells you what to lead with. In anything the user reads, say "role type", never "archetype". The word "archetype" appears only in a file name. Take the "lead with" line from `me/targets.md` or from the function's block in `function-archetypes.md`.

### Block B: CV to JD alignment

For each JD requirement:
- **Match:** quote the proof point from `me/profile.md` (under 125 characters).
- **Partial:** name the closest real experience and an honest bridge.
- **Gap:** say so plainly, then suggest what the user could do about it.

Rules:
- Use only facts and numbers in `me/profile.md`.
- Follow the never-claim list in `me/profile.md`.
- Never turn a gap into a match by stretching a word.

Output a match percentage and a gap table.

### Block C: Seniority

Compare the JD's level with the target level in `me/targets.md`.
- **Below target:** is it worth it for the company, the scope or the timing? Prepare a one-line honest answer to "is this a step down for you?".
- **At target:** standard positioning.
- **Above target:** lead with the strongest scope and the clearest growth line.

### Block D: Pay

Read the user's floor and target range from `${CLAUDE_PROJECT_DIR}/_private/compensation.md`. If there is none, skip the pay score and say so. Do not score pay against a guess.

If there is a range, research with WebSearch: AmbitionBox, Glassdoor, Naukri's salary pages, or local equivalents. Levels.fyi and Blind cover mostly tech roles.
- Write every source's URL and the date you checked it.
- Compare against the user's target range. Pay data lives in `${CLAUDE_PROJECT_DIR}/_private/`. Never copy it into another file.
- If the user is between jobs, there is no "current salary" to beat. Compare against the target and the market.
- Count base, bonus, equity (stock or ESOPs) and location.

### Block E: Personalisation plan

Top 5 resume edits for this role, each with example text drawn from the user's own facts. Top 3 LinkedIn edits.

### Block F: Story mapping

Map stories from `me/stories.md` to the JD's requirements:

| JD requirement | Best story | Why | Backup |
|---|---|---|---|

Open the full story before you rely on it. An index row is not enough. Any requirement with no good story is a **story gap**. List it in the report. Never write it into `me/stories.md` from here.

### Block G: Is the posting real and live?

**Good signs:** posted within the last 30 days; a specific JD; a named team or hiring manager; signs the company is hiring.

**Caution:** reposted several times; a vague JD ("wear many hats"); recent layoff news; no pay range where the law requires one.

**Flag to the user:** posted more than about 30 days ago (older postings are more often "ghost jobs" that will not be filled); requirements that do not match the title; "urgent" postings that keep coming back.

---

## Output format

```
JD EVALUATION REPORT

Company: [name]
Role: [title]
JD saved at: sources/jd-<company>-<role>-<date>.md
Date evaluated: [date]

KNOCKOUTS: [all passed / failed: X]
DISCIPLINE: [..]  DOMAIN: [..]
MATCHES "WHAT I REPEATEDLY DO": [yes / partly / no, one line why]
ANTI-MATCH HIT: [none / which item]

Function and role type: [..]

SCORES:
  CV match:          [X/5]
  Direction fit:     [X/5]
  Pay:               [X/5, or "skipped: no target range"]
  Culture and team:  [X/5]
  Red flags:         [X/5]
  Overall:           [X/5]
  AVERAGE:           [X.X/5]

VERDICT: [GO / CAUTION / SKIP]
REASON: [one or two sentences]

KEY STRENGTHS:
- [strength, with the profile line that proves it]

KEY GAPS:
- [gap, plus what the user could do]

RECOMMENDED STORIES: [names from me/stories.md]
POSTING: [looks live / caution / suspicious]
OPEN ITEMS: [every TO CONFIRM item]

NEXT STEP: [run apply / check X first / skip]
```
