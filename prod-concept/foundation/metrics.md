**Revision:** 3

## 1. North Star Metric

**Reliable room meeting rate** for the office week. An office week is Monday to Friday, 09:00–19:00 local.

The denominator is every meeting that reached its start time on a named room. A meeting cancelled before the start is outside the denominator. The numerator is the meetings in that denominator for which all three are true:

- The Exchange room mailbox for that room accepted it, and no second booking for that room and time was accepted.
- The meeting was still on that room's calendar at the start time.
- During the meeting, someone in the room — the booker or anyone else — enters the passcode shown on that room's TV and the screen comes on, by wireless or by cable, within 60 seconds of the attempt. Sixty seconds is the time Kavita Rao has while people sit down.

The rate is the numerator divided by the denominator.

**Why this is delivered value.** The rate moves when a meeting that reached its start time did or did not get both halves: the room was the only accepted booking, and someone got the TV on. Opening the portal, sending an invite, or displaying a passcode does not put a meeting in the numerator. A projection in a room that has no single accepted meeting is not in the numerator. A meeting that reached its start time and nobody got the screen on stays in the denominator and stays out of the numerator, so the rate falls.

A meeting that reached its start time and never needed the screen is that last case. Meera Iyer's discussion meetings are real, they lower this rate, and they stay visible as sole accepted bookings in the metric tree. The raw count of meetings in the numerator is an input in that tree. It is not this rate.

**Why it is not a vanity metric.** The count of successes rises when the company simply holds more meetings. The rate does not. Fifty meetings in the numerator out of one hundred that reached the start is 50%. Ten out of ten is 100%. The larger week scores lower.

## 2. Metric Tree

Input metrics are what the team can move. Each line is the causal step to the North Star.

| Input metric | Causal link to the North Star |
|---|---|
| **Sole-accept rate.** Share of requests to a named room that the mailbox accepts as the only booking, and share of second requests for that room and time that it declines. | A meeting that reached its start time with two bookings accepted, or with the room only typed into the location field, stays in the denominator and out of the numerator. This is Meera Iyer's door matching her invite. |
| **Cross-surface agreement within 60 seconds.** Share of bookings, changes, and cancellations made in Outlook, Teams, or the portal that show the same state on the other surfaces within 60 seconds. | If the surfaces disagree, "the only booking" is true on one screen and false at the door, so the meeting is in the denominator and out of the numerator. |
| **Portal invite completion.** Of rooms chosen on the portal, the share that send an invite email with a Teams link to at least one person found in the company directory or typed as an email. | Arjun Shah's meeting never reaches a named room's start time, and never enters the denominator, if the portal stops after the room is chosen. |
| **Passcode on the TV within 5 seconds of refresh.** | Kavita Rao cannot enter a code that is not on the screen, so the meeting stays out of the numerator and the rate falls. |
| **Projection success.** Of attempts during a sole accepted meeting, the share that put the screen on within 60 seconds of the passcode being entered. Wireless and cable are each counted on their own attempts. | This is the screen half of the numerator. Failed attempts leave the meeting in the denominator and the rate falls. |
| **Room-set agreement.** After Dev Patel adds or retires a room, the same name is present or absent together in Outlook, Teams, and the portal, once 60 seconds have passed. | A meeting booked against a ghost name, or a missing name, is not the room people walk to, so it stays out of the numerator. |
| **Reliable room meeting count.** The number of meetings in the office week that are in the numerator. | This is the volume behind the rate. A high rate on a handful of meetings and a high rate on a full week are different loads. The count does not replace the rate. |

→ **North Star: reliable room meeting rate** — meetings that met all three conditions, divided by meetings that reached their start time on a named room.

→ **Business outcome:** the rate moving up, read together with the count of failed in-room meetings. A failure is a meeting whose room was taken when people arrived, or whose TV did not come on after a passcode attempt. A rising rate with a rising failure count is not success. The tool is not sold. Those two numbers decide whether the company keeps it in place of a room finder plus a separate display puck. IT also stops reconciling a second calendar, which is Dev Patel's job.

## 3. Lifecycle Metric Definitions

There is no separate account and no signup. An employee opens the portal only after signing in with the company Microsoft work account they already have. Activation is the first time each persona gets the value in their card. Targets below are the numbers this plan owns. The ceilings they sit under: one tenant, 2,000 employees, 50 named rooms, 200 concurrent portal sessions. Those are ceilings, not a headcount.

- **Acquisition / Activation:**
  - **Meera Iyer.** Value moment: the room mailbox accepts her meeting, as the only booking, while she is still in the Outlook or Teams form on her laptop. Window: before she sends that invite. Target: at least 90% of room requests addressed to a mailbox in the named set receive an accept or a conflict decline. A room name typed only into the location field is not an activation.
  - **Arjun Shah.** Value moment: he has chosen a room, found people by directory search or a typed email, and the invite email has gone out with the Teams link. Window: the same office day as the request he was given. Target: P95 under 5 seconds from the room being chosen to the invite being sent.
  - **Kavita Rao.** Value moment: she projects on the room TV with the passcode, by cable or by wireless, and she is not the organizer. Window: during that meeting, within 60 seconds of the attempt. She has no account.
  - **Dev Patel.** Value moment: a room he adds or retires shows as the same name, present or gone, in Outlook, Teams, and the portal. Window: within 60 seconds of the edit, and in any case before the next working Monday. He is not a booker.
- **Engagement:** the recurring action follows the job, not a daily login.
  - **Meera** selects a room mailbox on meetings that need a room. Expected several times a month per person. Company figure: sole accepts from the Outlook and Teams laptop apps per office week.
  - **Arjun** completes a portal invite on the days a director asks. Expected more than once a week across assistants. Company figure: portal invites sent per office week.
  - **Kavita** projects when she is the person with the slides. Company figure: successful projections per office week, split by wireless and cable, and by organizer versus anyone else.
  - **Dev** edits the room set a few times a month. That edit is the room-set agreement input, not a usage target.
- **Retention:**
  - **Meera:** she puts a room mailbox on a later meeting within 28 days of her previous room booking, instead of typing the room into the location field. Expected curve: flat and high. She stops if the mailbox declines a room that was free, or the door does not match the invite.
  - **Arjun:** he sends another portal invite in a later office week, within 4 weeks of the previous one. Expected curve: flat. He stops if directory search cannot find colleagues, or the director's mailbox never gets the Teams meeting.
  - **Kavita:** a person who projected once projects again within 28 days, the next time they are in a booked room. No account to return to. Expected curve: flat if the same code works for cable and wireless the second time; a cliff if the second attempt fails.
  - **Dev:** he makes the next add or retire in this product rather than on a side list. Measured as room-set edits finished in the product per month. Not a weekly return rate.
- **Key funnel.** Two entries, one exit. The portal funnel is the one this product builds. The laptop funnel is Meera's, and it never opens the portal. Both end at the North Star.
  - **Portal (Arjun):** named set loads (P95 under 2 seconds) → he selects one free room → he resolves at least one person by directory search (P95 under 2 seconds) or a typed email → invite sent with the Teams link (P95 under 5 seconds from the room choice) → at start time the meeting is still the only accepted booking → someone in the room projects with the passcode.
  - **Laptop (Meera):** she creates the meeting in Outlook or Teams on the laptop → a named room mailbox accepts it as the only booking → at start time it is still the only accepted booking → someone in the room projects with the passcode.
  - **Shared last stage (Kavita):** passcode visible on the TV → attempt by cable or by wireless → passcode accepted → screen on. The projected pixels are not stored.

## 4. Guardrail Metrics

These must not get worse in order to raise the North Star.

- **Accepted overlaps = 0.** A second request for the same room and time is declined by the mailbox. Counting more meetings by allowing a conflict is a failed week.
- **Cross-surface disagreement after 60 seconds.** Bookings, changes, and cancellations. Target: at least 99% agree within 60 seconds. A North Star read from one surface only can hide a conflict on another.
- **Speed.** Portal list of the named set, P95 under 2 seconds. Directory search, P95 under 2 seconds. Chosen room to sent invite including the Teams link, P95 under 5 seconds. Do not slow these to add steps.
- **Availability.** Portal and passcode on the TV, 99.5% during 09:00–19:00 local. A week under the floor is not compared with a healthy week.
- **Passcode freshness.** On the TV within 5 seconds of refresh.
- **Organizer-only rejection = 0.** A projection attempt refused because the person did not book the room. Anyone in the room may enter the passcode.
- **Wireless and cable reported separately.** Each path's success, among attempts on that path during a sole accepted meeting, stays visible. Switching one path off must not lift a combined rate.
- **Portal use without a company Microsoft work account = 0.** A request that is not that sign-in sees no rooms and sends no invite. Local accounts stored = 0.
- **Projected pixels stored = 0.**
- **Address-book rows stored by the portal = 0.** People are read from the company directory or typed at send time.
- **Bookings on a retired room = 0.** After 60 seconds, a name that is present in Outlook, Teams, or the portal and absent in another = 0.
- **IT requests about a taken room or a TV that did not come on.** No numeric target at launch. A rise for two consecutive office weeks while the rate rises is the failure count moving the other way. A rising rate with that rise is not success.

## 5. Stakeholder Views

| Consumer | View | Key metrics | Decision it drives |
|---|---|---|---|
| Product owner | Product health | North Star; sole-accept rate; portal funnel from room chosen to invite sent to sole-at-start to projected; Meera's mailbox use versus free-text location | Whether the next fix is the laptop accept, the portal invite, or the screen |
| IT (Dev Patel's function) | Room set and sync | Room-set agreement; agreement within 60 seconds; accepted overlaps; bookings on retired rooms; passcode freshness; availability 09:00–19:00 | Fix a mailbox or a TV before the next working day, or stop if a second calendar has appeared |
| Workplace lead (the desk Arjun Shah books for) | Booking desk | Portal invite completion; directory search versus typed email; time from chosen room to sent invite; meetings that are still the only booking at start | Whether assistants can finish a request on the portal |
| Sponsor | Keep or stop | North Star per office week; failed in-room meetings (room taken on arrival, or TV did not come on after a passcode attempt); any guardrail at its failure line | Keep this tool, or go back to the room finder plus a separate display puck |

## 6. Measurement Cadence & Success Thresholds

- **Cadence:** once a week, on the office week just ended (Monday to Friday, 09:00–19:00 local). The room-set view is also read the day a room is added or retired.
- **Working, after 8 office weeks with the named set and the TVs live:** accepted overlaps = 0; at least 99% of bookings, changes, and cancellations agree across Outlook, Teams, and the portal within 60 seconds; portal list P95 under 2 seconds; directory search P95 under 2 seconds; chosen room to sent invite P95 under 5 seconds; portal and passcode availability at least 99.5% in 09:00–19:00; passcode on the TV within 5 seconds of refresh; of projection attempts during a sole accepted meeting, at least 90% put the screen on within 60 seconds, and wireless and cable are each at least 90% on their own attempts; of rooms chosen on the portal, at least 90% send the invite with a Teams link; organizer-only rejections = 0; projected pixels stored = 0.
- **Rethink, if any one of these is hit:** any accepted overlap; more than 5% of writes still disagree across surfaces after 60 seconds, for two consecutive office weeks; wireless or cable projection success under 70% for two consecutive office weeks; portal invite completion under 50% for two consecutive office weeks; portal or passcode availability under 99% in an office week; a projection path that succeeds only for the person who booked.

> **Instrumentation note:** This plan defines *what* to measure. The concrete events and properties to log for each metric are defined per feature in `prd-framework` (each feature carries its own analytics requirement), and audited by `prd-framework-review`.

## Revision Log
- rev 2 — North Star is the share of meetings that reached their start time on a named room and met all three conditions; the raw count is an input. See foundation/critique/metrics-critique.md.
- rev 3 — the portal requires the company Microsoft work account; a request without that sign-in is a guardrail at zero. See foundation/critique/metrics-critique.md.
