# Bay Tracker – overview and version history

## Overview

Bay Tracker is a bay status board for the distribution centre. Each bay shows as a tile:
**green = free**, **red = full**, **purple = VOR** (bay out of use, with how many days).

| Tab | Groups and bays | Starts as |
|---|---|---|
| **Transit** | South side 48–60, North side 117–127 | all free (green) |
| **Goods In** | H3 South 13–20, H4 South 24–33, White Goods 84–87, H4 North 91–101, H6 North 117–127 | all full (red) |

Each tab keeps its own bays (117–127 on Transit and on Goods In are separate).

**What you can do**

- **Tap** a bay: free ↔ full.
- **Hold** a bay: VOR (bay out of use) on / off. The tile shows "VOR" and "Today", "1 day", "2 days"…
- **Reset**: puts the tab you are on back to its default (asks first). Clears VOR too.
- **🎤 Speak**: "bay 52 full", "bay 120 free", "bays 50 to 53 empty", "reset all".
- **📤 Send**: sends the free bays of the tab to a person in Microsoft Teams
  (find anyone by name in Teams, or pick a saved person).
- Counters at the top: FREE, FULL and VOR for the tab you are on. "Last change" time under them.

**Versions of the app**

| Version | Where to get it | Board saved |
|---|---|---|
| Android phone app | Website › "Download for Android" or the QR code | on that phone |
| Windows program | Website › "Windows app (.exe)" – no install needed | on that PC |
| Web app | https://penfild01302.github.io/Bay-tracker-for-website-and-app/ (installable in Edge / Chrome) | in that browser |
| Teams app | Website › "Teams app (.zip)" – needs Teams admin upload | per person (shows the web app) |
| Power Apps | Setup guide from IT + [bays.csv](download/bays.csv) | **one shared board for everyone** |

The phone app and Windows program check for updates each time they start.

---

## Version history

### 2.9 – 8 Dec 2026
- Teams message tidied:
  - Title is now **"Bay Status – <tab>"** (capital S).
  - The "Free bays: X / Y" line is removed.
  - Every free bay is written out (`30, 31, 32, 33`) instead of ranges (`30–33`).

### 2.8 – 8 Dec 2026
- Teams message now ends with the **VOR bays**, e.g. `VOR: 52 (2 days), 117 (Today)` – or `VOR: none`.
- **Web and Windows: cleaner Teams messages**, like the phone app – no web link and no extra first line,
  each group on its own line.
  - *Find anyone in Teams*: the message is copied, Teams opens in a small window; start a chat with the person
    and press **Ctrl+V**.
  - *Saved person*: their chat opens with the message typed in (it is also copied, in case Teams drops it).
- Phone app 2.8 (VOR line) – offered by the update check.

### 2.7 – 8 Dec 2026
- **Find anyone in Teams** opens as a small pop-up box over the app (web app and Windows), not a full new page.
  Type a name in Teams' own search bar and pick from the dropdown.
- Windows uses an Edge app window for the pop-up. Phones still open Teams normally.

### 2.6 – 8 Dec 2026
- **IKEA font**: the web app, Windows program and GitHub banner use Noto IKEA when the computer has it installed
  (IKEA work PCs), otherwise Noto Sans, which IKEA's font is based on. The font itself is never shipped with the app.
- Windows 2.6 is the first version offered through the automatic update check.
- Phone app unchanged (Android uses the phone's own font).

### 2.5 – 8 Dec 2026
- **Update check** at start-up on the phone app and Windows program. If a newer version is out, it asks "Update now / Later".
  - Phone: downloads the new APK, tap the notification to install.
  - Windows: downloads, swaps the exe and reopens by itself.
- Install 2.5 by hand once; after that, updates are offered automatically.

### 2.4 – 8 Dec 2026
- **VOR** (bay out of use): hold a bay to mark it out of use. Purple tile with bay number, "VOR" and days ("Today", "1 day", "2 days"…).
- Hold again to clear: the bay goes back to what it was before.
- VOR counter in the header (only shows when a bay is VOR). VOR bays never count or send as free.
- Added to the phone app, web app and Windows program.

### Website downloads – 8 Dec 2026
- Website buttons: **Download for Android**, **Windows app (.exe)**, **Teams app (.zip)**.
- **QR code** to scan the Android app straight onto a phone.
- Windows program made smaller (146 MB → 63 MB).

### 3 new versions – 8 Dec 2026
- **Windows program** (.exe, no install): same board, tabs, VOR-ready look, voice with Windows speech, Send to Teams.
- **Web app** on GitHub Pages: works on PC and phone, installable as an app, voice in Edge / Chrome.
- **Teams app** package: shows the web app as a tab in Teams.
- **Power Apps guide**: one shared live board for the whole team (SharePoint list + Power Apps, refresh every 30 s).

### 2.3 – 7 Dec 2026
- "South & North" tab renamed **Transit**.
- Bays 117–127 are separate on each tab.
- Reset only changes the tab you are on.

### 2.2 – 7 Dec 2026
- "H3 & H4" tab renamed **Goods In**.
- **H6 North 117–127** added to Goods In.
- Teams message no longer shows the date and time.

### 2.1 – 7 Dec 2026
- Teams message lists **free bays only**.
- Goods In starts **all red** and Reset puts it back to red.
- **Find anyone in Teams**: opens Teams' own search to pick any person or chat by name.

### 2.0 – 7 Dec 2026
- **Two tabs**: the old bays plus the new area (H3 South, H4 South, White Goods, H4 North).
- **📤 Send to Teams**: status message to a saved person; add people from phone contacts or by work email.
- Voice jumps to the right tab.

### 1.1 – 7 Dec 2026
- **New look** in IKEA-style blue and yellow: header with counters, white cards, big tiles, buttons at the bottom.
- Bays are **saved** until Reset (close the app or restart the phone and they stay).
- Fixed: app no longer hides under the status bar on Android 15.
- Same signing key on every build, so updates install over the old version and keep the saved bays.
- GitHub builds the APK automatically and puts it in Releases.

### 1.0 – 7 Dec 2026
- First Android app: South 48–60 and North 117–127.
- Tap a bay: green free / red full. **Reset all** with a confirm box.
- **Voice**: "bay 52 full", "bay 120 free", "reset all".
