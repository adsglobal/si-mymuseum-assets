## Version 1.2.7 — Sep 29, 2026

### New

* **Ask myMuseum** — how-to answers and FAQs inside the app, and they work offline. Find it under **Settings → Help → Ask myMuseum**.
* **Suggested Entries** — on a working day with nothing logged yet, **My Canvas List** offers the logs from your last three working days. Accept or dismiss each one without opening the form. Switch it on under **Settings → Personalization → Timesheet**.
* **Cancel Leave & Work** — if you start your day on a day you booked as leave, you can give up the leave and work instead. This does not withdraw your leave request, so tell your approver separately.
* **Achievements** and **Statistics** tabs on the **Staff Info-Board** — punctuality and attendance leaderboards, plus late arrivals, absences, lock-outs and where the hours went.
* **People on leave** view in the **Leave Calendar** — the year's leave by person, type, department and month, including who took none.
* Staff attendance records now show timesheet hours, lock-outs and an arrival trend, with a button to chat with that person on Microsoft Teams.
* Staff exempt from the attendance check are no longer locked out for missing days, and their profile says so.
  
### Fixed

* Timesheet entries saved twice when the connection dropped while saving.
* Changes that failed to upload on a poor connection staying stuck for good. They now retry once you are back online.
* Signing out — including being signed out automatically — discarding changes that had not uploaded yet. They are kept now and upload the next time you sign in, and **Sign Out** tells you how many are waiting.
* Being locked out over hours you had actually logged, and staying locked on the timesheet after an unlock request was approved.
* **Start My Day**, the **Voice Assistant** and auto-open clock-in letting you clock in on a rest day or a leave day.
* Being offered a new timesheet entry for today while on leave, only for it to be refused. The app now explains why and offers to cancel your leave.
* The app showing **No Internet Connection**, or starting in offline mode, on a connection that was working.
* A "no access" screen or an empty home screen after the phone had been asleep for a while.
* The **Staff Info-Board**, **Leave Calendar** and day summary showing no records for some staff.
* Requests still pending approval showing as Approved in **Approvals** and **My Requests**.
* Attachments that had not uploaded yet going missing after an app update on iPhone.
  
### Improved

* **Notifications** refresh as soon as you open them, and marking one as read reaches your other devices straight away.
* The **Voice Assistant** waits longer while you pause to think.
* Your day and timesheet records load faster, especially on a slow connection.

## Version 1.2.6 — Aug 21, 2026

### New

* **Voice Assistant (Beta v1)** in the Clock In and Clock Out screens — clock in and out by speaking, including saying where you are.
* Voice commands now accept several ways of saying the same thing, and the **Voice Assistant** screen lists every phrase it listens for.
* **App Permissions** screen — see what the app has access to and change it without leaving the app.
* A full **attendance record** for each staff member, opened from the **Staff Info-Board**: punctuality figures, patterns, and a day-by-day history.
* A **Leave Record** for each staff member, opened from the **Leave Calendar**: leave booked, leave taken, patterns, and history.

### Fixed

* **Notifications** not saved on iOS.
* The Voice Assistant cutting off longer commands, and not listening again after the first one.
* **App Permissions** reporting the wrong state for photo access — the reason the screen was previously unavailable.
* Text cut off or wrongly bolded at larger font sizes.
* **Storage & Files** showing the wrong size before clearing data, and failing silently when it could not.
* Attachment previews using too much memory, and dismissing a dialog closing the whole screen.
* Leave missing from the **Leave Calendar**, **Leave Record** and staff attendance records, including approved leave that has not happened yet.
* Incorrect attendance counts on the **Staff Info-Board**.
* Some days missing from staff attendance records over longer date ranges.
* Filters set on the **Staff Info-Board** carrying over into the day summary.
* Shorter months overflowing the **Leave Calendar** grid.
* Content hidden behind the bottom bar on several screens.
* Apostrophes, ampersands and quotation marks appearing as codes instead of characters in log titles and descriptions.

### Improved

* Connection stability on devices with poor reception.
* Faster, smoother start-up.
* Screen transitions now follow the platform — iOS on iPhone, Android on Android.
* Fonts are now built into the app, so text appears instantly and looks the same offline.
* The **Staff Info-Board**, **Leave Calendar** and day summary all load noticeably faster.
* The **Staff Info-Board** — a clearer date strip, simpler filtering, and colour-coded clock-in and clock-out times.
* The **Leave Calendar** redesigned around the month grid, with a tappable staff list beneath it.
* **Artist Insight** now opens the day summary, and you can look back at any past date.
* Staff attendance records now include today's attendance.
* **App Permissions**, **Font** and **Storage & Files** screens redesigned.

### Thanks

* **@Chong Ming Luan** — for reporting the special characters in log titles.
* **@Soh Wang Nan** — for the connectivity survey behind the connection work.



---


## Version 1.2.5 — July 27, 2026
### What's New
* **Working OT on your rest day or while on leave?** You can now jump straight to your
   timesheet and log your hours — no need to clock in or out.
* **OT on rest days & leave won't lock your timesheet.** Even if you only log a few
  hours, those days are excluded from the "under 8 hours" rule.
* **Integrated Notifications** – Receive important updates and announcements directly within the app.
* Enhanced search to find matching logs across all records, regardless of the selected tab or excluded status filters.
    
---

## Version 1.2.4 — July 11, 2026
### What's New
* Improved the conditions for requesting a timesheet unlock.
* Improved unclear messages for better clarity.
* Enhanced overall app performance and reliability
  
---

## Version 1.2.3 — July 9, 2026
### What's New
* Fixed an issue where total attendance hours could be calculated incorrectly.
* **New Feature: Staff info-Board Summary** *(Beta)*
* Improved overall stability and performance.
  
---

## Version 1.2.2 — July 7, 2026
### What's New
* Enhanced Leave History.
* Enhanced Leave Overview.
* Enhanced Attendance History.
* Enhanced My Timesheet Entries
* Enhanced Staff Activity
* Updated **Lights Out** to allow users to clock out without requiring a minimum of 8 recorded work hours.
* Separated **Lights Out** from daily timesheet validation, allowing timesheets to be completed within the 3-day grace period.
* **New Feature: Customize Action Cards** – Personalize your action cards by going to **Appearance → Action Card Style → See All → Customize**. Create your own card designs, share them with others, or import custom styles by scanning a shared QR code.
* General bug fixes, performance improvements, and stability enhancements.

#### Good to Know: When Your Timesheet Gets Locked

You can always edit your timesheet entries for the **last 3 days**. If any day **before** that still has **less than 8 recorded hours**, your timesheet gets locked and you'll need to request an unlock.

**Example: No Lock**
*Current Day: 10 July*

| Date  | Hours | Status    |
| ----- | ----: | --------- |
| 9 July |    7h | Editable  |
| 8 July |    5h | Editable  |
| 7 July |    6h | Editable  |

All good — no unlock needed.

**Example: Locked**
*Current Day: 10 July*

| Date  | Hours | Status              |
| ----- | ----: | -------------------- |
| 9 July |    7h | Editable              |
| 8 July |    5h | Editable              |
| 7 July |    6h | Editable              |
| 6 July |    3h | Incomplete, locked    |

6 July has under 8 hours and is outside your 3-day edit window — submit a **Timesheet Unlock Request** to fix it.

---

## Version 1.2.1 — July 2, 2026
### What's New
- Introduced eApproval
- Enhanced overall app performance and reliability
- General improvements and bug fixes

---

## Version 1.2.0 — June 25, 2026
### What's New
- Improved timesheet log selection
- Improved Canvas approval experience
- Added required remarks when submitting unlock requests
- Improved app update checking to help ensure you stay on the latest version
- Enhanced overall app performance and reliability
- General improvements and bug fixes

---

## Version 1.1.9 — June 18, 2026
### What's New
- Enhanced login experience and clearer messages
- Added support for creating timesheets exceeding 12 total hours with feedback prompts
- Improved Customer No. selection experience
- Improved app performance and reliability
- General improvements and bug fixes

---

## Version 1.1.8 — June 16, 2026 (**BETA Release**)
