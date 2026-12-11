**Revision:** 7

## 1. Product Vision

Sabha is the product. One employer. Its employees already schedule on the Outlook and Teams apps on their laptops. The company has a named set of meeting rooms. This product makes that set bookable in those apps and on one web portal, on a single Microsoft 365 room calendar, and puts a passcode on the TV in the room so anyone there can project.

An employee can select a room while creating the meeting in the Outlook app or the Teams app. Or they can open the portal, sign in with their company Microsoft account, see which rooms are free, and select one. The portal has no password of its own. On the portal, after the room is chosen, they search the company directory or type an email address, the same kind of lookup Outlook offers. The portal asks Teams to create the meeting link and sends the invite email. It does not keep its own address book. The meeting is a Microsoft meeting on the same room calendar. A booking, change, or cancellation in either place updates the other. A second request for the same room and time is declined by default.

When a person is in the room, the TV shows a passcode issued by this product. They connect wirelessly or with a cable, enter the passcode, and project. The person does not have to be the one who booked the room. The projected pixels are not stored.

This is not a workplace suite and not a product we sell. Desks, visitors, door panels, and native phone apps are out. The only vertical is this employer's own workplace.

## 2. Competitive Landscape & USP

Booking and projection are sold separately. Microsoft Places and the Outlook and Teams room finder already let someone pick a room while scheduling, on licenses the company is expected to own, and an Exchange Online room mailbox declines a conflicting request by default. Robin, Joan, and Skedda sit on that same calendar and add a portal or a door screen. Robin's composer can also add invitees and a Teams link, so a portal that finishes the meeting is parity, not a wedge. ClickShare, AirMedia, and Mersive Solstice put a code on the display and then stop: they do not book the room or write the Teams meeting. Teams Rooms can ask for a Miracast PIN, and only on Windows with a Pro license; HDMI ingest and Teams Cast do not use that code.

The USP is the join of those two piles, for this one company. The schedule is the Microsoft 365 room mailbox, which the Outlook and Teams laptop apps already know how to invite. The portal is the board of rooms plus the step after a room is chosen: search the company directory or type an email, ask Teams to create the link, and send the invite. It does not keep a second address book. The wedge is one passcode, drawn by this product, on that room's TV, required for a wireless connection and for a cable, and usable by anyone in the room. We do not win by out-building Robin's desks and visitors, or by out-building ClickShare's button.

## 3. Target User Personas (Hypothesis)

Seed sketches only. The persona set is written later.

* **Laptop scheduler.** An employee at their desk, Outlook and Teams installed on the laptop. They are already in a meeting form and need a named room on that invite. They will not open a second product if the room can be selected where they are typing.
* **Portal booker.** An employee who wants the board of rooms first. They sign in with their company Microsoft account, pick a free room in a desktop browser, search the company directory or type an email, and the portal asks Teams for the link and sends the invite. They use a desktop browser, not a phone app.
* **In-room presenter.** Anyone physically in the room, including someone who did not book it. Their laptop is with them. They read the passcode on the TV, connect by wireless or by cable, and project. They are not administering the room.
* **Room keeper.** One of a handful of staff who add a room to the named set or retire one. They do not schedule the meetings. The brief left this role undesigned; it exists because the set has to be maintained.

Not in the set: customers, guests, other companies, facilities teams running desks and visitor logs.

## 4. Platform & Surface Strategy

Employees in the sketches work from laptops. The room has a TV. Nothing in the brief requires a phone.

* **Launch surfaces:**
  * Outlook desktop app on employee laptops (Windows and Mac). The meeting form is where a laptop scheduler selects a room. Each room is an Exchange room mailbox, which that form can already invite.
  * Teams desktop app on employee laptops (Windows and Mac). Same room mailbox, selected while scheduling.
  * Web portal in a desktop browser. The employee signs in with their company Microsoft account before the board is shown. The portal booker's surface: the named set, availability, directory search or a typed email, then Teams creates the link and the invite email goes out. No separate address book and no separate password. Every signed-in employee can see rooms and book. Adding or retiring a room is limited to the room keeper.
  * The TV in each named room. It shows the passcode this product issues. The presenter's laptop connects to that TV; the TV is the surface, the laptop is not a new client we build.
* **Later surfaces:**
  * A phone layout of the same portal. The brief leaves it undecided. No feature in section 5 depends on it.
* **Excluded surfaces:**
  * Native iOS and Android apps. No persona has a job that the laptop and the TV cannot do.
  * A separate Outlook-on-the-web interface. The browser calendar is the same mailbox. A booking made there still lands on the room calendar. We do not build a UI for it.
  * Teams on a phone, door panels, and wearables. No launch persona uses them to book or to project.

## 5. Master Feature List (MVP vs Future Scope)

One vertical, so one list. Outlook, Teams, the portal, and the TV are surfaces in section 4, not features and not markets.

**MVP**

* A named set of rooms an employee selects from, each backed by one Exchange room mailbox. That mailbox is the only schedule.
* Availability for each room in the set, shown on the portal and respected by the mailbox.
* Portal sign-in with the employee's company Microsoft account. No local account. The board, a booking, and a room-list edit are available only after that sign-in. Adding or retiring a room is limited to the room keeper.
* Selecting that room on a meeting the employee is creating in the Outlook laptop app or the Teams laptop app, through the mailbox those apps already invite.
* After a room is chosen on the portal: search the company directory or type an email address, ask Teams to create the meeting link, and send the invite email. The people come from the company directory, not from a list this product stores.
* A booking, a change, or a cancellation on any launch surface updates the others. A second request for the same room and time is declined by the mailbox by default.
* A passcode, issued by this product, shown on that room's TV.
* A wireless connection or a cable connection to that TV starts the projection only after the passcode is entered.
* Anyone in the room may enter the passcode. It is not limited to the person who booked.
* A room keeper can add a room to the set or retire one.

**Future scope**

* Phone layout of the portal.
* A door panel and no-show release. Joan and Robin sell these. The brief does not ask for them.

**Not in this product**

Desks, visitors, floor plans, recording or storing the projected screen, native phone apps, and offering the tool to any other company.

## 6. Non-Functional Requirements (NFRs)

No `foundation/metrics.md` exists yet. The figures below are an interim snapshot so the vision is not silent. `foundation/metrics.md` becomes the source of truth for the numbers when it is written. These figures are not a competing target.

* **Scalability:** One tenant, this employer only. Interim ceiling: 2,000 employees, 50 named rooms, 200 concurrent portal sessions. The portal is read-heavy (who is free). Writes happen when someone books, changes, or cancels. The TV holds one passcode per room, not a stream we store.
* **Security:** The portal admits an employee only through the company's Microsoft work account, the same tenant as the room mailboxes. It stores no password and offers no guest account and no local account. A request with no such sign-in sees no rooms and sends no invite. Outlook and Teams keep the sign-in those apps already have. The TV does not ask for a Microsoft account. Projection stays behind the passcode on that TV, and anyone in the room may enter it. Every signed-in employee may book. Only the room keeper may add or retire a room.
* **Privacy & Compliance:** The employer is the Data Fiduciary. Employees are Data Principals. The working assumption is that the staff this product serves are in India, because the brief names no country. The Digital Personal Data Protection Act, 2023 applies to the digital personal data in a booking: name, email address, meeting time, room, and meeting title. Processing that data to book a room for an employee is a legitimate use for employment under section 7(i). The product does not store the projected screen. Section 16 does not require that personal data stay in India; the Central Government may restrict transfers to notified countries. The schedule stays in the company's existing Microsoft 365 tenant and is not copied into a second database. If that tenant was provisioned in India, Exchange Online stores mailbox content, including calendar entries, at rest in India. GDPR is not a launch requirement. It applies only if a data principal is in the European Union, and this vision does not design for that case.
* **Global Performance Metrics:** Interim, for the office day. Portal availability for the named set: P95 under 2 seconds. Directory search results: P95 under 2 seconds. From a chosen room to a sent invite, including the Teams link: P95 under 5 seconds. A change made in Outlook or Teams shows on the portal, and the reverse, within 60 seconds. The passcode is on the TV within 5 seconds of the display refresh.
* **Availability:** Interim: 99.5% during local office hours, 09:00–19:00, for the portal and for the passcode on the TV. This is an internal tool, not an overnight public service.

## 7. Research & References

Competitive claims are taken from `foundation/competitive-analysis.md` revision 2. The sources that carry the USP and the calendar rule are repeated here.

* [Microsoft Places license requirements](https://learn.microsoft.com/en-us/microsoft-365/places/what-is-places/license-requirements) — room booking and Places finder on eligible Microsoft 365 and Teams plans, no extra license.
* [Microsoft Places FAQ](https://learn.microsoft.com/en-us/microsoft-365/places/frequently-asked-questions) — Room finder stays the default in the Outlook and Teams calendar.
* [Manage resource mailboxes in Exchange Online](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-resource-mailboxes) — with automatic accept or decline, a room mailbox declines a request that conflicts with an existing reservation.
* [Set-CalendarProcessing](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-calendarprocessing?view=exchange-ps) — AllowConflicts defaults to false.
* [Schedule a Microsoft Teams meeting from Outlook](https://support.microsoft.com/en-us/teams/meetings/schedule-a-microsoft-teams-meeting-from-outlook) — the Teams toggle and attendees on the Outlook meeting form; join details are added on send. The same form is in the desktop app.
* [Miracast for Teams Rooms](https://learn.microsoft.com/en-us/microsoftteams/rooms/miracast) — PIN path is Teams Rooms on Windows, Pro license, not Android, and not HDMI.
* [Teams Rooms home screen](https://learn.microsoft.com/en-us/microsoftteams/rooms/mtr-home-refresh) — HDMI and USB-C ingest share without a code.
* [Robin pricing](https://robinpowered.com/pricing) — suite for desks, rooms, and visitors; not a room-only product.
* [Joan and Microsoft 365](https://getjoan.com/integrations/microsoft-365/) — two-way room calendar, plus a door display.
* [Digital Personal Data Protection Act, 2023 (MeitY PDF)](https://www.meity.gov.in/static/uploads/2024/02/Digital-Personal-Data-Protection-Act-2023.pdf) — section 7(i) employment as a legitimate use; section 16(1) lets the Central Government restrict transfers to notified countries rather than imposing a general in-India storage rule.
* [Data residency for Exchange Online](https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-service-exo?view=o365-worldwide) — a tenant provisioned in India stores Exchange Online mailbox content, including calendar entries, at rest in that geography.
* [Microsoft Product Terms, location of customer data at rest](https://www.microsoft.com/licensing/terms/product/PrivacyandSecurityTerms) — the same Exchange Online commitment for a tenant provisioned in India.

## Assumptions

The run was told not to pause, so the strategy questions were answered from the brief and the competitive analysis.

* Saved to `foundation/` and `foundation/critique/` under `~/projects/sabha`, the directories already used for the competitive analysis.
* Country is India. The brief does not name one. DPDP is the compliance floor on that assumption. GDPR is acknowledged and left out of the design.
* Day-one scale is one company. 2,000 employees, 50 rooms, and 200 concurrent portal sessions are interim ceilings, not a measured census.
* Launch scheduling is the Outlook and Teams desktop apps on laptops, via room mailboxes. On the portal, after a room is chosen, directory search or a typed email, Teams creates the link, and the invite email is sent. The phone layout waits.
* The projected screen is not recorded.

## Revision Log
- rev 2 — the portal no longer collects attendees or a Teams link; choosing a room continues in the Outlook or Teams meeting. See foundation/critique/vision-critique.md.
- rev 3 — attendees are Outlook's list: search the company directory, or type an email. See foundation/critique/vision-critique.md.
- rev 4 — after a room is chosen on the portal, search the company directory or type an email, ask Teams for the link, and send the invite. See foundation/critique/vision-critique.md.
- rev 5 — the portal requires the employee's company Microsoft account. The TV stays on the passcode. See foundation/critique/vision-critique.md.
- rev 6 — the product is named Sabha. See foundation/critique/vision-critique.md.
- rev 7 — the vision no longer states a position on an Outlook add-in or a Teams app, either as excluded or as future scope. Requested by the PM.
