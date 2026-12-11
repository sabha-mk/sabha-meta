**Revision:** 2

## 1. Market Definition & Scope

This is an internal tool for one employer whose people already schedule in Microsoft 365. Employees select a room from a named set while creating a meeting in Outlook or Teams, or they do the whole thing on a web portal: see what is free, pick a room, add attendee emails, and add a Teams link without leaving the page. A booking, change, or cancellation in either place updates the other. In the room, this platform shows a passcode on the TV. Anyone there, not only the person who booked, connects wirelessly or with a cable, enters that passcode, and projects. The brief names one vertical only — that employer's own workplace — and does not name a country. Outlook, Teams, the portal, and the room TV are surfaces, not extra markets. A second industry, a product for sale, and native phone apps are out of scope.

## 2. Competitor Landscape

One vertical. Competitors split into two piles that do not overlap: workplace booking, and in-room screen sharing.

**Workplace booking**

- **Microsoft Places, with Outlook and Teams room finder.** Direct. The calendar the company already has. Buyer: the Microsoft 365 tenant admin. Room and workspace booking, Places finder, and Room finder need no extra license on eligible Business, Enterprise, Education, Frontline, and Teams plans. Room finder stays the default in the Outlook and Teams calendar. [License requirements](https://learn.microsoft.com/en-us/microsoft-365/places/what-is-places/license-requirements), [Places FAQ](https://learn.microsoft.com/en-us/microsoft-365/places/frequently-asked-questions).
- **Microsoft Teams Rooms.** Adjacent for booking, direct for the TV. Buyer: the same tenant, priced per room. Front-of-room display with Teams Cast, HDMI or USB-C ingest, and optional Miracast. [Home screen and sharing](https://learn.microsoft.com/en-us/microsoftteams/rooms/mtr-home-refresh), [plans](https://www.microsoft.com/en-us/microsoft-teams/microsoft-teams-rooms/compare-rooms-plans).
- **Robin.** Direct. Workplace suite (rooms, desks, visitors, maps) for companies it says are 500 employees or more. Buyer: workplace operations, on an annual quote. [Pricing](https://robinpowered.com/pricing), [room scheduling](https://robinpowered.com/platform/room-scheduling).
- **Joan.** Direct. Room booking plus a screen by the door, two-way with Outlook, Exchange, and Microsoft 365. Buyer: an office that wants a panel outside the room. Plans from €49 per month. [Pricing](https://getjoan.com/pricing/), [room booking](https://getjoan.com/room-booking-solution/), [Microsoft 365](https://getjoan.com/integrations/microsoft-365/).
- **Skedda.** Direct. Per-space scheduling for smaller offices, two-way with Microsoft 365 room resources. Buyer: a team that wants a published price. [Pricing](https://www.skedda.com/pricing).
- **Eptura Engage (formerly Condeco).** Adjacent. Broader workplace suite (rooms, desks, parking, lockers) sold on an annual quote, with an Outlook add-in. Buyer: a large facilities organization, not a single office with a few named rooms. [Described in a competitor roundup, 11 Nov 2026](https://www.deskbird.com/compare/condeco-alternatives).

**In-room screen sharing**

- **Barco ClickShare.** Direct for projection, absent for booking. A base unit on the TV; people share with an app, a browser, or a USB button. Apps and buttons can be gated by a numeric or alphanumeric passcode. Buyer: AV or IT, per room, as hardware. [Security white paper](https://assets.touchboards.com/assets/1/26/Barco-ClickShare-Security-White-Paper.pdf).
- **Crestron AirMedia.** Direct for projection. Receiver on the display; app, browser, Miracast, AirPlay, or a USB adaptor. Admins can require a fixed or random connection code. Buyer: enterprises already in Crestron's AV stack. [Mersive's documentation review, which includes AirMedia](https://www.mersive.com/compare/evidence.md).
- **Mersive Solstice and Mersive Smart.** Direct for projection. Pod or a smart-display app; share from an app or browser. Smart is a paid subscription, not a room-booking product. Buyer: IT that wants a managed wireless display, including smaller rooms. [Mersive Smart](https://solstice.mersive.com/product/mersive-smart/).

## 3. Feature Comparison Matrix

Rows people will notice in a pilot are marked. "ClickShare-class" is Barco ClickShare, Crestron AirMedia, and Mersive Solstice: same job, different hardware. "Partial" means the capability exists only on a narrower surface than the brief asks for.

| Capability | Microsoft 365 | Robin | Joan | Skedda | ClickShare-class | Us (planned) | Type |
|---|---|---|---|---|---|---|---|
| Select a named room while scheduling in Outlook | ✓ Room finder | ✓ Outlook add-in | ✓ room mailbox | ✓ two-way room sync | ✗ | ✓ | table-stakes |
| Select a named room while scheduling in Teams | ✓ Places finder in the Teams calendar | ✓ book in Teams | ✗ Outlook and the door display | ✓ Teams app, per a Nov 2026 comparison | ✗ | ✓ | table-stakes |
| Web page of what is free, then book | ✓ Outlook on the web / Places | ✓ web dashboard | ✓ portal and door display | ✓ | ✗ | ✓ | table-stakes |
| On that page, add attendee emails and a Teams link, and finish there | ✓ Outlook on the web: Invite attendees, and the Teams meeting toggle; the join details are added when the invite is sent ([schedule a meeting](https://support.microsoft.com/en-us/outlook/calendar/schedule-a-meeting-or-event-in-outlook), [Teams from Outlook](https://support.microsoft.com/en-us/teams/meetings/schedule-a-microsoft-teams-meeting-from-outlook)) | ✓ invitees and a Teams link in the Robin composer | partial — books the room; the meeting is still composed in Outlook | partial — room sync, not documented as a Teams-link composer | ✗ | ✓ | table-stakes |
| Book, change, and cancel stay in sync both ways | ✓ Exchange is the calendar | ✓ | ✓ Joan states book in either place | ✓ with rules the Microsoft side can ignore | ✗ | ✓ | table-stakes |
| A second booking of the same room and time is declined by default | ✓ Exchange Online: with "Accept or decline booking requests automatically," a conflict with an existing reservation is declined ([resource mailboxes](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-resource-mailboxes)). AllowConflicts defaults to false ([Set-CalendarProcessing](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-calendarprocessing?view=exchange-ps)) | ✓ | ✓ | ✓ | ✗ | ✓ | table-stakes |
| This product shows a passcode on the room TV | partial — Miracast PIN on Teams Rooms on Windows only | ✗ | ✗ | ✗ | ✓ their own code, not a booking product | ✓ | differentiator |
| Wireless connect, enter the passcode, project | partial — Miracast PIN, or Teams Cast with no typed code | ✗ | ✗ | ✗ | ✓ | ✓ | differentiator |
| Cable connect, enter the same passcode, project | ✗ HDMI and USB-C ingest share without a code | ✗ | ✗ | ✗ | partial — a USB button, not the laptop's HDMI cable gated by the on-screen code | ✓ | differentiator |
| Anyone in the room can project, not only the booker | ✓ whoever can cast or plug in | ✗ | ✗ | ✗ | ✓ whoever can see the code | ✓ | differentiator |
| Door panel and no-show release | partial — autorelease needs a space license | ✓ needs a separate display | ✓ | partial — higher plans, own tablets | ✗ | ✗ | table-stakes we are not matching |

Skedda's Teams app and the Microsoft-sync caveat (15-minute slots, and bookings made in Microsoft ignore Skedda venue rules) are taken from [deskbird's comparison, checked 10 Nov 2026](https://www.deskbird.com/best-meeting-room-booking-software), not from a hands-on test. Joan's two-way claim is Joan's own. Robin's Teams link and email invitees are Robin's help center.

## 4. Pricing & Packaging

This tool is not for sale. The prices below are what the company would pay a vendor instead of building, or already pays inside Microsoft 365. They are vendor list prices, not a local quote. The brief names no country, so nothing here is adjusted for a region.

| Vendor | How they charge | Published price | What it implies here |
|---|---|---|---|
| Microsoft Places room booking | Included with an eligible Microsoft 365 or Teams user license | No extra fee to book a room or use Places finder / Room finder | The schedule is already paid for. A parallel booking database would duplicate it. |
| Microsoft Teams Rooms | Per room, per month | Basic: free, up to 25 rooms with a certified device. Pro: $40 per room per month, billed yearly | The TV path that shows a PIN needs Pro, a Windows all-in-one Teams Room, and Miracast. HDMI needs the room system and uses no PIN. |
| Teams Shared Space | Per license; one paid license covers four BYOD rooms or desks, plus three free single-space licenses | $8 per month for the paid license (about $2 per space before tax) | Buys autorelease and analytics for a BYOD room. Does not put a passcode on a plain TV. |
| Joan | Monthly plan by included users and devices. Employees who only book from Outlook are not billed as users | From €49 per month. Extra user €0.99. Extra device €9.99 | A cheap way to get two-way Outlook sync and a door screen. It does not project the laptop onto the TV. |
| Skedda | Per space, billed annually. Price list differs by region | EMEA and APAC Starter $99 per month for 15 spaces. US and Canada Plus from $249 per month for 35 spaces | Fits a small named set. Sync is real and imperfect. No projection. |
| Robin | Annual quote. No public price. No hardware | Not published. Aimed at 500+ employees; Robin says a room-display-only buyer should look elsewhere | A suite (desks, visitors, maps, analytics) this brief does not ask for. |
| Eptura Engage | Annual quote, described as per user | Not published | Adjacent. Too wide for one office's named rooms. |
| ClickShare-class | Hardware per room, sometimes plus a subscription | A reseller comparison puts a single room near £900 (ClickShare), £1,000 (Solstice), £1,200 (AirMedia), and says to get a real quote. Mersive Smart Gen3 Unlimited Enterprise is listed at $1,549 for one year. Barco says Solstice costs about 20% of the hardware price again each year; that figure is Barco's, about a rival | Solves the TV. Does not book the room or write the Teams meeting. |

A multi-tenant SaaS price for this product would copy Joan or Skedda and still leave the TV to ClickShare. That is the wrong package. The viable package is internal: keep the Microsoft 365 room mailbox as the calendar, and build only the portal behavior and the passcode-on-TV behavior the tenant does not already get on a plain display.

## 5. Gap Analysis & White-Space

Booking and projection are sold as two purchases.

Microsoft already covers scheduling. Places finder and Room finder let someone pick a room in Outlook and in Teams, on licenses the company likely already owns. On an Exchange Online room mailbox set to accept or decline automatically, a request that conflicts with an existing reservation is declined, and AllowConflicts defaults to false, so a second booking of the same time is not kept ([resource mailboxes](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-resource-mailboxes), [Set-CalendarProcessing](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-calendarprocessing?view=exchange-ps)). An admin can allow conflicts; that is a setting, not the default. Robin, Joan, and Skedda sit on top of that calendar and add a portal, a door screen, or both. Robin's web composer also adds invitees and a Teams link, so "finish the meeting without opening Outlook" is parity with Robin, not an empty space. The known crack in this pile is sync quality, not a missing button: deskbird reports that a booking created in Microsoft ignores Skedda's venue rules, and Joan's marketing accuses Eptura's Outlook plugin of double-booking against Teams Rooms. Those are secondary claims. They still say the winning design is one Exchange calendar, not a second store that tries to catch up.

Nobody in the booking pile shows a passcode on the room TV. The projection pile does, and then stops. ClickShare, AirMedia, and Solstice put a code on the display and accept a wireless share from whoever can see it. They do not know which meeting the room is in, and they do not write attendees or a Teams link. Cable is the other crack. Teams Rooms treats HDMI and USB-C as plug-in and show; the Miracast PIN is a separate, optional path, only on Teams Rooms on Windows, only with a Pro license, and not on Android. Teams Cast finds a nearby room from the Teams app and does not ask for a code. ClickShare's passcode gates the app and the button, not a laptop HDMI cable. The brief asks for one code, shown by this platform, that gates both the wireless path and the cable path, for anyone in the room.

"One platform across industries" is a distraction. The brief is one employer and one workplace. The vendors that preach one platform (Robin, Eptura) mean desks, visitors, maps, and analytics, which this brief does not include. The combination that is actually unoccupied is narrower: the Microsoft calendar, a portal that can finish the meeting, and a passcode on that room's TV for wireless and cable.

## 6. Candidate Feature List

**Table-stakes (parity to compete):**

| Feature | Why it's expected | Impact | Effort |
|---|---|---|---|
| Named rooms an employee selects from | Outlook room finder, Joan, Robin, and Skedda all start from a room list | H | L |
| See which of those rooms are free | Every booking product shows availability before the booking | H | L |
| Book the room while scheduling in Outlook | This is the default path on Microsoft 365. A portal-only tool would be a second habit | H | M |
| Book the room while scheduling in Teams | Places finder and Robin both do this inside Teams | H | M |
| Portal books the room and can add attendee emails and a Teams link without leaving the page | Robin's composer and Outlook on the web already do this. A portal that only reserves a room sends people back to Outlook, which is the problem in the brief | H | M |
| One calendar: a book, change, or cancel in Outlook, Teams, or the portal updates the others, and a double book is declined by default | Joan, Robin, Skedda, and Exchange all treat this as the product. Exchange Online declines a conflicting room request unless an admin allows conflicts ([resource mailboxes](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-resource-mailboxes)). A private copy of the schedule is how sync fails | H | M |

**Differentiators (why we win):**

| Feature | White-space it exploits | Impact | Effort |
|---|---|---|---|
| This platform shows a passcode on the room TV | Booking products never reach the TV. Projection products show a code from their own box, with no tie to the meeting that was just booked | H | H |
| Wireless or cable, then the same passcode, then the screen is on the TV | Miracast can ask for a PIN and HDMI does not. ClickShare asks for a code on the app and the button, not on a laptop HDMI cable. The brief wants both paths gated the same way | H | H |
| Anyone in the room can project, not only the booker | Matches how a TV code already works on ClickShare and how HDMI works on Teams Rooms, and refuses a rule that only the organizer's laptop may connect | M | L |

Door panels, no-show release, desks, visitors, and floor plans are how Robin and Joan justify a suite. They are not in the brief and are not listed as candidates.

## 7. Strategic Recommendations

1. **Use the Microsoft 365 room mailbox as the only schedule.** Places, Joan, Robin, and Skedda already do. A second booking database will drift, which is the failure mode reported against add-on sync. Outlook and Teams booking then come from the calendar people already use, and the portal reads and writes the same events.
2. **Treat the portal composer as parity, not as the wedge.** Adding emails and a Teams link without leaving the page matches Robin and matches Outlook on the web. It belongs in the first version because the brief requires it. It will not distinguish the product.
3. **Put the wedge on the TV.** One passcode, drawn by this platform, on that room's display, required for a wireless connection and for a cable connection, usable by anyone in the room. That pairing is what neither the booking suites nor the ClickShare-class boxes sell. It is also the expensive part: Teams Rooms gets a PIN only for Miracast, and only with Pro hardware.
4. **Do not buy or build the workplace suite.** Desks, visitors, maps, door panels, and no-show release are Robin's and Joan's product. Robin itself tells a buyer who only wants room displays to look elsewhere. They are outside this brief.
5. **Position it as an internal layer on Microsoft 365, not as a Robin replacement and not as a ClickShare replacement.** One company, one named set of rooms. Schedule in Outlook, Teams, or the portal. Walk in and project with the code on the TV.

## 8. Research & References

- [Microsoft Places license requirements](https://learn.microsoft.com/en-us/microsoft-365/places/what-is-places/license-requirements) — which user licenses include room booking and Places finder; which features moved to a per-space license on 1 April 2026.
- [Microsoft Places FAQ](https://learn.microsoft.com/en-us/microsoft-365/places/frequently-asked-questions) — room booking needs no space license; Room finder remains the default in Outlook and Teams.
- [Teams Shared Space licensing](https://learn.microsoft.com/en-us/microsoftteams/teams-add-on-licensing/teams-shared-device-license) — $8 license covers four BYOD rooms or desks.
- [Teams Rooms plans](https://www.microsoft.com/en-us/microsoft-teams/microsoft-teams-rooms/compare-rooms-plans) — Basic free up to 25 certified rooms; Pro $40 per room per month.
- [Miracast for Teams Rooms](https://learn.microsoft.com/en-us/microsoftteams/rooms/miracast) — optional PIN, Teams Rooms on Windows, Pro license, not Android.
- [Cast content to a Teams Room](https://support.microsoft.com/en-us/teams/meetings/cast-content-to-a-microsoft-teams-room) — Teams Cast from the Teams app, no typed passcode.
- [Teams Rooms home screen](https://learn.microsoft.com/en-us/microsoftteams/rooms/mtr-home-refresh) — HDMI and USB-C ingest share without a code; Teams Cast is the wireless default.
- [Robin pricing](https://robinpowered.com/pricing) — quote only, billed annually, aimed at 500+ employees, hardware sold separately.
- [Robin room scheduling](https://robinpowered.com/platform/room-scheduling) — Outlook, Teams, and Microsoft 365.
- [Robin event invitees](https://support.robinpowered.com/hc/en-us/articles/115000619443-Event-invitees) — email invitees from the web dashboard.
- [Robin Teams link](https://support.robinpowered.com/hc/en-us/articles/4415836608269-Microsoft-Teams-Robin-Add-video-conference-link) — Teams link in the Robin composer.
- [Joan pricing](https://getjoan.com/pricing/) — from €49 per month; extra user €0.99; extra device €9.99.
- [Joan room booking](https://getjoan.com/room-booking-solution/) — two-way Outlook, Exchange, and Google.
- [Joan and Microsoft 365](https://getjoan.com/integrations/microsoft-365/) — book in Outlook or Joan; a change in Outlook releases the room.
- [Skedda pricing](https://www.skedda.com/pricing) — EMEA/APAC and US/Canada price lists.
- [deskbird, best meeting room booking software, checked 10 Nov 2026](https://www.deskbird.com/best-meeting-room-booking-software) — comparison by a competing vendor; source for the Skedda sync caveat and the public-price summary.
- [deskbird, Condeco alternatives, checked 11 Nov 2026](https://www.deskbird.com/compare/condeco-alternatives) — Eptura Engage packaging, as described by a competitor.
- [Barco ClickShare security white paper](https://assets.touchboards.com/assets/1/26/Barco-ClickShare-Security-White-Paper.pdf) — passcode for apps and buttons.
- [Mersive comparison notes](https://www.mersive.com/compare/evidence.md) — AirMedia fixed or random connection code; written by Mersive.
- [Mersive Smart](https://solstice.mersive.com/product/mersive-smart/) — Gen3 Unlimited Enterprise listed at $1,549 for one year.
- [Barco on Solstice cost](https://www.barco.com/en/products/clickshare-conferencing-collaboration/compare/clickshare-vs-mersive) — Barco's claim that Solstice costs about 20% of the purchase price each year.
- [We Are Spor, AirMedia vs ClickShare vs Solstice](https://www.wearespor.com/post/which-wireless-presentation-system-is-right-for-your-meeting-room) — reseller estimates near £900, £1,000, and £1,200 per room.
- [Manage resource mailboxes in Exchange Online](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/manage-resource-mailboxes) — with automatic accept or decline, a room mailbox declines a request that conflicts with an existing reservation.
- [Set-CalendarProcessing](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/set-calendarprocessing?view=exchange-ps) — AllowConflicts defaults to false. Conflicts are not allowed unless an admin changes it. Applies to Exchange Online.
- [Schedule a meeting or event in Outlook](https://support.microsoft.com/en-us/outlook/calendar/schedule-a-meeting-or-event-in-outlook) — Outlook on the web: Invite attendees, enter a name or email, and use the Teams meeting toggle on the same event.
- [Schedule a Microsoft Teams meeting from Outlook](https://support.microsoft.com/en-us/teams/meetings/schedule-a-microsoft-teams-meeting-from-outlook) — in Outlook on the web, turn on the Teams meeting toggle, invite attendees, and Send. The join details are added to the invite after Send.

## Revision Log
- rev 2 — cited Exchange Online's default conflict decline and Outlook on the web's attendee plus Teams-link compose. See foundation/critique/competitive-analysis-critique.md.
