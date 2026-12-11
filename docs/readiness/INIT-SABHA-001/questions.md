---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.8
kind: initiative
repo: sabha-mk/sabha-meta
role: product-manager
lane: pm
act: judge
actor: kmanoj845
actor-type: agent
model: claude-sonnet-5-5
---

# Questions — INIT-SABHA-001

## Q1 of 5 — What outcome for people does success measure?

- question: Success for candidate 1 counts that every named room is backed by one mailbox, which REQ-01 (the add-a-name rule) already guarantees. What should success count instead or in addition?
- scenario: Success (success-measure) counts rooms the maintainer Dev Patel confirms as 100% backed by one mailbox and 0 names without one. But REQ-01 refuses any name without exactly one mailbox, so the count is 100% by construction and is an acceptance test, not an outcome for Meera Iyer or Arjun Shah. The outline's success measure was an outcome for them; the PRD moved it to Dev Patel to satisfy the counted-by-actor rule.
- example: "Success is that in the first 4 weeks after launch, at least [N]% of room picks made by employees resolve to a room backed by exactly one mailbox, counted in the product's log, counts only, no personal data."
- recommendation: B — It is the only option that counts an action of the named actor and can fail; A is true by construction and C depends on a path that does not exist. B adds one counts-only data flow you must accept.
- kind: success
- options:
  - A: Keep as written: maintainer confirmation of 100% / 0 names, accepted as a launch-readiness check and recorded as an accepted risk. Pros: No new data flow; checkable on this initiative alone. Cons: Cannot fail once REQ-01 holds, so it measures nothing about the job; fails the success-measurable bar.
  - B: Count what employees do: in the first 4 weeks, the share of room picks (journey JRN-01) by employees that resolve to exactly one mailbox, with the threshold you choose. Pros: An action of the actor; can fail; needs only the picker this PRD already has. Cons: Needs a new counted-picks data flow (counts only, no names of people) declared in the PRD.
  - C: Count employee-reported mismatches: employees (Meera, Arjun) who report a picked room whose calendar did not match it, threshold 0 in the 4-week window. Pros: Measures the pain in the problem statement directly. Cons: Depends on a reporting path no PRD row defines yet; low volume makes 0 weak evidence.
- raiser: product-manager
- blocks: true
- answer: Own words, building on A and B: REQ-01 only proves a mailbox exists and is not shared, not that it is the right room, so success must be able to fail on that. Success is that the maintainer (Dev Patel) confirms, room by room, that each name's mailbox is the room the name says (checked against the real room), 100% of named rooms confirmed, at launch and weekly for the first 4 weeks; counts of confirmed and unconfirmed rooms are kept in the product's log, counts only, no personal data. B is rejected because counting employee picks is also true by construction (a pick can only be a name in the set), and C needs a reporting path no PRD defines.
- answered-by: policy
- round: 1
- applies-to: 1

## Q2 of 5 — Is the kill criterion kept in the PRD?

- question: Outline answer Q3 (the PM's success and kill choice) set a kill rule of a name-to-mailbox mismatch in more than 2 room-weeks in the first 4 weeks; the PRD carries only the ASM-01 (the assumption that every named room already has one mailbox) kill. Keep or drop the weekly-mismatch kill?
- scenario: Decision PDC-05 (the success and kill thresholds decision) says kill thresholds were chosen as option A, but the PRD text has no mismatch-weeks kill, so the decision record and the prose disagree and the PM at the PRD gate has no stop rule after launch.
- example: "The initiative is killed if, in the first 4 weeks after launch, a named room and its mailbox disagree in more than 2 room-weeks, or if a named room cannot be backed by exactly one mailbox at the PRD gate and is not fixed or dropped."
- recommendation: A — It is the rule you already chose and costs one extra figure in REQ-07. B and C change your decision without a reason.
- kind: success
- options:
  - A: Restore the kill: the initiative fails if a name and its mailbox disagree in more than 2 room-weeks in the first 4 weeks, and REQ-07 (weekly counts) reports mismatches per room. Pros: Matches what you chose at the outline; gives a real stop rule. Cons: The weekly count must also show mismatch per room, a small addition to REQ-07.
  - B: Drop it: only the ASM-01 kill at the PRD gate remains, and PDC-05 is reworded to say so. Pros: Simplest; nothing to count after launch. Cons: Nothing stops a launched set that drifts; contradicts the outline answer.
  - C: Replace with a stricter rule: any mismatch in the 4 weeks fails and triggers a fix. Pros: Fits a 100% success threshold. Cons: Makes one bad room fail the initiative, the strictness the outline already flagged.
- raiser: product-manager
- blocks: true
- answer: A — Restore the kill: the initiative fails if a name and its mailbox are found not to match the real room in more than 2 room-weeks in the first 4 weeks, as well as if a named room cannot be backed by exactly one mailbox at the PRD gate and is not fixed or dropped; REQ-07 reports mismatches per room.
- answered-by: policy
- round: 1
- applies-to: 1

## Q3 of 5 — Can the maintainer take a name out of the set in this initiative?

- question: The PRD relies on a name being dropped (assumption ASM-01, that every room has one mailbox, and the Rollback note in nfr) while adding or retiring a room is a separate backlog row. Is removal part of this initiative?
- scenario: If ASM-01 is false for a room, Dev Patel must "drop the room from the set" before launch, and Rollback says "emptying the set" returns employees to the REQ-04 (empty set) message. No requirement gives the maintainer a way to remove a name, and the non-goals leave retire to the later row, so the two statements cannot both be true.
- example: "Before launch the maintainer can remove a name from the set; the removed name can no longer be picked. Removing a name after launch is the backlog row 'Add a room to the set or retire one'."
- recommendation: A — The pre-launch removal is what ASM-01 and Rollback already assume, and it costs one requirement. B leaves a wrongly added name with no remedy; C bundles two jobs.
- kind: scope
- options:
  - A: Add a requirement: before launch the maintainer can remove a name from the set; retire after launch stays in the later row. Pros: Makes ASM-01's default and Rollback true; small. Cons: Overlaps the later "add or retire" row, which needs a line in non-goals.
  - B: Keep removal out: reword ASM-01's default to "the room is never added" and Rollback to "the set is not launched with that room"; the retention in nfr Privacy waits for the later row. Pros: No overlap with the later row; PRD stays small. Cons: No undo for a wrongly added name until the later row ships.
  - C: Pull the whole add-and-retire row into this initiative. Pros: One coherent set-management capability. Cons: Bundles two jobs; delays the first backlog row.
- raiser: product-manager
- blocks: true
- answer: A — Add a requirement: before launch the maintainer can remove a name from the set; the removed name can no longer be picked. Removing a name after launch stays in the backlog row 'Add a room to the set or retire one'.
- answered-by: policy
- round: 1
- applies-to: 1

## Q4 of 5 — What happens when the mailbox check cannot run while adding a name?

- question: When the maintainer adds a name and the company's Microsoft 365 cannot be asked whether the mailbox exists, what does the maintainer see?
- scenario: REQ-01 (the add-a-name rule) refuses a name unless an existing room mailbox backs it, but the negative-paths entry for the set says "unavailable: n/a, the set holds no schedule". The check itself depends on Microsoft 365 being reachable; an unreachable check currently reads the same as "no mailbox".
- example: "If the company's mailbox list cannot be checked when a name is added, the name is not added and the maintainer sees that the mailbox could not be checked right now, which is not the message for a name with no mailbox."
- recommendation: A — It keeps the set free of unchecked names without adding a pending state. C hides outages; B adds a state the job does not need.
- kind: user-visible
- options:
  - A: The add is refused with a message that the mailbox could not be checked right now, distinct from "no mailbox exists"; nothing is added. Pros: Never adds an unchecked name; maintainer knows to retry. Cons: One more message state.
  - B: The name is held as pending and added when the check next succeeds. Pros: No retry by the maintainer. Cons: A pending name is a second kind of name; risks showing an unchecked room.
  - C: Treat it as "no mailbox" and refuse with the same message. Pros: Nothing new to specify. Cons: Maintainer cannot tell a missing mailbox from an outage.
- raiser: product-manager
- blocks: true
- answer: A — If the company's mailbox list cannot be checked when a name is added, the name is not added and the maintainer sees that the mailbox could not be checked right now, which is not the message for a name with no mailbox.
- answered-by: policy
- round: 1
- applies-to: 1

## Q5 of 5 — How is a maintainer recognised before portal sign-in exists?

- question: REQ-01 (add a name) and REQ-05 (see mailbox addresses) allow only a maintainer, but the PRD says reaching the set depends on the separate portal sign-in backlog row, while why-now says this is the first row. How is the maintainer role decided in this initiative?
- scenario: Dev Patel adds the initial set at launch. If sign-in is not built, nothing in the product can tell Dev from Meera Iyer, so "no other person can put a name into the set" cannot be checked. OPQ-01 (who the maintainers are) names people but not how the product knows them.
- example: "Only people on the maintainer list kept by [owner] can put a name into the set or see mailbox addresses; until portal sign-in ships, that list is the only way a person is recognised as a maintainer."
- recommendation: B — It keeps the first-row claim and the PDC-02 exposure intact; A delays everything and C breaks your exposure decision. The cost is one named owner for the list.
- kind: scope
- options:
  - A: This initiative waits for the sign-in row; maintainers are named people recognised after sign-in. Pros: Honest about the dependency; REQ-01 and REQ-05 testable. Cons: The "first row, everything depends on it" claim is false; delays start.
  - B: A fixed list of maintainers named by the company, kept outside Sabha, until sign-in ships. Pros: Lets this row go first. Cons: The list is a second source of who may act; needs a named owner.
  - C: Drop maintainer-only for now: any employee who reaches the set may add names and see addresses. Pros: No dependency. Cons: Contradicts PDC-02 (employees see names only) and the exposure you accepted.
- raiser: product-manager
- blocks: true
- answer: A — This initiative depends on the portal sign-in backlog row for recognising maintainers: only people the company names as maintainers (OPQ-01), recognised through their company Microsoft account, can put a name into the set or see mailbox addresses. The first-row claim is narrowed to 'every room feature depends on this set'; release of this initiative needs sign-in live. No separate maintainer list is created, because that would add a second source of who may act that no backlog row asks for.
- answered-by: policy
- round: 1
- applies-to: 1

## Q6 of 6 — Where are the per-room confirmations kept, and who sees them?

- question: Candidate 1 has the maintainer mark each room confirmed or not matching and shows each room's confirmed state weekly (requirement REQ-07, contract CTR-02), but declares as a kept data flow only the weekly counts and the names of rooms found not to match; where each room's confirmed mark is kept, who sees it, and for how long is not decided. What is decided?
- scenario: Dev Patel marks room "Orion" confirmed at launch and not matching in week 2. REQ-07 and CTR-02 show "whether confirmed" per room per week, so the product must keep that mark. The PRD's data flows (product decision PDC-03: name and mailbox link in the server store; product decision PDC-04: weekly counts and non-matching names in the log) do not name it, so the spec would guess its home, audience and retention, and whether the mark records which maintainer made it.
- example: "Each room's weekly confirmed or not-matching mark is kept in the product's log together with the weekly counts, visible to the maintainers only, kept through the 4-week window and then deleted; a mark carries the room and the week and no maintainer identity; basis not personal data."
- recommendation: A — It reuses the flow, audience and retention you already chose for the weekly counts and adds no personal data or store. B keeps more than the job needs, and C adds personal data for an audit nobody asked for.
- options:
  - A: Per-room marks are part of the PDC-04 log flow: kept in the log, visible to maintainers only, kept through the 4-week window then deleted, each mark carries room and week only, no maintainer identity.. Pros: No new store; same audience and retention already chosen; no personal data.. Cons: Marks are gone after the window, so only the PM notes keep the outcome..
  - B: Per-room marks are kept in the server store with the set (a new field on each room per week), visible to maintainers only, kept until the room is retired.. Pros: History per room survives the window; later rows can reuse it.. Cons: A second kind of data in the set store; longer retention than anything the job needs..
  - C: Marks also record which maintainer made each mark, kept with A's audience and retention.. Pros: Gives an audit trail when Dev and the Microsoft 365 administrator both confirm.. Cons: Adds personal data (a person per mark) and a basis the PRD does not now carry; nothing in the job needs it..
- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — Each room's weekly confirmed or not-matching mark is kept in the product's log together with the weekly counts, visible to the maintainers only, kept through the 4-week window and then deleted; a mark carries the room and the week and no maintainer identity; basis not personal data. Chosen because it reuses the flow, audience and retention already chosen for the weekly counts and adds no store or personal data; B keeps more than the job needs and C adds personal data for an audit nobody asked for.
- answered-by: policy
- round: 2
- applies-to: 1

## Q7 of 8 — Draft the rival, or promote without one?

- question: Candidate 1 is the only candidate and is handover yes; do you want a rival shape drafted as candidate 2, or go straight to the promote question?
- scenario: Candidate 1 passes every readiness check (R1 to R15, V1 to V6 and H1) with zero material FAILs and a clean lint, and every blocking question Q1 to Q6 is answered. A lone ready candidate is normally red-teamed with a rival shape for candidate 2 unless the PM skips. The shape was chosen at the outline among three named shapes (decision PDC-01: A Sabha keeps the set, B read-only Microsoft 365 room list, C no build), and the success measure was chosen at readiness (decision PDC-06: the maintainer Dev Patel confirms each room against the real room).
- example: "The red team was skipped: the shape was chosen at the outline from three named shapes (PDC-01), and success was chosen at readiness as the maintainer's room-by-room confirmation (PDC-06)."
- recommendation: B — The shape question was already asked and answered at the outline. A rival without per-room marks cannot show success failing, so it would only retest the measure the PM already decided.
- options:
  - A: Draft the rival as candidate 2 (a different shape doing the same job) and score both. Pros: A second shape is tested against the same checks. Cons: The shape question was already asked at the outline; a rival without per-room marks cannot show success failing, so it would test the measure already decided, not the shape.
  - B: Skip the rival and go to the promote question for candidate 1. Pros: Respects PDC-01 (shape chosen from three named shapes) and PDC-06 (measure chosen); saves a round. Cons: The one residual weakness, that success is a staff check and not an employee outcome, stays as chosen.
- raiser: product-manager
- blocks: true
- kind: red-team-skip
- answer: B — Skip the rival and go to the promote question for candidate 1. The shape question was asked at the outline with three shapes named (decision PDC-01), and the readiness answer on success (PDC-06) already chose the maintainer's room-by-room confirmation over simpler measures; a rival without per-room marks cannot show success failing, so it would not test the shape, only the measure already decided.
- answered-by: policy
- round: 3
- applies-to: 1

## Q8 of 8 — Which candidate do you promote?

- question: Which candidate do you promote to the live PRD, or neither?
- scenario: The red team was skipped (Q7), so the facts say promote. Candidate 1 is the only handover-yes candidate: zero material FAILs, zero Critical and a clean lint on R1 to R15, V1 to V6 and H1; Q1 to Q6 are answered and folded as decisions PDC-06 to PDC-11.
- example: "Candidate 1 is promoted: it passes R1 to R15, V1 to V6 and H1 with a clean lint, Q1 to Q6 are answered and folded, and the shape was chosen at the outline from three named shapes."
- recommendation: A — Candidate 1 passes all checks, all blocking questions are folded, and its one residual weakness was chosen knowingly at Q1. Nothing in the facts asks for another revision.
- options:
  - A: Promote candidate 1. Pros: Passes every check; every blocking question is answered and folded; shape chosen at the outline from three named shapes. Cons: Success is a staff check by the maintainer, not an employee outcome (chosen knowingly at Q1).
  - B: Neither, revise. Pros: Could change the success measure again. Cons: No failing row or open question asks for it; reopens a decision already made at Q1.
- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — Promote candidate 1. Reasons: (1) candidate 1 passes R1-R15, V1-V6 and H1 with a clean lint; (2) every blocking question, Q1-Q6, is answered and folded into the PRD; (3) the shape was chosen at the outline from three named shapes and the one residual weakness, that success is a staff check and not an employee outcome, was chosen knowingly at readiness question one.
- answered-by: policy
- round: 3
- applies-to: 1
