---
contract-version: 3
skill: write-prd
skill-version: 3.0.0-rc.8
kind: initiative
repo: sabha-mk/sabha-meta
role: product-manager
lane: pm
act: author
actor: kmanoj845
actor-type: human
model: n/a
id: INIT-SABHA-001
supersedes: null
---

# INIT-SABHA-001 — Named set of rooms, each backed by one Exchange room mailbox

## summary

- **Job:** a person picks a room by name and can rely on that room's one calendar to say whether it is free.
- **Chosen shape:** Sabha keeps the named set of rooms; each name points to exactly one Exchange room mailbox, and the mailbox is the only schedule (decision PDC-01). Rivals not chosen: a read-only Microsoft 365 room list, and no build.
- **Employees see room names only;** mailbox addresses are visible only to the people who maintain the set.
- **Success:** the maintainer confirms, room by room against the real room, that each name's mailbox is the room the name says; 100% of named rooms confirmed at launch and weekly for 4 weeks. **Kill:** more than 2 room-weeks in the first 4 weeks where a name and its mailbox are found not to match the real room, or a named room that cannot be backed by exactly one mailbox at the PRD gate and is not fixed or dropped.
- **Depends on** the portal sign-in backlog row: only people the company names as maintainers, recognised through their company Microsoft account, can change the set or see mailbox addresses.
- **Adjacent PRD lines changed:** none; `docs/prd/` holds no live PRD.
- **Supersedes:** none.
- **Assumption confirmed:** every named room has exactly one Exchange room mailbox (ASM-01); the PM checked with the IT admin team on 2026-12-11.

## intent

Today the name a person picks for a room is not tied to one calendar, so the pick is a guess and the room is found taken at the door. After this initiative the set of named rooms exists in one place, every name is backed by exactly one room mailbox, and that mailbox is the only schedule. Every later backlog row (availability, booking, the Outlook and Teams picker, the passcode) builds on this set.

## job

A person who schedules a meeting can pick a room by name and be sure the room's one calendar is what says whether it is free. Shapes considered: (A) Sabha keeps the named set and each name points to exactly one Exchange room mailbox, the mailbox being the only schedule — chosen; (B) the set is a Microsoft 365 room list that Sabha only reads — not chosen because changing the set would need Microsoft administrator rights and add or retire would become a Microsoft admin task rather than part of this product; (C) no build, people keep typing a room into the location field backed by a shared sheet — not chosen because it is the guess-and-collide problem itself.

## why-now

No external trigger. This is the first backlog row and every room feature depends on a named set whose schedule is the mailbox. Release of this initiative needs the portal sign-in backlog row live, because only maintainers recognised through their company Microsoft account may change the set. If nothing ships, harm is high to Meera Iyer and Arjun Shah, who keep guessing and double-booking, and no later feature can start.

## success-measure

Outcome for the actor: Dev Patel, who maintains the set, confirms room by room, against the real room, that each name's mailbox is the room the name says. This can fail: the rule in REQ-01 proves a mailbox exists and is not shared, not that it is the right room. Counted: named rooms the maintainer confirms, and named rooms not confirmed or found not to match. Threshold: 100% of named rooms confirmed. Window: at launch and weekly for the first 4 weeks. Lands in: the maintainer's weekly view of room confirmations and counts (CTR-02), which the maintainer records in the PM notes.

**Kill:** the initiative fails if, in the first 4 weeks after launch, a name and its mailbox are found not to match the real room in more than 2 room-weeks, or if a named room cannot be backed by exactly one mailbox at the PRD gate and is not fixed or dropped (ASM-01).

## actors

- **Meera Iyer** picks a room by name while scheduling a meeting.
- **Arjun Shah** reads the set of room names to see which rooms exist.
- **Dev Patel** (the person who maintains the set, with the company's Microsoft 365 administrator) establishes the initial set, removes any wrongly added name before launch, and confirms each room's mailbox against the real room. Changing the set after launch is a separate backlog row.
- Left out by this initiative: Kavita Rao (sees the passcode on the TV; she does not act on the set) and every non-employee (employees only).

## capabilities

| CAP | Capability | Journeys |
|---|---|---|
| CAP-01 | A named set of rooms in which every name is backed by exactly one room mailbox and the mailbox is the only schedule; before launch a maintainer can add and remove names | JRN-01, JRN-03 |
| CAP-02 | Employees see room names only; mailbox addresses are visible only to the people who maintain the set | JRN-01, JRN-02, JRN-03 |
| CAP-03 | Weekly confirmation by the maintainer that each name's mailbox is the room the name says | JRN-03 |

## requirements

| REQ | CAP | Condition / event | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01 | Before launch, a maintainer puts a room name into the set | The name appears only if exactly one existing room mailbox backs it; a name with no mailbox, a mailbox already backing another name, or a name already in the set is refused with the message that applies — "No room mailbox exists for this name", "This mailbox already backs <room name>", or "This name is already in the set"; if the company's mailbox list cannot be checked at that moment, the name is not added and the maintainer sees "The mailbox could not be checked right now. Try again later", a different message from "No room mailbox exists for this name"; a person who is not a recognised maintainer cannot put a name into the set | unit |
| REQ-02 | CAP-01 | A room's schedule is needed anywhere in the product | It is taken only from that room's mailbox; the set holds no booking or availability of its own | inspection |
| REQ-03 | CAP-01 | A person tries to pick a name that is not in the set | It cannot be picked; only names in the set are offered | live |
| REQ-04 | CAP-02 | An employee opens a place where rooms are picked | The employee sees the room names, each once, and no mailbox address; with no rooms in the set they see a message that no rooms are set up yet | live |
| REQ-05 | CAP-02 | A person who is not a maintainer looks for a room's mailbox address | It is not shown to them anywhere; a maintainer sees it | live |
| REQ-06 | CAP-02 | The set cannot be read in full, or is still loading | While loading the employee sees a loading state; if it has not loaded after 10 seconds, or cannot be read in full, they see a message that rooms cannot be shown right now, never a partial or empty list | live |
| REQ-07 | CAP-03 | The launch day and each week for the first 4 weeks | The maintainer is shown each named room with its mailbox and the counts of rooms confirmed and not confirmed or found not to match, can mark a room confirmed after checking it against the real room, and records the week's result; the counts and the names of rooms found not to match hold no personal data | inspection |
| REQ-08 | CAP-03 | A week's check cannot run, or a room cannot be checked | The week is shown as incomplete with the room named, never as 100% | unit |
| REQ-09 | CAP-01 | Before launch, a maintainer removes a name from the set | The name is no longer offered and can no longer be picked; removing a name after launch is the separate backlog row "Add a room to the set or retire one" | unit |

## journeys

| JRN | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. Meera starts scheduling a meeting. 2. She is offered the room names in the set. 3. She picks one by name. | CAP-01, CAP-02 |
| JRN-02 | 1. Arjun opens the place where rooms are listed. 2. He sees which named rooms exist, with no mailbox addresses. | CAP-02 |
| JRN-03 | 1. Before launch, Dev Patel adds a room name and its mailbox to the set. 2. The product accepts it, or refuses it with the message that applies (REQ-01). 3. Dev sees the room's name and its mailbox address in the set. 4. If a name was added wrongly, Dev removes it (REQ-09). 5. At launch and each week for 4 weeks, Dev opens the weekly view and sees each room with its mailbox and the counts of rooms confirmed and not confirmed. 6. Dev checks each room against the real room and marks it confirmed, or marks it not matching. 7. Dev sees the updated counts, and the week shown as incomplete if any room could not be checked (REQ-08). 8. Dev records the week's result in the PM notes. | CAP-01, CAP-02, CAP-03 |

## negative-paths

| REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|
| REQ-01 | Error, repeat, partial, unauthorized: a name has no mailbox, shares one, is already in the set, or is added by someone who is not a recognised maintainer | The name is refused with a message that says which applies | A ghost or doubled room is how people book the wrong room |
| REQ-01 | Unavailable: the company's mailbox list cannot be checked when a name is added | The name is not added; the maintainer sees that the mailbox could not be checked right now, not the "no mailbox" message | An outage read as "no mailbox" sends the maintainer to fix the wrong thing |
| REQ-04 | Empty: the set has no rooms | A message that no rooms are set up yet | A blank list reads as a broken product |
| REQ-05 | Unauthorized: a non-maintainer asks for an address | The address is not shown | Employees need names only; addresses are the smaller exposure |
| REQ-06 | Unavailable, partial: the set cannot be read in full | The message that rooms cannot be shown right now, never a partial list | A partial list sends people to the wrong rooms |
| REQ-06 | Waiting: the set is loading | A loading state, becoming the message above after 10 seconds | A blank screen cannot be told from a failure |
| REQ-08 | Error, unavailable, partial: a weekly check or a room cannot be checked | The week shows as incomplete with the room named | A missed check read as 100% would hide the problem the measure exists to catch |

## contracts

| CTR | Provider | Consumer | Logical operation | Field meaning | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | sabha-backend | sabha-frontend | List the named rooms | Each room's name | Every name is in the set, appears once, is backed by exactly one mailbox, and carries no mailbox address, schedule or availability | The set cannot be read in full: the consumer shows the message in REQ-06 |
| CTR-02 | sabha-backend | sabha-frontend | Show the maintainer each room's confirmation and the weekly counts | Each room's name, its mailbox, whether confirmed, and the counts of confirmed and not confirmed or mismatching rooms per week | Visible to maintainers only; counts only, no personal data; an unchecked week is marked incomplete | The weekly view cannot be read: the maintainer sees that it cannot be shown right now |
| CTR-03 | sabha-frontend | sabha-backend | Before launch, put a name and its mailbox into the set or remove a name; mark a room confirmed or not matching for a week | The room name, its mailbox, the week and the mark | Only a recognised maintainer may do this; a name is accepted only under the rules of REQ-01; a mark carries the room and the week and no maintainer identity | Refused: no mailbox, mailbox already used, name already in the set, not a recognised maintainer, or the mailbox could not be checked right now (each its own message) |
| CTR-04 | the company's Microsoft 365 | sabha-backend | Say whether a room mailbox exists and which room it is | The room mailbox address and its existence | Read only; the product never writes to a mailbox in this initiative | Cannot be reached: the name is not added and the maintainer is told the mailbox could not be checked right now (REQ-01) |

The room mailboxes belong to the company's own Microsoft 365; this initiative reads them only to confirm a mailbox exists (CTR-04) and never to hold a schedule.

## nfr

- **Security:** only a maintainer can put a name into the set or see mailbox addresses (REQ-01, REQ-05); a maintainer is a person the company names (OPQ-01), recognised through their company Microsoft account, which depends on the separate portal sign-in backlog row; no separate list of maintainers is kept. **Untrusted input:** a room name typed by a maintainer is shown to every employee, so it is displayed as plain text and never interpreted; a mailbox address typed by a maintainer is accepted only if it matches an existing room mailbox of the company.
- **Reliability:** the set is shown whole or not at all (REQ-06); a mailbox that cannot be reached does not change the set.
- **Performance:** room names appear within 5 seconds of an employee opening a place where rooms are picked; if they have not appeared after 10 seconds it becomes the message in REQ-06.
- **Observability:** the weekly counts of rooms confirmed and not confirmed, and the names of rooms found not to match, are kept in the product's log and read through CTR-02 (REQ-07). **Data flow:** these counts, each room's weekly confirmed or not-matching mark (the room and the week, no maintainer identity) and the names of rooms found not to match go to a log, visible to the maintainers only, kept through the 4-week window and then deleted (open question OPQ-03), basis not personal data.
- **Privacy:** the set holds room names and mailbox links, not personal data. **Data flow:** the room name and the link to its one mailbox are kept in a server store; names are visible to every employee, mailbox addresses only to the maintainers; kept until the room is retired from the set; basis not personal data.
- **Migration/compatibility:** N/A — Sabha has no earlier room data to move; the initial set is established fresh by the maintainer.
- **Rollback:** before launch, removing names (REQ-09) down to none leaves employees at the message in REQ-04; after launch, removing a name is the later add-or-retire backlog row; no schedule is lost either way, because the mailbox is the only schedule.
- **Operations:** the maintainers are the people who establish the set and record the weekly result; who they are is OPQ-01.

## constraints

- Employees of the company only.
- Every name is backed by exactly one room mailbox, and no mailbox backs two names.
- The set carries no booking, availability or schedule data.
- Room mailboxes belong to the company's own Microsoft 365.
- Maintainers are recognised through the company Microsoft account; release needs the portal sign-in backlog row live.

## non-goals

- Availability per room, shown on the portal and respected by the mailbox — a separate backlog row.
- Portal sign-in with the company Microsoft account — a separate backlog row; this PRD depends on it to recognise maintainers and does not build it.
- Selecting the room in the Outlook or Teams app, invites and Teams links, and two-way sync with overlap decline — separate backlog rows.
- The passcode, projection and anyone-in-the-room entry — separate backlog rows.
- Adding or removing a room after launch — the backlog row "Add a room to the set or retire one".
- Phone layout, door panel and no-show release, check-in, and a custom Outlook add-in or Teams app — future or later rows.
- Adjacent live PRD lines: none; `docs/prd/` holds no live PRD, so no line is reversed, amended or replaced.

## assumptions

| ASM | Assumption | Evidence | Dependent REQs | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | Every named room already has exactly one Exchange room mailbox | none — a checkable fact nobody has checked | REQ-01, REQ-02 | The room is removed from the set before launch (REQ-09) or never added; the initiative pauses if no named room can be backed | Dev Patel with the company's Microsoft 365 administrator, by the prd gate | confirmed — the PM checked with the IT admin team on 2026-12-11 that every named room has exactly one Exchange room mailbox |

## decisions

| PDC | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Shape: where the named set lives | A Sabha keeps the set; B read-only Microsoft 365 room list; C no build | A | The backlog treats add and retire as a Sabha feature, which only works if Sabha owns the set; keeping schedule data out of the set removes the drift risk | Stage: outline; question: "Where does the named set of rooms live?" |
| PDC-02 | Exposure: room names shown to every employee who opens a picker | Names only with addresses to maintainers; names and addresses to everyone; show only after each name is confirmed live | Names only; addresses to maintainers | Employees need names only; keeping addresses to maintainers is the smaller exposure at no cost to the job | Stage: outline; question: "Who sees the set, and what does the product keep?" |
| PDC-03 | Data flow: room name and its mailbox link kept in a server store | Same three options as PDC-02 | Store name and mailbox link and nothing else about the room | Least data that does the job | Stage: outline; question: "Who sees the set, and what does the product keep?" |
| PDC-04 | Data flow: weekly counts, each room's weekly mark and the names of rooms found not to match, kept in a log | Counts in the product's server log; the counts' threshold is decided in PDC-06 | Kept in the log, maintainers only, through the 4-week window | Reuses one log and one audience for everything the weekly check produces | Stage: outline; question: "What counts as success, and what kills it?" |
| PDC-05 | Success and kill thresholds first chosen (a 100% / 0 names count of rooms with one mailbox); replaced by PDC-06 for success and PDC-07 for kill | A 100% with 0 names, B 90%, C bookings without double booking | A, taken as the PM's use-your-number instruction | The existence count cannot fail; see PDC-06 | Stage: outline; question: "What counts as success, and what kills it?" |
| PDC-06 | Success measures that a mailbox is the right room, not only that it exists | A keep the existence count; B count employee picks; C count employee-reported mismatches; own words: the maintainer confirms each name against the real room | The maintainer's confirmation against the real room | The existence check cannot fail; counting picks is also true by construction; reports need a path no PRD defines | Stage: readiness; question: "What outcome for people does success measure?" |
| PDC-07 | The weekly-mismatch kill rule is kept | A restore; B drop; C any mismatch fails | A, with mismatch meaning a name not matching the real room | It is the rule chosen at the outline and gives a stop rule after launch | Stage: readiness; question: "Is the kill criterion kept in the PRD?" |
| PDC-08 | Before launch a maintainer can remove a name | A add the requirement; B keep removal out; C pull add and retire in | A | It makes the ASM-01 default and the rollback true at the smallest size | Stage: readiness; question: "Can the maintainer take a name out of the set in this initiative?" |
| PDC-09 | An unchecked mailbox is not added and says so | A refuse with its own message; B hold as pending; C treat as no mailbox | A | Keeps the set free of unchecked names without a pending state | Stage: readiness; question: "What happens when the mailbox check cannot run while adding a name?" |
| PDC-10 | Maintainers are recognised through the portal sign-in row | A depend on sign-in; B a separate maintainer list; C any employee may change the set | A | The dependency is real and a separate list would be a second source of who may act that no backlog row asks for | Stage: readiness; question: "How is a maintainer recognised before portal sign-in exists?" |
| PDC-11 | Per-room weekly marks are kept in the log with the weekly counts | A in the log, maintainers only, through the window, no maintainer identity; B in the server store with the set; C also record which maintainer | A | Reuses the flow, audience and retention already chosen and adds no personal data or store | Stage: readiness; question: "Where are the per-room confirmations kept, and who sees them?" |
| PDC-12 | Red team: draft a rival shape, or promote without one | A draft candidate 2 without per-room marks; B skip the rival | B, skip | The shape was chosen at the outline from three named shapes (PDC-01) and PDC-06 chose the confirmation measure; a rival without per-room marks cannot show success failing, so it would not test the shape | Stage: readiness; question: "Draft the rival, or promote without one?" |
| PDC-13 | Promote candidate 1 | A promote candidate 1; B neither, revise | A | Candidate 1 passes every readiness row with a clean lint, every blocking question is answered and folded, and the residual weakness (success is a staff check, not an employee outcome) was chosen knowingly at PDC-06 | Stage: promote; question: "Which candidate do you promote?" |

The average is 3 requirements per capability (9 over 3), so no size reason is needed.

**Challenge:**

| Check | Verdict | Evidence |
|---|---|---|
| C1 | settled | One job; add or retire is a separate backlog row |
| C2 | settled | No external trigger; every other row depends on this one |
| C3 | asked | Three shapes named; the PM chose A |
| C4 | asked | One exposure and two data flows declared and accepted |
| C5 | settled | No live PRD in `docs/prd/`; nothing adjacent is touched |
| C6 | asked | Kill threshold given; the checkable fact is ASM-01 |
| C7 | asked | Success threshold given; counting needs the log data flow |

## seams

| Actor | Repo | Owns |
|---|---|---|
| Meera Iyer, Arjun Shah | sabha-frontend | What they see: the room names (REQ-04, REQ-06) |
| Dev Patel (maintainer) | sabha-backend | The set and the weekly counts (REQ-01, REQ-07) |
| Each room | the company's Microsoft 365 | The room's mailbox and its only schedule (REQ-02) |

## open-questions

| OPQ | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|
| OPQ-01 | Who are the people the company names as maintainers of the set? | PM | no | spec | Dev Patel and the company's Microsoft 365 administrator |
| OPQ-02 | Which named rooms are in the initial set? | Dev Patel | no | release | Launch with the rooms for which a mailbox is confirmed under ASM-01 |
| OPQ-03 | How long are the weekly counts kept after the 4-week window? | PM | no | spec | Deleted when the window ends |

## manifest

```json
{
  "id": "INIT-SABHA-001",
  "candidate": null,
  "supersedes": null,
  "read": [
    "docs/outline/INIT-SABHA-001.md",
    "docs/readiness/INIT-SABHA-001/report.md",
    "docs/readiness/INIT-SABHA-001/questions.md",
    "config/service-catalog-sabha-mk.yaml"
  ],
  "outline_questions": [
    "Q1",
    "Q2",
    "Q3"
  ],
  "ids": {
    "caps": [
      {
        "id": "CAP-01",
        "journeys": [
          "JRN-01",
          "JRN-03"
        ]
      },
      {
        "id": "CAP-02",
        "journeys": [
          "JRN-01",
          "JRN-02",
          "JRN-03"
        ]
      },
      {
        "id": "CAP-03",
        "journeys": [
          "JRN-03"
        ]
      }
    ],
    "reqs": [
      {
        "id": "REQ-01",
        "cap": "CAP-01",
        "evidence": "unit",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-02",
        "cap": "CAP-01",
        "evidence": "inspection",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-03",
        "cap": "CAP-01",
        "evidence": "live",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-04",
        "cap": "CAP-02",
        "evidence": "live",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-05",
        "cap": "CAP-02",
        "evidence": "live",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-06",
        "cap": "CAP-02",
        "evidence": "live",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-07",
        "cap": "CAP-03",
        "evidence": "inspection",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-08",
        "cap": "CAP-03",
        "evidence": "unit",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-09",
        "cap": "CAP-01",
        "evidence": "unit",
        "journeys": [
          "JRN-03"
        ]
      }
    ],
    "journeys": [
      "JRN-01",
      "JRN-02",
      "JRN-03"
    ],
    "contracts": [
      {
        "id": "CTR-01",
        "provider": "sabha-backend",
        "consumer": "sabha-frontend"
      },
      {
        "id": "CTR-02",
        "provider": "sabha-backend",
        "consumer": "sabha-frontend"
      },
      {
        "id": "CTR-03",
        "provider": "sabha-frontend",
        "consumer": "sabha-backend"
      },
      {
        "id": "CTR-04",
        "provider": "the company's Microsoft 365",
        "consumer": "sabha-backend"
      }
    ],
    "open_questions": [
      {
        "id": "OPQ-01",
        "owner": "PM",
        "blocking": false,
        "required_by": "spec",
        "default": "Dev Patel and the company's Microsoft 365 administrator"
      },
      {
        "id": "OPQ-02",
        "owner": "Dev Patel",
        "blocking": false,
        "required_by": "release",
        "default": "Launch with the rooms for which a mailbox is confirmed under ASM-01"
      },
      {
        "id": "OPQ-03",
        "owner": "PM",
        "blocking": false,
        "required_by": "spec",
        "default": "Deleted when the 4-week window ends"
      }
    ]
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-01",
      "empty": "n/a: the set is established before launch; an empty set is shown to employees by REQ-04",
      "unavailable": "REQ-01",
      "waiting": "n/a: nothing waits when a name is put into the set",
      "repeat": "REQ-01",
      "unauthorized": "REQ-01",
      "partial": "REQ-01"
    },
    "CAP-02": {
      "error": "REQ-06",
      "empty": "REQ-04",
      "unavailable": "REQ-06",
      "waiting": {
        "req": "REQ-06",
        "bound": "10 seconds"
      },
      "repeat": "n/a: reading the names repeatedly has no effect",
      "unauthorized": "REQ-05",
      "partial": "REQ-06"
    },
    "CAP-03": {
      "error": "REQ-08",
      "empty": "n/a: an empty set is reported as 0 of 0 by REQ-07",
      "unavailable": "REQ-08",
      "waiting": "n/a: nobody waits on the weekly check",
      "repeat": "n/a: each week's count is its own record",
      "unauthorized": "n/a: counts are visible to the maintainers only, declared in the data flow",
      "partial": "REQ-08"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "named rooms the maintainer confirms match the real room, and named rooms not confirmed or found not to match",
    "threshold": "100% of named rooms confirmed",
    "window": "at launch and weekly for the first 4 weeks",
    "lands_in": "CTR-02"
  },
  "data_flows": [
    {
      "data": "room name and the link to its one room mailbox",
      "from": "the maintainer",
      "to": "server-store",
      "who_can_see": "names: every employee; mailbox addresses: the maintainers",
      "retention": "until the room is retired from the set",
      "basis": "not-personal",
      "decision": "PDC-03"
    },
    {
      "data": "weekly counts, each room's weekly confirmed or not-matching mark (room and week, no maintainer identity) and the names of rooms found not to match",
      "from": "the maintainer's confirmations",
      "to": "log",
      "who_can_see": "the maintainers",
      "retention": "through the 4-week window, then deleted",
      "basis": "not-personal",
      "decision": "PDC-11"
    }
  ],
  "untrusted_input": [
    {
      "input": "a room name typed by a maintainer",
      "used_where": "stored and shown to every employee",
      "handling": "escaped",
      "decision": "PDC-03"
    },
    {
      "input": "a mailbox address typed by a maintainer",
      "used_where": "stored and checked against the company's room mailboxes",
      "handling": "validated",
      "decision": "PDC-03"
    }
  ],
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "specified",
      "observability": "specified",
      "privacy": "specified",
      "migration": "n/a",
      "rollback": "specified",
      "operations": "specified"
    }
  },
  "adjacent": [],
  "exposures": [
    {
      "what": "the names of the rooms in the set",
      "who": "every employee who opens a place where rooms are picked",
      "decision": "PDC-02"
    }
  ],
  "assumptions": [
    {
      "id": "ASM-01",
      "evidence": "none",
      "kills_shape": true,
      "confirm_by": {
        "who": "Dev Patel with the company's Microsoft 365 administrator",
        "stage": "prd-gate"
      },
      "status": "confirmed",
      "status_note": "The PM checked with the IT admin team on 2026-12-11 that every named room has exactly one Exchange room mailbox."
    }
  ],
  "decisions": [
    {
      "id": "PDC-01",
      "kind": "shape",
      "source_stage": "outline",
      "q": "Q1"
    },
    {
      "id": "PDC-02",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q2"
    },
    {
      "id": "PDC-03",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q2"
    },
    {
      "id": "PDC-04",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q3"
    },
    {
      "id": "PDC-05",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q3",
      "replaced_by": "PDC-06"
    },
    {
      "id": "PDC-06",
      "kind": "success",
      "source_stage": "readiness",
      "q": "Q1"
    },
    {
      "id": "PDC-07",
      "kind": "success",
      "source_stage": "readiness",
      "q": "Q2"
    },
    {
      "id": "PDC-08",
      "kind": "scope",
      "source_stage": "readiness",
      "q": "Q3"
    },
    {
      "id": "PDC-09",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q4"
    },
    {
      "id": "PDC-10",
      "kind": "scope",
      "source_stage": "readiness",
      "q": "Q5"
    },
    {
      "id": "PDC-11",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q6"
    },
    {
      "id": "PDC-12",
      "kind": "red-team-skip",
      "source_stage": "readiness",
      "q": "Q7"
    },
    {
      "id": "PDC-13",
      "kind": "promote",
      "source_stage": "promote"
    }
  ],
  "challenge": {
    "C1": "settled",
    "C2": "settled",
    "C3": "asked",
    "C4": "asked",
    "C5": "settled",
    "C6": "asked",
    "C7": "asked"
  },
  "promote": {
    "q": "Q8",
    "chosen_n": 1,
    "readiness_recommended": 1,
    "why": "A \u2014 Promote candidate 1. Reasons: (1) candidate 1 passes R1-R15, V1-V6 and H1 with a clean lint; (2) every blocking question, Q1-Q6, is answered and folded into the PRD; (3) the shape was chosen at the outline from three named shapes and the one residual weakness, that success is a staff check and not an employee outcome, was chosen knowingly at readiness question one.",
    "answers": []
  },
  "handoff": {
    "stage": "write-prd",
    "outcome": "promoted",
    "next": "prd-pr-action",
    "forge": {
      "title": "prd: INIT-SABHA-001",
      "body-from": "docs/prd/INIT-SABHA-001.md",
      "includable": [
        "docs/prd/INIT-SABHA-001.md",
        "docs/readiness/INIT-SABHA-001/report.md",
        "docs/readiness/INIT-SABHA-001/questions.md"
      ]
    }
  }
}
```
