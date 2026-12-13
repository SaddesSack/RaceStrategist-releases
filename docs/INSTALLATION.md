# Race Strategist — Installation

This guide covers what you need, how to install, update and remove Race Strategist, and what it does to your PC
while it runs. Once it is installed, carry on with **Setup and Configuration** (`SETUP_AND_CONFIGURATION.md`), then
**Usage** (`USAGE.md`).

Written for version 2.03.010.

## 1. What you need

| | Needed | Notes |
|---|---|---|
| Windows | Windows 10 (version 1809 or later) or Windows 11, 64-bit | |
| iRacing | Installed and run at least once | Race Strategist reads iRacing's live data while you drive. |
| English speech recognition | For voice commands | Windows Settings > Time & language > Language & region: add English (United States) with "Speech recognition". |
| Microphone and headphones | For talking to the strategist | A headset is best. The strategist listens on the Windows default recording device. |
| Wheel buttons | Strongly recommended | At least one free button for push-to-talk. |
| OpenKneeboard | VR only | Free, from openkneeboard.com. It shows the strategist's panel in your headset. |

You don't need anything else: Race Strategist brings its own runtime, voices and web page. It needs no
administrator rights, no cloud account and no paid service.

## 2. Install

1. Download `RaceStrategist-<version>-TesterSetup.exe` from the downloads page:
   https://github.com/SaddesSack/RaceStrategist-releases/releases/latest
   Each release lists the installer's SHA-256 checksum, so you can check the file
   (`Get-FileHash .\RaceStrategist-<version>-TesterSetup.exe` in PowerShell).
2. **Close iRacing.**
3. Run the setup file.
   - Your browser may warn about the download: choose **Keep**.
   - Windows SmartScreen may say "Windows protected your PC", because test builds are not code-signed. Choose
     **More info**, check the file name, then **Run anyway**.
4. Read and accept the tester terms.
5. **"What Race Strategist needs"**: setup checks this PC and lists each item as `[OK]` or `[CHECK]`:
   - Windows,
   - iRacing,
   - English speech recognition,
   - a microphone.

   A `[CHECK]` doesn't stop the install; Race Strategist reminds you when it needs that item.
6. **"Are you using VR?"**: if you answer yes and OpenKneeboard isn't installed, setup offers to open its download
   page. Your answer adds a VR step to the getting-started list.
7. Choose your shortcuts:
   - **Put a Race Strategist icon on the desktop**: ticked by default.
   - **Start Race Strategist (tray icon only) when Windows starts**: not ticked by default.
8. Finish. You can open the tester notes and start Race Strategist straight away. Its page opens in your browser at
   http://127.0.0.1:5180, and a gauge icon appears by the clock.

Setup installs for your Windows user only.

### Antivirus

Antivirus programs (Avast, AVG, Norton and others) may block, quarantine or later remove files from a new, unsigned
program. If that happens:

1. Restore the file from the antivirus quarantine.
2. Add an exception for the folder `%LOCALAPPDATA%\Programs\RaceStrategist`. In Avast: Menu > Settings > General >
   Exceptions > Add exception.
3. Reinstall.

When Race Strategist starts it checks its own files and tells you if any are missing or changed.

If you use Avast's Ransomware Shield, it may also block iRacing itself after an iRacing update. Allow-listing the new
iRacing program fixes that; Race Strategist isn't involved.

## 3. Where things go

| What | Where | On uninstall |
|---|---|---|
| The program | `%LOCALAPPDATA%\Programs\RaceStrategist` (about 570 MB) | Removed |
| Your data and settings: account, events, plans, practice data, wheel photos, voice and button settings, logs | `%LOCALAPPDATA%\RaceStrategist` (tens of MB, growing slowly with practice data) | Kept unless you choose to delete it |
| In-car reports (one `.jsonl` and one `.console.txt` per run, a few hundred KB each) | `Documents\Race Strategist` | Kept |
| Shortcuts | Start menu > Race Strategist; the desktop and the Startup folder if you chose them | Removed |

The download itself is about 240 MB.

## 4. Effects on your PC

Race Strategist runs alongside iRacing, so it takes some of the same CPU, memory and attention. Here is what to
expect, measured on the developer's sim PC (a recent 16-core desktop, iRacing on a flat screen and in VR).

### Programs that run

| Program | When | Typical memory |
|---|---|---|
| `RaceStrategist.Tray` (gauge icon) | While Race Strategist is open | about 100 MB |
| `RaceStrategist.Service` (the web page and your data) | While Race Strategist is open | 150–250 MB |
| `RaceStrategist.LocalAgent` (wheel-button watcher) | While Race Strategist is open | about 60–75 MB |
| `RaceStrategist.LocalAgent` (the in-car strategist) | Only while you run it in the car | about 1.2 GB with the natural (neural) voice; much less with a Windows voice |

When the in-car strategist isn't running, the other three are almost idle.

### CPU and frame rate: the voice

**What costs the most.** The natural-sounding voice is generated on your CPU. While it is preparing a line, it uses 2
CPU threads at below-normal priority, so iRacing gets the CPU first. That still takes CPU time iRacing could use.

**Measured on a 45-minute race (GR86 at Suzuka):**
- The strategist was preparing speech for about a quarter to a third of the time on track.
- During those moments, CPU use went up about 7 percentage points (about 10 W more), and iRacing's frame rate
  averaged about 5 FPS lower (72 against 78). The 1 % lows dropped by about 4 FPS.
- At the same time the graphics card did *less* work, because iRacing was waiting on the CPU.

**How much it affects you depends on your PC:**
- If iRacing is limited by your graphics card, you may not notice it at all.
- If your PC is CPU-limited, especially in VR, you may see small stutters while it speaks.

**The strategist checks for this itself.** After each session it compares iRacing's frame rate while it was preparing
speech with the rest of the time:
- If it cost you frames in 2 of your last 3 sessions, it shows a note on screen with what to do.
- If your frame rate was low but no different while it spoke, it tells you the cause is somewhere else.

**To reduce the cost, in this order:**
1. Say **"quiet"** in the car: it then only calls stops and warnings, so it speaks far less.
2. Switch off categories of calls you don't need (Setup page > "What the strategist says").
3. Choose a **Windows voice** (tray icon > Voice > Windows voices). It uses much less CPU and memory, though it sounds
   plainer.
4. If iRacing still stutters, close the in-car strategist while racing until it is sorted out.

Voice recognition (listening to you) uses Windows' own speech recognizer and costs very little.

### Graphics card

Race Strategist doesn't use the graphics card for its voice. The only graphics load is the web page, if you keep it
open in a browser while driving.

To save graphics memory, turn off **"Open team page when starting"** in the tray menu. The VR panel through
OpenKneeboard is light.

### Network

**On your PC only:**
- The web page is served on your PC only, at `http://127.0.0.1:5180`.
- The VR panel uses `http://127.0.0.1:5182`.
- Neither can be reached from other computers, so Windows Firewall doesn't need to ask.

**Over the internet:**
- The only thing Race Strategist does over the internet is look for updates: a few times a day, it asks GitHub for
  the latest release.
- It sends no telemetry, laps or personal data anywhere.

### iRacing and Windows

- **Read-only by default.** Race Strategist reads iRacing's live data and iRacing's files (setups, telemetry,
  controls). It never changes iRacing's settings files.
- **The pit menu, only with your yes.** It changes iRacing's pit menu (fuel and tyres) only if you arm that in the
  car, and then only after you say yes to each change. Arming lasts for one session.
- **The wheel-button watcher** listens to your wheel buttons only to start the strategist when you press your
  start/stop button.
- **Nothing system-wide:**
  - It installs no drivers and no services.
  - It changes no Windows settings.
  - Apart from the Startup shortcut you can choose, it doesn't start with Windows.
- **Other telemetry apps:** other apps that read iRacing, such as SimHub, Garage 61 or overlays, can keep an old copy
  of iRacing's data open. If the strategist reports "STALE", close those apps, restart iRacing, then start them
  again. A reboot also clears it.

## 5. Updating

**Automatic check.** Race Strategist checks the downloads page a few times a day. When a newer build is out, and
iRacing and the in-car strategist are both closed, it asks:
- **Update now**
- **Later**
- **Skip this version**

**What "Update now" does:**
1. Downloads the build.
2. Checks it against the published checksum.
3. Installs it over the current one.
4. Starts Race Strategist again.

Your data and settings are kept.

**Doing it yourself:**
- Tray menu > **Check for updates** checks now.
- Untick **Check for updates automatically** to stop the automatic check.
- A build you download by hand installs over the old one the same way. Close iRacing first. If the in-car
  strategist is running, setup asks before closing it; answer **No** if you're driving.

**Test builds expire.** Each test build works for about two months. After that it asks you to update.

## 6. Uninstalling

1. Close iRacing.
2. Windows Settings > Apps > **Race Strategist (test build)** > Uninstall, or Start menu > Race Strategist >
   Uninstall Race Strategist.
3. Uninstall stops Race Strategist, then asks whether to delete your data too:
   - **No** (the default) keeps it for a later version.
   - **Yes** deletes `%LOCALAPPDATA%\RaceStrategist` for good: your account, events, plans, practice data, wheel
     photos and settings.

Your in-car reports in `Documents\Race Strategist` are never deleted by the uninstaller. Delete that folder by hand if
you want them gone.

## 7. If something goes wrong

- **The page doesn't open:** right-click the gauge icon > **Start service**, then **Open Race Strategist**.
- **No gauge icon:** start Race Strategist from the desktop or Start menu.
- **Files missing after an antivirus scan:** restore them, add the exception (above), reinstall.
- **Report a problem:** on the Discord server you were invited to. Include:
  - what you did,
  - what you expected,
  - what happened,
  - the time.

  To find the logs:
  - The service logs: tray > **Open data folder** > `data\logs`.
  - The in-car strategist's log: tray > **Show the in-car tool's log**.

  Logs contain car, track and lap details; read them before you share them.
