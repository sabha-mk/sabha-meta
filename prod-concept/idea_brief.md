# Sabha — Idea Brief

> Raw seed for the foundation pipeline. Rough on purpose — the pipeline
> (vision → personas → metrics → design) expands it.

## Problem
The company has named meeting rooms. Employees need to select one from that
set when they schedule, but booking is split across tools. Scheduling happens
in Outlook or Teams, while finding a free room is a separate guess — someone
walks over, or a room gets double-booked. There is no single place to see
which named rooms are free and pick one.

People can already add attendees and a Teams link inside Outlook and Teams.
On the portal they still need the same two things after they pick a room:
find a person in the company directory, or type an email, then have Teams
create the link and send the invite. The result has to be the same Microsoft
meeting, not a separate list the portal invented.

Once a person is in the room, getting their screen onto the room TV is a
separate hassle. The TV is not tied to this booking, and there is no passcode
from the same system to start the projection.

## Solution
An internal room-booking tool for our named meeting rooms, used only by
employees.

Two ways in:

- While scheduling a meeting in Outlook or Teams, select a room from the named
  set and book it as part of that meeting.
- A web portal that lists the named rooms, shows which are free, and lets an
  employee select one. The employee signs in with their company Microsoft
  account. There is no separate portal password. On the portal, after the
  room is chosen, they search the company directory or type an email. The
  portal asks Teams to create the meeting link and sends the email. It does
  not keep its own address book.

Outlook, Teams, and the portal stay in sync. A room booked in a Microsoft
product shows as booked on the portal, and a room booked on the portal shows
as booked in Outlook and Teams. Availability is the same in both places. A
change or cancellation on one side updates the other. The two paths are one
schedule, not two copies that can drift.

In the room, the platform shows a passcode on the TV. Anyone there — not only
the person who booked the room — connects to that TV wirelessly or with a
cable, enters the passcode, and projects their screen. The passcode comes from
this platform, not from a separate display gadget.

## Potential Users
- Employees scheduling a meeting who need a room.
- People checking the portal to see what is free before they decide.
- Whoever looks after the room list (names, adding or retiring a room) — not
  designed yet; assume a small admin set.

Not for customers, guests, or other companies.

## Features (rough)
- A named set of meeting rooms employees select from
- See which rooms in that set are available, and when
- Select and book a room while creating a meeting in Outlook
- Select and book a room while creating a meeting in Teams
- Web portal: an employee signs in with their company Microsoft account, then lists the set, shows availability, and selects a room
- After the room is chosen, search the company directory or type an email
- Ask Teams to create the meeting link
- Send the invite email
- No separate address book on the portal
- Sync both ways: a booking, change, or cancellation in Outlook or Teams updates the portal, and the same from the portal updates Outlook and Teams. Availability matches in both places.
- In the room, the platform displays a passcode on the TV
- Anyone in the room, not only the booker, connects to that TV wirelessly or by cable, enters the passcode, and projects their screen

## Market / Industry
Internal workplace tool for one company. Not a product we sell. The space is
employee meeting-room scheduling on top of Microsoft 365 (Outlook and Teams),
plus in-room screen projection onto the room TV.
One organization, our own employees. No other industry vertical.

## Platforms (if known)
- Web portal (desktop browser; phone layout undecided). Sign-in is the employee's company Microsoft account.
- Microsoft Outlook — book a room while scheduling a meeting
- Microsoft Teams — book a room while scheduling a meeting
- The TV in each room — shows the passcode from this platform; the person projects to it wirelessly or by cable

No native iOS or Android app in this brief.
