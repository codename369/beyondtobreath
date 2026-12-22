# <img src="beyondtobreath-icon-transparent-512.png" alt="BeyondtoBreath icon" width="64" align=""> BeyondtoBreath

A guided breathwork app for Android. It leads you through rounds of deep
beyond breaths, breath holds and recovery breaths, times everything for you, and
keeps a private history of your practice on your phone.

**[⬇ Download the latest version](../../releases/latest)** — grab the `.apk`
from the newest release.

> This repository only hosts the app's releases. The app works fully offline and
> has no account, ads or tracking.

---

## What it does

### Two main methods

**BeyondtoBreath** (the default)

1. **35, 40 or 45 breaths**, about 3.5 seconds each, paced by an animated breathing circle
2. **Hold** at full lungs for 10 seconds
3. **Release** about half of your breath (3 seconds)
4. **Retention** — hold at half capacity until you feel the urge to breathe, then tap
5. **Recovery breath** — one deep inhale (4 seconds)
6. **Recovery hold** — 15 seconds at full lungs

Three rounds per session.

**Wim Hof Method**

1. **30, 35 or 40 breaths** (your choice)
2. **Full exhale** (3 seconds), all the way out
3. **Retention** — hold on empty lungs until the urge to breathe, then tap
4. **Recovery breath** (4 seconds), then a **15-second hold**

Three rounds per session.

### Five simple breathing cycles

For everyday practice, the app also includes five plain cycles with no breath
holds to tap out of. Each shows the breathing circle and the seconds, and you can
change the **number of rounds** on the Prepare screen before you start.

| Pattern | The cycle | Default rounds | Feel |
|---|---|---|---|
| **Box Breathing** | inhale 4 s → hold 4 s → exhale 4 s → hold 4 s | 4 | Calm and focused |
| **4-7-8 Breathing** | inhale 4 s → hold 7 s → exhale 8 s | 4 | Slow and winding down |
| **Slow Breathing** | inhale 6 s → exhale 6 s | 6 | Deep relaxation |
| **Standard Breathing** | inhale 4 s → exhale 4 s | 8 | Balanced, everyday |
| **Fast Breathing** | inhale 2 s → exhale 2 s | 20 | Energising |

The recorded voice cues and the sound effects (gongs, pings) are made for
BeyondtoBreath and Wim Hof, so these five use the breathing circle and the haptic
feedback only.

### Make your own

Build custom patterns from either method (or a simple breathing cycle), set the
breath count, hold times and number of rounds, and save them. They appear next to
the built-in ones.

### Sound, voice and touch

You choose what you want to hear, per pattern, on the Prepare screen:

- **Breathing sound** — a recorded breath that follows the circle, one per breath
- **Voice guidance** — spoken cues for the hold, release, recovery and retention
  phases (English)
- **Sound effects** — an opening gong, a ping at the start of each new round, a
  closing gong, a soft tick on each number of the 3-2-1 countdown, and
  **minute pings during a retention hold**: one at 1:00, two at 2:00, up to five at
  5:00, so you can keep track of time with your eyes closed
- **Haptic feedback** — light taps as phases change, a firmer tap on the first
  breath and at the end of each round (Settings → Haptic Feedback)

### Retention, without shortcuts

On the retention screen the pause, stop and close buttons are hidden, and
backgrounding the app doesn't pause the hold — the point is you can't press one by accident. There is no time limit; you tap when you're ready.

### History and progress

Every session is saved with its retention times. Browse your practice by
calendar, list and charts, and see your streak, your best retention and your
totals.

### Reminders

An optional daily reminder at a time you pick, a streak reminder at 18:00 if you
haven't practised yet, and milestone notifications.

### Backup and restore

**Settings → Backup** saves your history and custom patterns to a file — to a
folder on your phone, or through the share sheet. Moving to a new phone? Import
the file there. Importing only ever **adds**: nothing already on the phone is
deleted or overwritten, and a session that exists on both phones isn't duplicated.
Settings aren't part of a backup.

---

## Install

### Option 1: download the APK
1. On your phone, open the [latest release](../../releases/latest) and download
   the `.apk` file.
2. Open the downloaded file. If Android asks, allow installing apps from your
   browser or file manager.
3. Open **BeyondtoBreath**. It asks for notification permission so reminders can
   work; on Android 12+ it also asks for *Alarms & reminders* access so the daily
   reminder fires on time.

### Option 2: install with Obtainium
[Obtainium](https://obtainium.imranr.dev/) installs and updates apps straight from their GitHub releases, so you get new versions without checking this page. Get it from its
[website](https://obtainium.imranr.dev/) or its [GitHub
page](https://github.com/ImranR98/Obtainium).

1. Open Obtainium and tap **Add App**.
2. Paste `https://github.com/codename369/beyondtobreath`.
3. Tap **Add**, then **Install**.

Obtainium is a separate project and is not made by
BeyondtoBreath.

**Requirements:** Android 7.0 (API 24) or newer.

## Verify your download

Every release is signed with the same key. You can check that
the app you installed was signed by it, using
[AppVerifier](https://github.com/soupslurpr/AppVerifier), a free
open-source app. This works for both install options above.

The package name and SHA-256 hash of the signing certificate:

```
com.beyondtobreath.app
17:3B:17:BD:7C:62:1F:C5:97:72:64:C0:57:58:BD:88:97:CA:68:6D:06:DF:8F:75:66:8C:50:48:56:2B:66:B7
```
1. Install AppVerifier. See its [page](https://github.com/soupslurpr/AppVerifier) for where to get it.
2. Open it and choose **BeyondtoBreath** from the list of
installed apps. You can also pick the downloaded APK before you
install it.
3. Compare the hash it shows with the one above. If they are the
same, the app was signed by the BeyondtoBreath developer. If
they differ, uninstall the app.

### Updating

The app checks this repository for a newer release when it opens and tells you in
a dialog ("0.1.5 → 0.1.6"). Choose **Download**, install the new file over the old
one, and your history and settings stay. **Later** hides the prompt for three days;
**Skip this version** silences it for that version only. You can also check by hand
at any time under **Settings → Version**.

Or you can update with Obtainium, check above.

---

## Privacy

Everything stays on your phone: your sessions, your custom patterns and your
settings. There is no account, no analytics, no tracking and no advertising
identifiers. The only network request the app makes is the check for a newer
release on GitHub, which sends none of your data. Backups are files you create and
send only where you choose. **Settings → Reset All Data** deletes everything.

## Safety

BeyondtoBreath is for wellness, not medical advice.

- Practise sitting or lying down, somewhere safe.
- **Never** practise while driving, in or near water, or while operating
  machinery.
- Stop at once if you feel faint, dizzy or unwell.
- The retention phase is optional — breathe whenever you need to.
- Speak to a doctor first if you are pregnant or have a medical condition.
- Breathe naturally, don't force it, and listen to your body.
  
---
