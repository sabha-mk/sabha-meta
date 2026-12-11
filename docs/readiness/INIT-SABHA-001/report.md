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

# Readiness report - INIT-SABHA-001

## impact

Round 4, one candidate (1). Cold re-score after the Q6 answer: zero material FAILs, zero Critical, lint clean, handover yes. Q1 to Q6 are answered; the PM skipped the red team (Q7) and chose to promote candidate 1 (Q8), both answered by policy. Recommended step: promote candidate 1. No code was read or mapped.

## grounding

Catalogue seams only: sabha-frontend (what employees and maintainers see), sabha-backend (the set, the weekly marks and counts), the company's Microsoft 365 (mailbox and schedule, outside the catalogue). Both services are live; nothing else cares.

## questions

Q1 to Q6 answered (answered-by policy) and folded. Q7 (red-team skip, kind red-team-skip): answer B, skip. Q8 (promote, kind promote): answer A, promote candidate 1. Observation, non-blocking: PDC-07 Why says "chosen at the outline".

## eval

### Candidate 1

| Row | Verdict | Evidence |
|---|---|---|
| R1 | PASS | job: "A person who schedules a meeting can pick a room by name and be sure the room's one calendar is what says whether it is free"; why-now "every room feature depends on a named set"; shapes A, B, C named |
| R2 | PASS | CAP-01..CAP-03 each carry REQs (REQ-01..REQ-09); every REQ cites a CAP |
| R3 | PASS | REQ-06: "if it has not loaded after 10 seconds ... they see a message that rooms cannot be shown right now"; every REQ names an evidence type |
| R4 | PASS | REQ-01: "if the company's mailbox list cannot be checked at that moment, the name is not added"; REQ-06 waiting bound "10 seconds"; REQ-08 "shown as incomplete with the room named" |
| R5 | PASS | actors: Meera Iyer, Arjun Shah, Dev Patel; left out: "Kavita Rao ... and every non-employee"; REQ-01 "a person who is not a recognised maintainer cannot put a name into the set" |
| R6 | PASS | CTR-03 "Before launch, put a name and its mailbox into the set or remove a name; mark a room confirmed or not matching for a week" (REQ-01, REQ-09, REQ-07 writes); CTR-04 the company's Microsoft 365 to sabha-backend "Say whether a room mailbox exists and which room it is", read only, with errors |
| R7 | PASS | nfr Security, Reliability, Performance, Observability, Privacy, Rollback, Operations specified; "Migration/compatibility: N/A - Sabha has no earlier room data to move" |
| R7a | PASS | nfr Security Untrusted input: "displayed as plain text and never interpreted"; mailbox address "accepted only if it matches an existing room mailbox" |
| R7b | PASS | data_flows log entry "weekly counts, each room's weekly confirmed or not-matching mark (room and week, no maintainer identity)" with audience "the maintainers", retention "through the 4-week window, then deleted", basis not-personal (PDC-11; nfr Observability) |
| R8 | PASS | ASM-01 evidence "none", default "The room is removed from the set before launch (REQ-09) or never added; the initiative pauses if no named room can be backed", confirm by "Dev Patel with the company's Microsoft 365 administrator, by the prd gate" |
| R9 | PASS | OPQ-01, OPQ-02, OPQ-03 each carry owner, blocking, required-by and default |
| R10 | PASS | non-goals: "Adding or removing a room after launch - the backlog row"; "Adjacent live PRD lines: none" |
| R11 | PASS | REQ-01..REQ-09 state conditions and observable results with no control, storage or route |
| R12 | PASS | negative paths, ASM-01, REQ-08 incomplete-week rule and the left-out actors go beyond the outline |
| R13 | PASS | seams: sabha-frontend REQ-04/REQ-06, sabha-backend REQ-01/REQ-07; both are in the catalogue |
| R14 | PASS | every CAP row lists JRN ids and JRN-01..JRN-03 are defined |
| R15 | PASS | success-measure: "Dev Patel ... confirms room by room, against the real room, that each name's mailbox is the room the name says ... This can fail"; counted by actor, "Threshold: 100% of named rooms confirmed", window "at launch and weekly for the first 4 weeks", lands in CTR-02 (nfr Observability: "read through CTR-02"). Residual risk: a staff check of the set the same actor built, not an employee outcome; the PM chose it at Q1 |
| V1 | PASS | REQ-01..REQ-09 are requirements, not designs |
| V2 | N/A | non-goals: "docs/prd/ holds no live PRD"; manifest adjacent: [] |
| V3 | PASS | REQ-01..REQ-09, negative-paths, nfr and success cells: no weak modal or unbounded term; REQ-06 bounds waiting at "10 seconds"; "right now" is bounded by the named message |
| V4 | PASS | PDC-04 "the counts' threshold is decided in PDC-06" and PDC-05 "replaced by PDC-06 for success and PDC-07 for kill" now agree with success-measure; REQ-01 "Before launch, a maintainer puts a room name into the set" agrees with CAP-01 and non-goals "Adding or removing a room after launch"; CTR-02/CTR-03 and nfr log retention agree |
| V5 | PASS | CTR-01..CTR-04 are all in the table; ids cited exist; "Stage: outline; question: ..." in the Source column is the structured source stage, not a Q-number citation. Observation (not a fail): PDC-07 Why says "the rule chosen at the outline" |
| V6 | N/A | no red team ran: the PM skipped it through Q7 |
| H1 | PASS | counted_by actor = success-measure counts Dev Patel's confirmation; exposures = REQ-04; data_flows server-store = PDC-03, log = PDC-11 and nfr Observability; untrusted_input = nfr Security; kills_shape ASM-01 = "the initiative pauses"; PDC-11 source Q6 is answered in questions.md |

Material FAILs: 0. Critical: 0. Should-fix: 0. Lint: clean. Handover: **yes**.

Recommendation, numbered:

1. Candidate 1 has blocking question Q6 (data-flow, PDC-11) with an empty answer, so the next run asks it in chat.
2. Candidate 1 has zero material FAILs and zero Critical and a clean lint, so it is handover yes; the red team and promote question wait until Q6 is answered.

No red team and no promote question this run: the facts say answer-questions first, then red team.

## manifest

```json
{
  "id": "INIT-SABHA-001",
  "round": 4,
  "history": [
    {
      "round": 1,
      "action": "answer-questions",
      "failed": [
        "R4",
        "R15",
        "V3",
        "V4",
        "V5"
      ],
      "choice": "Q1-Q5 answered by policy and folded into candidate 1"
    },
    {
      "round": 2,
      "action": "answer-questions",
      "failed": [
        "R6",
        "R7b",
        "V4",
        "V5"
      ],
      "choice": "Q6 raised; candidate 1 revised with CTR-03, CTR-04, PDC-06..PDC-11"
    },
    {
      "round": 3,
      "action": "answer-questions",
      "failed": [],
      "choice": "Q6 open at round 3; answered by policy (A, folded as PDC-11)"
    }
  ],
  "escalation": null,
  "read": [
    "docs/prd/INIT-SABHA-001/1.md",
    "docs/readiness/INIT-SABHA-001/report.md",
    "docs/readiness/INIT-SABHA-001/questions.md",
    "config/service-catalog-sabha-mk.yaml",
    "prayog-skills/references/question-message.md"
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
      "rows": {
        "R1": {
          "verdict": "PASS",
          "quote": "job: \"A person who schedules a meeting can pick a room by name and be sure the room's one calendar is what says whether it is free\"; why-now \"every room feature depends on a named set\"; shapes A, B, C named"
        },
        "R2": {
          "verdict": "PASS",
          "quote": "CAP-01..CAP-03 each carry REQs (REQ-01..REQ-09); every REQ cites a CAP"
        },
        "R3": {
          "verdict": "PASS",
          "quote": "REQ-06: \"if it has not loaded after 10 seconds ... they see a message that rooms cannot be shown right now\"; every REQ names an evidence type"
        },
        "R4": {
          "verdict": "PASS",
          "quote": "REQ-01: \"if the company's mailbox list cannot be checked at that moment, the name is not added\"; REQ-06 waiting bound \"10 seconds\"; REQ-08 \"shown as incomplete with the room named\""
        },
        "R5": {
          "verdict": "PASS",
          "quote": "actors: Meera Iyer, Arjun Shah, Dev Patel; left out: \"Kavita Rao ... and every non-employee\"; REQ-01 \"a person who is not a recognised maintainer cannot put a name into the set\""
        },
        "R6": {
          "verdict": "PASS",
          "quote": "CTR-03 \"Before launch, put a name and its mailbox into the set or remove a name; mark a room confirmed or not matching for a week\" (REQ-01, REQ-09, REQ-07 writes); CTR-04 the company's Microsoft 365 to sabha-backend \"Say whether a room mailbox exists and which room it is\", read only, with errors"
        },
        "R7": {
          "verdict": "PASS",
          "material": false,
          "quote": "nfr Security, Reliability, Performance, Observability, Privacy, Rollback, Operations specified; \"Migration/compatibility: N/A - Sabha has no earlier room data to move\""
        },
        "R7a": {
          "verdict": "PASS",
          "quote": "nfr Security Untrusted input: \"displayed as plain text and never interpreted\"; mailbox address \"accepted only if it matches an existing room mailbox\""
        },
        "R7b": {
          "verdict": "PASS",
          "quote": "data_flows log entry \"weekly counts, each room's weekly confirmed or not-matching mark (room and week, no maintainer identity)\" with audience \"the maintainers\", retention \"through the 4-week window, then deleted\", basis not-personal (PDC-11; nfr Observability)"
        },
        "R8": {
          "verdict": "PASS",
          "quote": "ASM-01 evidence \"none\", default \"The room is removed from the set before launch (REQ-09) or never added; the initiative pauses if no named room can be backed\", confirm by \"Dev Patel with the company's Microsoft 365 administrator, by the prd gate\""
        },
        "R9": {
          "verdict": "PASS",
          "quote": "OPQ-01, OPQ-02, OPQ-03 each carry owner, blocking, required-by and default"
        },
        "R10": {
          "verdict": "PASS",
          "quote": "non-goals: \"Adding or removing a room after launch - the backlog row\"; \"Adjacent live PRD lines: none\""
        },
        "R11": {
          "verdict": "PASS",
          "quote": "REQ-01..REQ-09 state conditions and observable results with no control, storage or route"
        },
        "R12": {
          "verdict": "PASS",
          "quote": "negative paths, ASM-01, REQ-08 incomplete-week rule and the left-out actors go beyond the outline"
        },
        "R13": {
          "verdict": "PASS",
          "quote": "seams: sabha-frontend REQ-04/REQ-06, sabha-backend REQ-01/REQ-07; both are in the catalogue"
        },
        "R14": {
          "verdict": "PASS",
          "quote": "every CAP row lists JRN ids and JRN-01..JRN-03 are defined"
        },
        "R15": {
          "verdict": "PASS",
          "quote": "success-measure: \"Dev Patel ... confirms room by room, against the real room, that each name's mailbox is the room the name says ... This can fail\"; counted by actor, \"Threshold: 100% of named rooms confirmed\", window \"at launch and weekly for the first 4 weeks\", lands in CTR-02 (nfr Observability: \"read through CTR-02\"). Residual risk: a staff check of the set the same actor built, not an employee outcome; the PM chose it at Q1"
        },
        "V1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-01..REQ-09 are requirements, not designs"
        },
        "V2": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "non-goals: \"docs/prd/ holds no live PRD\"; manifest adjacent: []"
        },
        "V3": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "REQ-01..REQ-09, negative-paths, nfr and success cells: no weak modal or unbounded term; REQ-06 bounds waiting at \"10 seconds\"; \"right now\" is bounded by the named message"
        },
        "V4": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "PDC-04 \"the counts' threshold is decided in PDC-06\" and PDC-05 \"replaced by PDC-06 for success and PDC-07 for kill\" now agree with success-measure; REQ-01 \"Before launch, a maintainer puts a room name into the set\" agrees with CAP-01 and non-goals \"Adding or removing a room after launch\"; CTR-02/CTR-03 and nfr log retention agree"
        },
        "V5": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "CTR-01..CTR-04 are all in the table; ids cited exist; \"Stage: outline; question: ...\" in the Source column is the structured source stage, not a Q-number citation. Observation (not a fail): PDC-07 Why says \"the rule chosen at the outline\""
        },
        "V6": {
          "verdict": "N/A",
          "severity": "none",
          "quote": "no red team ran: the PM skipped it through Q7 (red_team.verdict SKIP); nothing to compare"
        },
        "H1": {
          "verdict": "PASS",
          "severity": "none",
          "quote": "counted_by actor = success-measure counts Dev Patel's confirmation; exposures = REQ-04; data_flows server-store = PDC-03, log = PDC-11 and nfr Observability; untrusted_input = nfr Security; kills_shape ASM-01 = \"the initiative pauses\"; PDC-11 source Q6 is answered in questions.md (answer A)"
        }
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {
          "what": "the names of the rooms in the set",
          "holds": true,
          "prose_id": "REQ-04",
          "quote": "REQ-04: the employee sees the room names, each once, and no mailbox address"
        }
      ],
      "data_checks": [
        {
          "data": "room name and the link to its one room mailbox",
          "to": "server-store",
          "holds": true,
          "prose_id": "PDC-03",
          "quote": "PDC-03: Store name and mailbox link and nothing else about the room; nfr Privacy: kept in a server store until the room is retired"
        },
        {
          "data": "weekly counts, each room's weekly confirmed or not-matching mark (room and week, no maintainer identity) and the names of rooms found not to match",
          "to": "log",
          "holds": true,
          "prose_id": "PDC-11",
          "quote": "nfr Observability: \"visible to the maintainers only, kept through the 4-week window and then deleted ... basis not personal data\"; PDC-11 A: no maintainer identity"
        }
      ],
      "input_checks": [
        {
          "input": "a room name typed by a maintainer",
          "holds": true,
          "prose_id": "REQ-04",
          "quote": "nfr Security: displayed as plain text and never interpreted; REQ-04 shows the name to every employee"
        },
        {
          "input": "a mailbox address typed by a maintainer",
          "holds": true,
          "prose_id": "REQ-01",
          "quote": "REQ-01: the name appears only if exactly one existing room mailbox backs it; nfr Security: accepted only if it matches an existing room mailbox"
        }
      ],
      "pending_decisions": []
    }
  ],
  "red_team": {
    "verdict": "SKIP"
  },
  "recommend": {
    "action": "promote",
    "n": 1,
    "reasons": [
      {
        "id": "1",
        "text": "candidate 1 passes R1-R15, V1-V6 and H1 with zero material FAILs, zero Critical and a clean lint, so it is handover yes"
      },
      {
        "id": "2",
        "text": "candidate 1 has every blocking question Q1-Q6 answered and folded (PDC-06 to PDC-11)"
      },
      {
        "id": "3",
        "text": "candidate 1's shape was chosen at the outline from three named shapes (PDC-01); the red team was skipped by the PM at Q7, and its residual weakness, success as a staff check, was chosen at Q1"
      }
    ]
  },
  "promote_decision": {
    "q": "Q8",
    "chosen_n": 1,
    "why": "A \u2014 Promote candidate 1. Reasons: (1) candidate 1 passes R1-R15, V1-V6 and H1 with a clean lint; (2) every blocking question, Q1-Q6, is answered and folded into the PRD; (3) the shape was chosen at the outline from three named shapes and the one residual weakness, that success is a staff check and not an employee outcome, was chosen knowingly at readiness question one.",
    "answers": []
  },
  "red_team_skip": {
    "q": "Q7",
    "why": "B \u2014 Skip the rival and go to the promote question for candidate 1. The shape question was asked at the outline with three shapes named (decision PDC-01), and the readiness answer on success (PDC-06) already chose the maintainer's room-by-room confirmation over simpler measures; a rival without per-room marks cannot show success failing, so it would not test the shape, only the measure already decided."
  },
  "handoff": {
    "stage": "run-readiness",
    "outcome": "pass",
    "next": "write-prd"
  }
}
```
