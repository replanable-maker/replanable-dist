<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon/rePlanable-lockup-dark.png"><img src="assets/icon/rePlanable-lockup.png" width="480" alt="rePlanable"></picture></p>

# rePlanable: a calendar planner for the reMarkable Paper Pro Move

**Version 3.1.0** · [한국어](intro_ko.md)

The best thing about a reMarkable is that it does nothing but notes. No notifications, no apps, just writing.
rePlanable keeps it that way and adds the one thing a note-taker really needs: a **planner**.
Tap **rePlanable in the side menu** of the reMarkable app and it opens right there, inside the app; the menu button and the battery and Wi-Fi icons at the top stay. Notes go into ordinary reMarkable notebooks.

It is a planner for everyone, with **extras for Korean users** on top (a 2-set Hangul keyboard, Korean fonts and Naver Calendar). They can be turned off if you don't need them.

Events sync both ways with the calendars on your phone and computer, and every event can have its own handwritten notebook.
It is built for e-ink and redraws only what changes.

**Almost everything works without a license.** Viewing events, adding, editing and deleting events in the tablet's own calendar, memos, and connecting and syncing online calendars are all free. Only two things need the free 3-month trial or a license key: linking handwritten notebooks to events, and changing events of online calendars from the tablet (see "License key" below).

<p>
<img src="screen/en/today.png" width="240" alt="Today">
<img src="screen/en/month.png" width="240" alt="Month view">
<img src="screen/en/week.png" width="240" alt="Week view">
</p>

## Who it is for

- You love that a reMarkable is "just notes", but still open a paper diary or your phone to manage your schedule.
- You keep your calendar on your phone but want to write meeting notes and prep by hand.
- You use iCloud, Google, Nextcloud, Fastmail or another CalDAV calendar.

## Features

### Day, week and month
- **Today**: a large date with that day's events and a preview of tomorrow; the week number sits above the weekday. Use ‹ Today › to move to other days; the Today button is off when you are already on today. The bottom bar has Month · Week · Calendars · + Event, and Settings ⚙ at the right end.
- **Week**: one row per day like a paper weekly planner, all seven rows the same height. **Month**: a six-week calendar. Tap a date and the start screen moves to that day (open events from there). Press and hold a date to make a new event on it.
- Past events are dimmed (Settings can strike them through as well); repeating events show ↻.
- **Public holidays**: pick a country in the installer (South Korea, United States, Japan, China, Taiwan, United Kingdom, Germany, France, Canada, Australia, Singapore, Vietnam) and its public holiday calendar is subscribed: the dates of days off turn red on the month and the date picker, and the holidays show as events like any other, in the color you gave the calendar. Observances (Mother's Day and the like) show as events only, without a red date. Any other holiday calendar works too: subscribe to it and turn on **Edit calendar › Show as holidays**. To turn holidays off, hide the calendar in Calendars or remove it with Edit › Remove.
- The rePlanable mark sits faintly behind the screens (not behind an event that has a notebook).

<p>
<img src="screen/en/new.png" width="240" alt="New event">
<img src="screen/en/picker.png" width="240" alt="Date picker">
</p>

### Making and editing events
- Type the title with the on-screen keyboard (see "Keyboard" below).
- All-day and multi-day events, start and end times (buttons in 15-minute and 1-hour steps), and a calendar for picking dates.
- Repeat: daily, weekly, monthly, yearly and more. When you change or delete a repeating event, choose "this one / this and following / all".
- Choose which calendar to save to (only writable calendars are listed). The default calendar is set in Settings.
- Deleting an event that has a notebook asks **Delete notes too?**: its notebook can go to the reMarkable trash (where you can still restore it) or stay where it is.

### A pen notebook for every event
- **New notebook** makes a reMarkable notebook just for that event and opens it. A popup lets you:
  - change its **title** (the date and event title to start with) with the keyboard;
  - pick the **folder**: the default folder from Settings (`Planner Notes` to start with), or **Choose a folder…** to pick any of your reMarkable folders, nested ones (Work › Meetings › 2026) and the top of My files included;
  - or **Link existing**: link a notebook you already have instead of making a new one.
- Once a notebook is linked, the button reads **Open notebook**, and the event shows the folder the notebook is really in (also after you move it).
- **Change** links another notebook (a new one or an existing one); **Unlink** takes the link away. Both first ask what to do with the old notebook: keep it in its folder, or move it to the reMarkable trash, where you can still restore it.
- Making, linking and changing notebooks needs a trial or license key; Unlink works without one.
- The event shows the notebook: its cover for one page, or **its first 4 pages** in a row for two or more ("+N" when there are more); tap one to open the notebook. A page the reMarkable has not made a thumbnail for yet shows as lined paper.
- Make a notebook named `Planner Note Template` and new notes start from its pages.
- For short text, use the typed **Memo**.

<p>
<img src="screen/en/event-empty.png" width="240" alt="An event with no notebook yet">
<img src="screen/en/event.png" width="240" alt="An event with its notebook">
<img src="screen/en/memo.png" width="240" alt="Memo">
</p>
<p>
<img src="screen/en/notebook-new.png" width="240" alt="New notebook: title and folder">
<img src="screen/en/notebook-folder.png" width="240" alt="Choosing a folder">
<img src="screen/en/notebook-unlink.png" width="240" alt="Unlink: keep the notebook or move it to the trash">
</p>

### Calendar sync

| Service | Sync | How to connect |
|---|---|---|
| iCloud | Two-way | Apple ID + app-specific password |
| Nextcloud, Synology, Fastmail and others | Two-way (CalDAV) | Server address + user name + app password |
| Google Calendar | Two-way | Sign in to Google once on the PC (needs your own Google Cloud project) |
| Naver Calendar | Two-way | Naver ID + application password |
| Any iCal address (Google etc.) | Read-only subscription | Enter the private iCal address |

- Events made on the tablet go up to the server within seconds; changes on the server come down regularly (Settings › Sync every), while the planner is open.
- If the same event is changed on both sides at once, the server's version wins and you are told which event it was.
- Account passwords are stored only on the tablet, in a file only you can read.
- Tap a calendar in the list to open **Edit calendar**: name, connection details and a **Color** (9 to choose from). The color marks its events on the Today, Week and Month views and is kept on the tablet only.

<p>
<img src="screen/en/calendars.png" width="240" alt="Calendars">
<img src="screen/en/account.png" width="240" alt="Account types">
<img src="screen/en/account-form.png" width="240" alt="Connecting an account">
<img src="screen/en/calendar-edit.png" width="240" alt="Edit calendar">
</p>

### Settings
The ⚙ button at the right end of the start screen's bottom bar. Each tap on a button moves to the next value; Default folder opens your folders to pick from.

| Item | What it does |
|---|---|
| Default folder | Folder new event notebooks go to, picked from your reMarkable folders (default: Planner Notes) |
| Default calendar | Calendar new events are saved to first (writable ones only) |
| Time zone | Time zone for event times (Auto or one of 11 zones). The tablet itself runs in UTC, so pick your zone. Changing it restarts the reMarkable app once. |
| Week starts on | Sunday / Monday |
| Clock | 24-hour / 12-hour |
| Sync every | 15 / 30 / 60 / 180 min (two-way accounts: 4× as often) |
| Strike through past events | Strike out past events as well as dimming them |
| Text size | Small / Normal / Large |
| Keyboard | English + 한국어 / English only |
| License | Unactivated / Trial / Activated, key entry |
| About | Version (v3.1.0), license, Wi-Fi MAC, open source notices |

Sleep and the power button work as the reMarkable's own.

<p>
<img src="screen/en/settings.png" width="240" alt="Settings">
<img src="screen/en/about.png" width="240" alt="About">
<img src="screen/en/license.png" width="240" alt="License">
</p>

### Keyboard
A built-in keyboard appears at the bottom whenever you type a title, memo, notebook title or account details. The keys are large, for e-ink.
**Settings › Keyboard** picks the languages: English only, or English + Korean (한국어). With English only there is no EN/KO key and Space is wider.

<p>
<img src="screen/en/keyboard-en.png" width="360" alt="English keyboard">
<img src="screen/en/keyboard-num.png" width="360" alt="Symbols keyboard">
</p>

- **QWERTY** letters, with separate `@ . : /` keys for server addresses and e-mail.
- **Digits 1–0** are always on the top row. **123** gives all 32 symbols on a PC keyboard (`` ! @ # $ % ^ & * ( ) - _ = + [ ] { } \ | ; : ' " , . < > / ? ` ~ ``).
- **⇧ Shift**: tap once for one capital letter; tap twice quickly to lock it (a line shows under the key); tap again to release.
- **◀ ▶** move the cursor one character at a time, to fix something in the middle.
- Every layout has the same shape: **⌫** at the right end of the top (number) row and **Enter** at the right end of the third row. In one-line fields such as titles and account details, Enter saves; in a memo it starts a new line. A memo opens as a popup: **Done** saves it and **Cancel** closes it without saving; tapping anywhere else does not close it.
- With Korean on, an **EN / KO** key switches to a 2-set (두벌식) Hangul layout that composes syllables as you type.

### Fonts

| Where | Font |
|---|---|
| The big date, screen and event titles, memos and other large text | **Noto Serif KR** (Latin and Korean alike) |
| Buttons, times, hints, keyboard | **Noto Sans** (on the tablet) + **Noto Sans KR** for Korean |

- Noto Sans is loaded from the tablet; if the Korean fonts are missing, the installer adds them.
- Change the size with **Text size** in Settings (Small / Normal / Large).

### Extras for Korean users
Everything above works the same in any language. On top of it, rePlanable has a few things for Korean users; turn them off if you don't need them.

| Extra | What it is | To turn it off |
|---|---|---|
| 2-set (두벌식) Hangul keyboard | Composes syllables as you type (see "Keyboard") | Settings › Keyboard › English only |
| Korean fonts | Noto Serif KR and Noto Sans KR for Korean text (see "Fonts") | Nothing to turn off (English text is unchanged) |
| Naver Calendar | Two-way sync with a Naver ID and application password | Just don't connect it |

## How to use it

- **Open**: open the reMarkable app's menu (☰, top left) and tap **rePlanable**. The planner opens inside the app, under its top bar.
- **Leave**: open the menu (☰) and tap any other item (My files and so on). Opening the menu and tapping outside it keeps the planner open.
- **Notes**: New notebook / Open notebook on an event opens the notebook in the reMarkable app straight away.
- **Sleep**: the reMarkable's own sleep and power button work as usual.
- **After a restart**: the rePlanable menu item is gone once the tablet restarts. Hold **three fingers for one second in the top 30%** of the screen: the reMarkable app restarts once and the item is back. The three-finger hold does nothing while a notebook is open, while the tablet is asleep or on the passcode screen.

## Devices and requirements

- **Device**: reMarkable Paper Pro Move (checked on OS 3.29.1)
- **Install**: a Windows or macOS computer, a USB cable and **developer mode** on the tablet
  - Turning on developer mode resets the tablet. Back it up with cloud sync first.
- **Sync**: the tablet on Wi-Fi

## Installing

1. Turn on developer mode on the tablet, connect it to the computer with USB and keep it awake.
2. In the package, run **Install rePlanable.bat** (Windows) or **Install rePlanable.command** (macOS). Nothing is installed on the computer.
3. Enter the tablet's SSH password (Settings › General › Help › About › Copyrights and licenses). It is not saved anywhere.
4. The installer shows whether this is a new install or an update, with the versions. On an update it loads your current settings, and leaves your events, notes, accounts and license alone.
5. Change any item in the settings list by its number (default notes folder, time zone, week start, keyboard, **public holidays country** and more), then press `I` to install.
   - Before anything changes, the planner's data on the tablet is copied to `app/backups/<date-time>/` on the computer.
   - To put rePlanable in the menu, it also installs **xovi** (an open-source extension loader for the reMarkable app). If xovi is already on the tablet, that one is used.
   - The reMarkable app restarts once at the end; unlock the tablet if it asks for its passcode.
6. Open it from the menu: ☰ › rePlanable.

**Uninstall**: run the same installer and press `U`. It first asks whether to keep the license (and trial) on the tablet, and removes only after you type `REMOVE`. xovi is removed too if the installer put it there. Notebooks made from the planner are ordinary reMarkable notebooks and stay.

## License key
A new install starts **Unactivated**. Almost everything works: viewing events, adding, editing and deleting events in the tablet's own calendar (My calendar), memos, and connecting and syncing online calendars (iCloud, Google, CalDAV, Naver). Only two things need a trial or a key:

- **Linking notebooks**: making, linking, changing and opening handwritten notebooks from events
- **Changing events in online calendars**: adding, editing or deleting events in iCloud, Google, CalDAV or Naver calendars from the tablet. Their events keep syncing and showing, but those calendars are left out of the list for new events and the Edit button is dimmed.

- **Trial Activate** starts a free 3-month trial, shown as **Trial** with the days left. When it ends it shows **Trial ended** and only those two things are blocked again.
- **Activate**: enter a license key and it becomes **Activated**. You can do this at any time, also during the trial.

Getting a key:

1. Send the seller the tablet's Wi-Fi MAC address. It is on the planner's **Settings › License** screen, and at the bottom of the tablet's **Settings › Help › Copyrights and licenses › General Information** as `MAC: 24:FD:…`.
2. Enter the 25-character key you get (`XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`) in **Settings › License**.

A key works only on that tablet.

## Good to know

- This is not an app supported by reMarkable. It runs in developer mode; after an OS update, run the installer once more. If an update changes how the reMarkable app's screens are built, the menu item may not appear.
- The menu item shows while xovi is on. For safety xovi is made to switch off when the tablet restarts, so after a restart turn it on again with the three-finger hold. If something goes wrong under xovi, the reMarkable app starts again without it.
- The planner's data on the tablet is copied to `data/backup/` once a day; 7 days are kept.
- Two-way Google sync needs a one-time setup: an OAuth client in your own Google Cloud project.

## How it is made

A Qt 6 / QML app. Its screens go into the reMarkable app as a page through xovi (only the screen definitions; none of rePlanable's code runs in the app), and a small background program on the tablet takes care of CalDAV, time zones, the license and saving.
The calendar logic (repeat rules, iCalendar, CalDAV sync) is covered by tests.

## Open source notices
rePlanable uses OpenMove (MIT), the Noto Sans KR and Noto Serif KR fonts (SIL OFL 1.1) and Qt 6 (LGPL v3, dynamically linked to the libraries on the tablet).
For the menu item it also installs xovi with qt-resource-rebuilder and qmldiff (GPL v3), unchanged and as separate programs. Their license texts and the source of the versions installed are in the package's `app/licenses/xovi/`.
The full texts are in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) and in the app under **Settings › Open source licenses**.

## Contact
Questions or a license key request: replanable@gmail.com
