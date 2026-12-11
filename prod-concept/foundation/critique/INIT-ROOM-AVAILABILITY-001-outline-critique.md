## Review: unrevised outline (fifth review, after fixes)

**Scrutiny:** Full (net-new feature), plus Specialized (the board shows who is booked where, which is personal data under the DPDP Act). Dimension most at risk: Product Scope, because the board is only useful if what it shows is exact and trustworthy.
**This pass:** full resweep of the current outline. The findings of the fourth review were re-checked against the text. S3 is closed (the scope boundary note now says "this time"). U3 is closed in part: "office day" is now defined, but it left a decision open that nothing tracks (S4 below, introduced by that fix). No earlier finding has regressed. Reviewed as an outline. Not run: OKF check (none given), code-graph check (none given), localization check (single market).

### Named rooms and their availability on the portal — EVALUATION SCORECARD
**Reviews:** prd/INIT-ROOM-AVAILABILITY-001-outline.md (no revision line; unrevised outline)

#### 0. Overall Verdict
**Overall:** PASS

| # | Dimension | Score |
|---|-----------|-------|
| 1 | Opportunity & Traceability | 5/5 |
| 2 | Product Scope | 4/5 |
| 3 | UX & Ecosystem Impact | 5/5 |
| 4 | Metric & Data Rigor | 4/5 |

#### 1. Launch Readiness Status
**Status:** READY
*(Ready to go to `/prd-think`. Not ready for engineering hand-off. Only polish remains.)*

#### 2. The "Start Here" Pointer
> 🚨 **Critical Showstopper:** No showstopper — see dimension findings for non-blocking gaps.

#### 3. 4-Dimensional Audit Details

* **PRODUCT SCOPE - S4. The public-holiday decision is open in lock 3 but not tracked, and the board has no interim behavior**
  * **The Critique:** Lock 3 now says "Public holidays: PM to decide whether they count". That is an honest disclosure, but the "Open questions" section lists only one question, so a reader scanning it believes nothing else is undecided. An engineer reading lock 3 also does not know what the board shows on a public holiday until the PM decides. This arose from the fix for U3 in the fourth review, which I applied as written without adding it to the open questions.
  * **Write-Ready Replacement** (lock 3, and a new open question; the interim default is for the PM to confirm):
    ```
    3. The board covers today, 09:00 to 19:00 local time, on an office day. An office day is Monday to Friday. Until the PM decides otherwise, public holidays count as office days.

    - **Public holidays.** Should a public holiday count as an office day? Until decided, it does, and the board shows rooms as on any other weekday.
    ```

* **PRODUCT SCOPE - S5. The Problem and Success statements, and one sample row, still say "hour"** *(non-blocking)*
  * **The Critique:** The Problem says "which named rooms are free at that hour", the Success statement says "free at the hour he needs", and the sample room Banyan is "Busy at the hour a director asks for". Locks 1 and 4 and rule 5 judge free by the time, with busy blocks at their real start and end. These three lines are narrative, so the risk is small, but they are the first lines an engineer reads and they use the wording that the third review (S1) and the fourth review (S3) removed elsewhere.
  * **Write-Ready Replacement:**
    ```
    Problem: ... he cannot see which named rooms are free at that time. ...
    Success: Arjun can open one board, see every named room with its capacity, tell which are free at the time he needs, and what he sees agrees with the room's own schedule.
    Banyan sample row, purpose: Busy at the time a director asks for
    ```

* **OPPORTUNITY & TRACEABILITY - O2. The Review row does not list the fourth review's findings** *(non-blocking)*
  * **The Critique:** The Review row lists the findings applied from the first, second and third reviews. S3 and U3 of the fourth review are now applied but not listed, so the row understates what has been done. It is the same kind of drift as O1 in the third review (a stale Review row), and it will recur after every review unless the row is updated each time.
  * **Write-Ready Replacement:**
    ```
    | Review | `prod-concept/foundation/critique/INIT-ROOM-AVAILABILITY-001-outline-critique.md` (findings F1 to F8 of the first review, P1 to P3, U1, M1 and M2 of the second, S1, S2, U2, M3 and M4 of the third, and S3 and U3 of the fourth, applied to this outline) |
    ```

* **METRIC & DATA RIGOR - M5. Rule 6, lock 3b and rule 12 state the 60-second figure as absolute, the target says 99%** *(non-blocking)*
  * **The Critique:** Rule 6 says "The board matches the room's schedule within 60 seconds", and rule 12 says "a change shows within 60 seconds", with no share attached. The target and the non-functional line say "for at least 99% of changes". The same figure is worded two ways, so a change that takes 90 seconds either breaks rule 6 or meets the target, depending on which is read. The guardrail (shown free for more than 2 minutes after becoming busy: 0) already caps the tail, so the fix is to say so in the rule itself. This is the same kind of mismatch as M4 in the third review, and was not caught then.
  * **Write-Ready Replacement:**
    ```
    6. A change on a room's schedule shows on the board within 60 seconds, for at least 99% of changes. No change stays unshown for more than 2 minutes (see rule 11).
    12. The board keeps itself up to date while it is open, so that a change shows within the time set in rule 6, without the employee reloading the page.
    ```

#### 4. Prioritized Action Checklist

**🔴 Critical Requirements (Must fix before engineering hand-off):**
- None.

**🟡 Optimizations (Nice-to-have polishing before launch):**
- [ ] S4: track the public-holiday decision as an open question and give lock 3 an interim default.
- [ ] M5: make rule 6 and rule 12 say "at least 99%" like the target.
- [ ] S5: change "hour" to "time" in the Problem, Success statement and the Banyan sample row.
- [ ] O2: add S3 and U3 of the fourth review to the Review row.

#### 5. Cross-document caveats (non-scoring)
- **Team-only viewing before release.** The metrics plan says portal use without the company work account is zero. The outline's guardrail says "0, from release", and lock 7 lets the product team see the board before sign-in exists. PM action: confirm that the product team's viewing before release is an accepted exception to the plan's guardrail, and say so in the PRD. (Raised in the fourth review; unchanged.)
- **Speed is a guardrail in the metrics plan.** The plan lists the portal list time under guardrails ("do not slow these"). The outline lists speed under targets. PM action: decide whether to move it, or keep it under targets and say why.
- **Vision and backlog out of step.** The backlog still carries the "Custom Outlook add-in or Teams app" row tagged future, though vision rev 7 no longer states a position on it, and the backlog says "Seeded from vision rev 6". PM action: decide whether to drop that row and refresh the seed note. Nothing was changed.
- **Half of one MVP feature is left behind.** The vision's MVP says availability is "shown on the portal and respected by the mailbox". This outline delivers the showing only. PM action: make sure the booking initiative picks up the "respected by the mailbox" half.
- **Metric name overlap.** The metrics plan defines "cross-surface agreement within 60 seconds" for bookings, changes and cancellations. The outline's "agreement within 60 seconds" is a one-way read of the schedule. PM action: give it its own name or map it to the plan's.
- **Office week and public holidays.** The metrics plan defines the office week as Monday to Friday, 09:00 to 19:00 and is silent on public holidays. Lock 3 now matches it on the days. PM action: settle holidays in the PRD (see S4).
- **No quantitative target is looser than the plan.** The 2-second, 60-second and 99.5% figures match the metrics plan's current values. The 2-minute unknown limit is the outline's own and is provisional.

---

## Review: unrevised outline (fourth review, after fixes)

**Scrutiny:** Full (net-new feature), plus Specialized (the board shows who is booked where, which is personal data under the DPDP Act). Dimension most at risk: Product Scope, because the board is only useful if what it shows is exact and trustworthy.
**This pass:** full resweep of the current outline. The findings of the third review were re-checked against the text. O1, S2, U2, M3 and M4 are closed. S1 is closed except for one leftover word (S3 below, a partial regression of S1, first caught in the third review). Reviewed as an outline. Not run: OKF check (none given), code-graph check (none given), localization check (single market).

### Named rooms and their availability on the portal — EVALUATION SCORECARD
**Reviews:** prd/INIT-ROOM-AVAILABILITY-001-outline.md (no revision line; unrevised outline)

#### 0. Overall Verdict
**Overall:** PASS

| # | Dimension | Score |
|---|-----------|-------|
| 1 | Opportunity & Traceability | 5/5 |
| 2 | Product Scope | 4/5 |
| 3 | UX & Ecosystem Impact | 4/5 |
| 4 | Metric & Data Rigor | 5/5 |

#### 1. Launch Readiness Status
**Status:** READY
*(Ready to go to `/prd-think`. Not ready for engineering hand-off. Only polish remains.)*

#### 2. The "Start Here" Pointer
> 🚨 **Critical Showstopper:** No showstopper — see dimension findings for non-blocking gaps.

#### 3. 4-Dimensional Audit Details

* **PRODUCT SCOPE - S3. Partial regression of S1: the scope boundary note still says "hour"**
  * **The Critique:** The third review (S1) moved "free" from the hour to the time. The scope boundary note still reads "will a booking request for this hour be accepted". It is one word, but it is the sentence that defines what the board does not answer, and it now disagrees with lock 4 and rule 5.
  * **Write-Ready Replacement:**
    ```
    **Scope boundary note:** the board answers "as of the last update, is this room free at this time". It does not answer "will a booking request for this time be accepted"; that is decided when the booking is made, in a later initiative.
    ```

* **UX & ECOSYSTEM IMPACT - U3. "Office day" is used but never defined** *(non-blocking)*
  * **The Critique:** Skeleton 2d says the board shows no free rooms "on a day that is not an office day". Nothing says which days those are. An engineer must guess whether weekends only, or public holidays too. The metrics plan defines the office week as Monday to Friday, 09:00 to 19:00, and the outline should say so itself.
  * **Write-Ready Replacement** (the public-holiday choice is for the PM):
    ```
    3. The board covers today, 09:00 to 19:00 local time, on an office day. An office day is Monday to Friday. Public holidays: PM to decide whether they count.
    ```

#### 4. Prioritized Action Checklist

**🔴 Critical Requirements (Must fix before engineering hand-off):**
- None.

**🟡 Optimizations (Nice-to-have polishing before launch):**
- [ ] S3: change "this hour" to "this time" in the scope boundary note.
- [ ] U3: define an office day in lock 3 and decide about public holidays.

#### 5. Cross-document caveats (non-scoring)
- **Team-only viewing before release.** The metrics plan says portal use without the company work account is zero. The outline's guardrail says "0, from release", and lock 7 lets the product team see the board before sign-in exists. PM action: confirm that the product team's viewing before release is an accepted exception to the plan's guardrail, and say so in the PRD.
- **Speed is a guardrail in the metrics plan.** The plan lists the portal list time under guardrails ("do not slow these"). The outline lists speed under targets. PM action: decide whether to move it, or keep it under targets and say why.
- **Vision and backlog out of step.** The backlog still carries the "Custom Outlook add-in or Teams app" row tagged future, though vision rev 7 no longer states a position on it, and the backlog says "Seeded from vision rev 6". PM action: decide whether to drop that row and refresh the seed note. Nothing was changed.
- **Half of one MVP feature is left behind.** The vision's MVP says availability is "shown on the portal and respected by the mailbox". This outline delivers the showing only. PM action: make sure the booking initiative picks up the "respected by the mailbox" half.
- **Metric name overlap.** The metrics plan defines "cross-surface agreement within 60 seconds" for bookings, changes and cancellations. The outline's "agreement within 60 seconds" is a one-way read of the schedule. PM action: give it its own name or map it to the plan's.
- **No quantitative target is looser than the plan.** The 2-second, 60-second and 99.5% figures match the metrics plan's current values. The 2-minute unknown limit is the outline's own and is provisional.

---

## Review: unrevised outline (third review, after fixes)

**Scrutiny:** Full (net-new feature), plus Specialized (the board shows who is booked where, which is personal data under the DPDP Act). Dimension most at risk: Product Scope, because the board is only useful if what it shows is exact and trustworthy.
**This pass:** full resweep of the current outline. The findings of the second review were re-checked against the text. P1, P2, P3, U1, M1 and M2 are closed, and no earlier finding has regressed. The new findings below are smaller, with one exception (S1) that should be fixed before the PRD. Reviewed as an outline. Not run: OKF check (none given), code-graph check (none given), localization check (single market).

### Named rooms and their availability on the portal — EVALUATION SCORECARD
**Reviews:** prd/INIT-ROOM-AVAILABILITY-001-outline.md (no revision line; unrevised outline)

#### 0. Overall Verdict
**Overall:** PASS

| # | Dimension | Score |
|---|-----------|-------|
| 1 | Opportunity & Traceability | 4/5 |
| 2 | Product Scope | 4/5 |
| 3 | UX & Ecosystem Impact | 4/5 |
| 4 | Metric & Data Rigor | 4/5 |

#### 1. Launch Readiness Status
**Status:** READY WITH CAVEATS
*(Ready to go to `/prd-think`. Not ready for engineering hand-off.)*

#### 2. The "Start Here" Pointer
> 🚨 **Critical Showstopper:** No showstopper — see dimension findings for non-blocking gaps. The one to fix first is S1: lock 4 and rule 5 judge "free" by the hour, while lock 1 draws busy blocks at their real times, so a room with a 15-minute entry could show as busy for the whole hour.

#### 3. 4-Dimensional Audit Details

* **OPPORTUNITY & TRACEABILITY - O1. The Review row cites a path that no longer exists**
  * **The Critique:** The header's Review row points to `prod-concept/foundation/INIT-ROOM-AVAILABILITY-001-outline-critique.md`. The critique file was moved to `prod-concept/foundation/critique/`, so the cited path is now unreal. A citation presented as fact that another reader cannot open is a traceability gap, however small.
  * **Write-Ready Replacement:**
    ```
    | Review | `prod-concept/foundation/critique/INIT-ROOM-AVAILABILITY-001-outline-critique.md` (findings F1 to F8 of the first review, P1 to P3, U1, M1 and M2 of the second, and S1, S2, U2, M3 and M4 of the third, applied to this outline) |
    ```

* **PRODUCT SCOPE - S1. "Free" is judged by the hour, but busy blocks are drawn at real times**
  * **The Critique:** Lock 1 shows busy blocks and lock 4, rule 5 and skeleton 2b say a room is free "for an hour" only if nothing is on its schedule "at that hour". Read literally, a 15-minute stand-up at 4:00 makes the whole 4 o'clock hour busy, though the room is free for the rest of it. An engineer must guess which reading is meant, and it changes what Arjun sees for "free at 4".
  * **Write-Ready Replacement** (lock 4, rule 5 and skeleton 2b):
    ```
    4. Anything on a room's schedule at a time makes the room busy: an accepted meeting, a request still waiting for acceptance, a tentative hold, an all-day entry, or a block placed on the room by its owner. Only a time with nothing on it is free. Busy blocks on the board start and end at the entry's own start and end times.

    5. A room is free at a time only if nothing is on its schedule at that time. Anything on it, of any kind, including a request waiting for acceptance, makes the room busy.

    2b. Today, 09:00 to 19:00, with busy blocks drawn from each entry's start to its end; anything on the schedule makes that time busy
    ```

* **PRODUCT SCOPE - S2. Two rules lean on the locks for their meaning** *(non-blocking)*
  * **The Critique:** Rule 8 says "that sign-in feature" with no antecedent in the rules list, and rule 12 says the board "keeps itself up to date" without tying it to the 60-second target. Each rule should read correctly on its own, because the rules list is what `/prd-think` will challenge. The locks and rules also repeat each other in three places, which is how the earlier mismatch on sign-in crept in.
  * **Write-Ready Replacement:**
    ```
    8. The board is not opened to employees until the backlog feature "Portal sign-in with the employee's company Microsoft account" is delivered.
    12. The board keeps itself up to date while it is open, so that a change shows within 60 seconds, without the employee reloading the page.
    ```

* **UX & ECOSYSTEM IMPACT - U2. Row order and past hours are unspecified** *(non-blocking)*
  * **The Critique:** With up to 50 rooms and no filter, Arjun scans the board looking for a room that holds six. The outline does not say how rooms are ordered, or how hours already past today look, so an earlier busy block could read as free time ahead. Both are choices the PM should make, not the engineer.
  * **Write-Ready Replacement** (the defaults are for the PM to confirm):
    ```
    - Rooms are listed in a fixed order: by building and floor, then by name. Sorting or filtering by capacity is below the line.
    - Hours already past today are shown greyed, so earlier busy blocks are not mistaken for free time ahead.
    ```

* **METRIC & DATA RIGOR - M3. No post-launch validation approach**
  * **The Critique:** The outline now has targets, a success measure and a guardrail set. It does not say how anyone will find out, after release, that a "free" on the board was wrong. The biggest guardrail, rooms shown free that were busy, cannot be checked without a stated routine.
  * **Write-Ready Replacement:**
    ```
    ## Post-launch check
    After release, once a week for the first 8 office weeks, the product owner compares a sample of rooms and hours on the board with each room's own schedule. Any room shown as free that was busy is looked into the same week, and the finding is reported against the guardrail "rooms shown as free for more than 2 minutes after becoming busy".
    ```

* **METRIC & DATA RIGOR - M4. The speed measure and the non-functional line word the same figure differently** *(non-blocking)*
  * **The Critique:** The non-functional line says "the set of rooms and their availability appears in under 2 seconds". The measure says "the room list appears in under 2 seconds". The first includes availability and the second does not, so the same target can be met or missed depending on which is read.
  * **Write-Ready Replacement:**
    ```
    - **Speed.** The board, with every room in the set and its availability, appears in under 2 seconds at the 95th percentile, for up to 50 rooms (provisional).
    ```

#### 4. Prioritized Action Checklist

**🔴 Critical Requirements (Must fix before the outline goes to the PRD):**
- [ ] S1: judge "free" by time, not by the hour, and draw busy blocks at each entry's real start and end.
- [ ] O1: correct the Review row's path.

**🟡 Optimizations (Nice-to-have polishing before launch):**
- [ ] M3: add a weekly post-launch check of the board against the rooms' own schedules.
- [ ] S2: make rules 8 and 12 read correctly on their own.
- [ ] U2: fix the row order and the look of past hours.
- [ ] M4: make the speed target and the non-functional line say the same thing.

#### 5. Cross-document caveats (non-scoring)
- **Speed is a guardrail in the metrics plan.** The plan lists the portal list time under guardrails ("do not slow these"). The outline lists speed under targets. PM action: decide whether to move it, or keep it under targets and say why.
- **Vision and backlog out of step.** The backlog still carries the "Custom Outlook add-in or Teams app" row tagged future, though vision rev 7 no longer states a position on it, and the backlog says "Seeded from vision rev 6". PM action: decide whether to drop that row and refresh the seed note. Nothing was changed.
- **Half of one MVP feature is left behind.** The vision's MVP says availability is "shown on the portal and respected by the mailbox". This outline delivers the showing only. PM action: make sure the booking initiative picks up the "respected by the mailbox" half.
- **Metric name overlap.** The metrics plan defines "cross-surface agreement within 60 seconds" for bookings, changes and cancellations. The outline's "agreement within 60 seconds" is a one-way read of the schedule. PM action: give it its own name or map it to the plan's.
- **No quantitative target is looser than the plan.** The 2-second, 60-second and 99.5% figures match the metrics plan's current values. The 2-minute unknown limit is the outline's own and is provisional.
- **Sign-in guardrail.** Consistent with the metrics plan: lock 7 holds the release until sign-in is delivered.

---

## Historical Archive

| Revision | Date | Verdict | Findings Digest |
|---|---|---|---|
| Unrevised outline, first review | 2026-12-04 | PASS (4, 3, 4, 3) | F1 Problem leads with a pain this initiative does not remove; F2 Backlog reference by row number is wrong and fragile; F3 Source of room name, capacity and location not stated; F4 No rule for a room whose schedule cannot be read or is out of date; F5 What "busy" counts is not fully named, boundary with booking not stated; F6 Release dependency on sign-in named loosely, no way to withdraw the board (regressed in the second review as P1: the naming half was not applied); F7 Readable states and empty cases not specified; F8 No success measure and no guardrail set |
| Unrevised outline, second review | 2026-12-04 | PASS (5, 3, 4, 3) | P1 Regression of F6: sign-in dependency still not named by its backlog feature; P2 Unknown rule did not say whether it applies to the data or to the employee's screen; P3 A room with no name disappeared without a trace; U1 Unknown label and non-office-day case unspecified; M1 Guardrail contradicted the target and the unknown rule; M2 "Use" measure did not say what it counts |
