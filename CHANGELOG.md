# Changelog

Each GitHub release takes its notes from its section below. Before tagging a release, add a `## vX.Y.Z - YYYY-MM-DD` section for it, using the same headings (Features Added, Bugs Fixed). The release build stops if the section is missing. v1.x is the legacy WinForms app; its notes are on the [Releases](https://github.com/0xDario/PunchClock/releases) page.

## v2.1.1 - 2026-12-10

A security update with no other changes. PunchClock ships with its own copy of .NET, so Windows Update cannot patch it; this release brings that copy up to .NET 10.0.16 (December 8, 2026). The database is the same as in 2.1.0, so 2.1.1 installs over it and keeps all data.

Bugs Fixed:
- Built on .NET 10.0.16, which fixes CVE-2026-133293 (remote code execution in socket send handling), CVE-2026-133285 (a crafted ZIP file can stop the import tool) and CVE-2026-128145 (crafted JSON can use excessive CPU)
- The build now requires .NET SDK 10.0.116 or later, so a release can no longer be built on an unpatched .NET

## v2.1.0 - 2026-11-04

The old hours report is back: every shift on paper, with each employee's total, so times can be checked line by line before pay is worked out. The database is the same as in 2.0.3, so 2.1.0 installs over it and keeps all data.

Features Added:
- Print hours worked (PDF) on the Reports tab. It lists every shift in the pay period the way the old report did: Time Punched In, Time Punched Out and Total Hours Worked for each shift, and each employee's Sum of Total Hours. It opens in the PDF viewer, ready to print or save
- The weekday beside each shift, and a summary page with every employee's shifts and hours and the total for everyone
- A star on every time a manager added or changed, with a note under the shift saying who changed it, when, and why, and what the time was before
- Shifts that are not paid in the period (no punch-out yet, or ending after the period), voided punches and punch-outs with no punch-in are listed with the reason, instead of being left out
- Totals are exactly the pay report's, so the printout and the CSV for payroll always agree
- The footer says how to fix a wrong time: correct it on the Corrections tab and print again, so every change is kept in the audit log. It also names the audit log entry the report was printed at, so a printout kept on file can show later whether the history was altered
- Each printout is recorded in the audit log like the CSV exports: who printed it, the period, and the file's fingerprint

## v2.0.3 - 2026-10-21

A new app icon, and a way back into PunchClock when the only admin forgets their password. The database and the switchover tools are the same as in 2.0.2, so 2.0.3 installs over 2.0.2, keeps all data and is equally safe for the switchover.

Features Added:
- New PunchClock icon: a clock with a time card, so the app is easy to spot. It appears on the desktop and Start menu shortcuts, the taskbar, every window's title bar, the import tool and the setup program
- Forgot password on the Admin sign-in window. Another admin can still reset a forgotten password from Accounts; when no admin can sign in, PunchClock shows a recovery challenge, the site owner signs it with their owner key on their own computer, and the response lets the kiosk set a temporary password once. The account's owner must choose a new password at their next sign-in, and its sign-in lockout is cleared
- Being at the kiosk PC is not enough to recover an account: the owner key never leaves the owner's computer, and each challenge works once, for 60 minutes
- Every recovery is kept in the audit log: which account, when, on which PC, the challenge, the owner key's fingerprint and the reason given
- PunchClock.OwnerKey, the owner's tool that makes the key and signs challenges (not part of the installer)

## v2.0.2 - 2026-10-07

The first v2 release ready for the switchover from the old app. Use it instead of 2.0.0 and 2.0.1, whose export tool cannot read the old database. The app itself is the same as in 2.0.0.

Features Added (compared with v1.1, the old app):
- Rebuilt from scratch: .NET 10 on a local SQLite database, replacing WinForms and Access. Installs with one setup program on Windows 10/11 (64-bit)
- Audit log of every change to the database: who, when, why, and the before and after values. Entries are hash-chained, and the app refuses to start if the log, the punch history or its rules fail verification
- Employees choose Punch In or Punch Out, and the app refuses a choice that contradicts their current state, so a forgotten punch-out shows up instead of becoming a multi-day shift
- PINs are stored hashed, never in plain text. Imported staff, new staff and PIN resets must choose a new PIN before their next punch. Five wrong PINs within 15 minutes lock the employee out
- Named admin and manager accounts with their own passwords. The first admin can only be created by a Windows administrator, and an account linked to the employee its owner punches as cannot correct that employee's punches
- Corrections tab: add a missing punch, change or void one, always with a reason. A review list flags missing punch-outs and long shifts
- Reports tab: hours per employee for a pay period, using the old report's rule so totals match it. Shifts that are not paid yet are listed with the reason
- CSV export of the pay report, every punch and every correction, each one recorded in the audit log
- Backup button that copies the database while the kiosk keeps running and checks the copy before keeping it
- Switchover tools in the installer: an export tool for the old Access database and an importer that checks every row, flags anything that needs a manager's review, and prints a report. See [Moving from the old PunchClock app](https://github.com/0xDario/PunchClock/blob/v2.0.2/README.md#moving-from-the-old-punchclock-app)

Bugs Fixed (compared with v2.0.1):
- Export tool: "Could not find installable ISAM" when opening the old database
- Export tool: "The parameter is incorrect" while reading the database's column list
- Export tool: "Argument types do not match" while writing the export's manifest
- Export tool: "The term 'Get-FileHash' is not recognized" when started from a PowerShell 7 window
- Export tool: with only the 32-bit Access engine installed, the export stopped because Access still held its working copy's lock file
- Export tool: an unexpected error now names the failing line and includes the details needed to diagnose it
- Every release build now runs the export tool on a real Access database with both the 64-bit and the 32-bit Access engine and checks the result with the importer, so an export tool that cannot read Access can no longer ship

## v2.0.1 - 2026-10-07

**Do not use this release.** Its export tool still cannot read the old Access database ("Could not find installable ISAM"). Use [v2.0.2](https://github.com/0xDario/PunchClock/releases/tag/v2.0.2) or later.

Bugs Fixed:
- Export tool: "Unable to cast object of type 'System.Management.Automation.PSObject' to type 'System.IConvertible'" before reading any rows. This fix exposed the next error, fixed in v2.0.2

## v2.0.0 - 2026-10-07

**Do not use this release.** Its export tool cannot read the old Access database, so the switchover stops at the export step. Use [v2.0.2](https://github.com/0xDario/PunchClock/releases/tag/v2.0.2) or later.

Features Added:
- First release of PunchClock v2, rebuilt from scratch on .NET 10 and SQLite, with an audit log of every change, In/Out punching, hashed PINs, admin and manager accounts, punch corrections, pay-period reports, CSV export, backups, and tools to move the data from the old app. [v2.0.2](https://github.com/0xDario/PunchClock/releases/tag/v2.0.2) lists them in full
