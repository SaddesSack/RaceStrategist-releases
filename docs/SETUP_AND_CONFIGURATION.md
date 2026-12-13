# Race Strategist — Setup and Configuration

This guide walks you through everything you need to set up once, after installing (see `INSTALLATION.md`). For how
to drive with the strategist, see `USAGE.md`.

Written for version 2.03.010.

## The short version

**The getting-started list.** Start Race Strategist (desktop icon or Start menu). Its page opens at
http://127.0.0.1:5180. The **Status** page has a **Getting started** list that ticks steps off by itself as you do
them, in this order:

1. Create your account on this PC.
2. Make this PC's agent key. This step is not on the list yet, but you need it.
3. Upload a photo of your wheel and place its buttons.
4. Check the microphone and speech.
5. Put the strategist's commands on wheel buttons.
6. Add your iRacing member ID, if an event asks for it.
7. VR only: add the strategist's panel to OpenKneeboard.
8. Run the guided setup in an iRacing test session.

**Before a race.** Create an event and its plan. This is optional for a quick race, needed for team events and long
races.

Each step is explained below.

## 1. The gauge icon (tray menu)

Race Strategist lives in the taskbar notification area, by the clock, as a gauge icon. Right-click it for the menu:

| Item | What it does |
|---|---|
| **Open Race Strategist** | Opens the web page (http://127.0.0.1:5180). |
| Show control window | A small window with Start, Stop, Open in browser and Logs. |
| Open team page when starting | On by default. Turn it off ("race mode") so no browser tab opens, saving graphics memory. |
| Start service / Stop service | Starts or stops the part that serves the page and keeps your data. |
| Scan iRacing content (tracks and cars) | Fills the track and car lists on the Event page from your iRacing installation. |
| Speech output | Which audio device the strategist speaks on (Windows default, or a device), and **Test speech**. |
| Voice | Choose the strategist's voice: natural (neural) voices by accent and gender, or **Windows voices**. |
| Setup page (versions, buttons, voice) | Opens the Setup page. |
| Set up wheel buttons and voice (console) | A console that maps the six main buttons (push to talk, fuel report, say again, skip task, last lap time, stop) and tests your voice. |
| Start live race strategist (in the car) | Starts the in-car strategist. |
| Guided setup and training (in a test session) | Starts the in-car strategist in guided mode (section 8). |
| Start practice program (in the car) | Starts the practice program. |
| Stop race strategist / practice program | Stops it (asks first during a session). |
| Show the in-car tool's log | Opens the latest in-car log in Notepad. |
| Tyre report from the last iRacing session | Writes a tyre report from iRacing's last telemetry file. |
| Send practice data and setups to the team | Files your practice laps and setups now (it also happens by itself after iRacing closes). |
| Record performance log (10 minutes) | Records a performance log for troubleshooting. |
| Open data folder | Opens `%LOCALAPPDATA%\RaceStrategist`. |
| Check for updates / Check for updates automatically | See `INSTALLATION.md`. |
| Exit | Closes the icon; asks whether to stop the service too. |

## 2. Create your account

Open the **Team** page. The first visit shows **First-run setup**:

1. Fill in:
   - a user name,
   - a display name,
   - a team name (default "My team"),
   - a password of at least 10 characters.
2. Press **Create owner**.

This works only on the PC that runs Race Strategist, and only once. The account stays on this PC; nothing is sent
anywhere. After that, the Team page asks you to sign in. Every page except Status and Setup needs you to be signed in.

**Other drivers.** If other people drive with you on this PC, add them under **Add a member**:
- a user name,
- a display name,
- a password,
- their home time zone.

Each member can be disabled, have their password reset, or be deleted. A solo driver needs no members.

## 3. Make this PC's agent key

The in-car strategist uses a key to send its live data, practice laps and iRacing content to the page. Without it
you lose three things:
- the **Live race** page stays empty,
- practice data isn't filed,
- **Scan iRacing content** answers "NEEDS_AGENT_KEY".

The Status page shows "This PC has no agent key yet" until you make one.

1. On the **Team** page, open **Make a key by hand** and press **Create agent key**. The key is shown once; copy it.
2. In PowerShell, run (paste your key in place of `<KEY>`):

   ```powershell
   & "$env:LOCALAPPDATA\Programs\RaceStrategist\agent.ps1" set-agent-key --key <KEY>
   ```

   The key is stored encrypted for your Windows user.

One key is all this PC needs.

## 4. Your wheel: photo and buttons (Setup page)

The **Setup** page works without signing in, on this PC only.

### Wheel map

1. Pick your wheel under **Device**, and your car.
2. **Add a photo of** your wheel: PNG, JPEG or WebP, up to 10 MB, taken from the front.
3. Press **Edit**, then **Place button**, and press each button on the wheel (or pick it from the list) to place it
   on the photo. You can group buttons (**Place group**) and note what other software uses (**Other software**).
4. **Save**.

**Views and options:**
- **Now in iRacing** shows what iRacing has on each button.
- **Suggested layout** shows a recommended layout. **Suggested standard layout** offers Endurance and Sprint layouts.
- **Say each button when pressed** makes the strategist name each button as you press it, which is handy when
  learning a new wheel.

Nothing in iRacing is changed by the wheel map.

### Commands on wheel buttons

Under **Commands to map to the wheel**:

1. **How voice commands start**:
   - **Automatic**,
   - **Wake word**: you start every phrase with "strategist …",
   - **Talk button only**.

   With a push-to-talk button mapped, you hold it while you speak.
2. For each command, press **Map** (or **Change**), then press the wheel button within 20 seconds. Esc cancels;
   **Clear** removes it. If iRacing already uses that button, you can **Choose another button** or **Use it anyway**.
3. **Suggest free buttons** proposes buttons iRacing doesn't use; **Use these** accepts them.
4. The **Button test** grid lights up as you press buttons, so you can check them.

**The most useful commands to put on buttons:**
- **Push to talk** (hold while you speak). The most important one.
- **Fuel report and when to box**.
- **Say again**.
- **Box this lap**.
- **Gaps ahead and behind**.
- **Where I rejoin if I pit this lap**.
- **Tyre report**.
- **Be quiet (only stops and warnings)**.
- **Start or stop the race strategist**. This one also *starts* the strategist from the wheel while the gauge icon
  is running.

**Other commands** (31 in all), by group:
- **Car controls and laps:** last lap time, laps and time to go.
- **Fuel and incidents:** qualifying and race fuel, incident points.
- **Cars around you:** cars around you, who is ahead, undercut/overcut.
- **Pit menu:** arm, disarm and test the pit menu.
- **Conditions:** wet or dry, end of race.
- **Dial changes:** next car control change, and why.
- **Setup and memory:** guided setup, what the strategist remembers, forget.
- **Voice:** full reports again, help.

The guided setup (section 8) can also do this for you in the car, one command at a time.

## 5. Microphone, speech and voice

### Listening (your voice)

- The strategist listens on the **Windows default recording device**. Set your headset as the default in Windows
  Settings > System > Sound > Input.
- It needs Windows' **English (United States) speech recognition**: Settings > Time & language > Language & region >
  add English (United States), with "Speech recognition".
- The **Microphone and speech** card on the Setup page shows:
  - the microphone found,
  - whether speech recognition is ready, and its minimum confidence,
  - where the strategist speaks,
  - the voices available.

  Press **Check again** after changing something.

### Speaking (its voice)

- **Which device it speaks on:** tray > **Speech output**. Pick your headset, or the Windows default, and use **Test
  speech**.
- **Which voice:** tray > **Voice**.
  - The natural (neural) voices sound best; the default is Isabella (British).
  - The **Windows voices** use much less CPU and memory. Choose one if the strategist costs you frame rate (see
    `INSTALLATION.md`, "Effects on your PC").
- **Volume:** there is no volume control in Race Strategist. Use the Windows volume mixer for the app, or your headset.

### Names

On the Setup page:
- **Strategist name**: what the strategist is called, for example Ann for a female voice or Charles for a male voice.
- **Call me**: what it calls you.

Press **Save**.

### Spotter (optional)

**Spotter on** on the Setup page adds a separate spotter voice (default George, British) for cars alongside. It stays
quiet if iRacing's own spotter is talking.

## 6. What the strategist talks about

On the Setup page, **What the strategist says** has a switch for each kind of call:
- nearby cars,
- laps,
- gaps,
- pace,
- tyres,
- pit and undercut,
- incidents,
- weather,
- flags.

Calls you switch off are not spoken, but still appear in the report and on the Live race page. Box, fuel and limit
calls can't be switched off.

**Remembered** lists what the strategist has learned about you and your cars (tests, choices, quiet mode), with
**Forget** and **Forget all**.

## 7. iRacing member ID and event rules

- **Member ID:** the strategist reads your iRacing member ID while you drive. If an event asks for it, add it to your
  driver in that event. It is your **Customer ID** on your iRacing account page.
- **Incident limits:** the strategist uses iRacing's limit when the session has one. For your own limits, fill in
  the event's **Incident points** fields:
  - **Disqualification limit (team total)**,
  - **First penalty at**,
  - **Then a penalty every**,
  - **Penalty**.

  Incidents are always counted.

## 8. Guided setup and training (in the car)

Do this once, in an iRacing **Test Drive** with your usual car and track.

1. Start iRacing, choose Test Drive, and get in the car.
2. Right-click the gauge icon > **Guided setup and training (in a test session)**. You can also say "guided setup"
   when the strategist is running.
3. The strategist asks before each part. Answer:
   - **"yes"**, "OK" or "sure" to start it,
   - **"no"** or "skip" to leave it for later.

| Part | What happens |
|---|---|
| **Wheel buttons** | It tells you which buttons are free; you press the one you want for each command (talk, fuel, repeat, box this lap, gaps, pit rejoin, tyres, quiet, stop). |
| **Voice check** | You say each command, such as "fuel status", and it checks it understood you. |
| **Pit menu** | Parked in the pits, it tests setting fuel and tyres in iRacing's pit menu, then puts your menu back. This tells it whether it can set the pit menu in this car. |
| **Pit-stop timing** | After two clean laps, you do a fuel stop, a tyre stop and a combined stop; it measures them and the time lost in the pit lane. |
| **Practice race** | A short race with a simulated strategy, so you hear the calls. |

Your progress is kept between runs. The Status page shows how many of the 5 parts are done.

## 9. VR: the panel in your headset

The in-car strategist serves a small panel on your PC: fuel, the next stop, questions and recent calls. In VR,
OpenKneeboard shows it in the headset.

1. Install **OpenKneeboard** (free, openkneeboard.com).
2. With the in-car strategist running, check the panel in a normal browser: http://127.0.0.1:5182/.
3. In OpenKneeboard: **Settings > Tabs > Add a tab > Web Dashboard**, address `http://127.0.0.1:5182/`.
   - To have the tab load before the strategist starts, use `http://127.0.0.1:5180/overlay.html` instead.
4. Bind a spare button in OpenKneeboard's Input settings to show and hide it.
5. Place and size the panel in the headset.

**Options** you can add to the address, for example `http://127.0.0.1:5182/?scale=1.3&calls=0`:
- `scale` makes the text bigger,
- `calls=0` hides the recent calls,
- `bg=0` makes it fully transparent.

To see the panel without iRacing (sample values), run:

```powershell
& "$env:LOCALAPPDATA\Programs\RaceStrategist\agent.ps1" overlay-demo
```

Press Q to stop the demo.

The panel shows car numbers only, never other drivers' names. More detail is in `VR_OVERLAY.md`.

## 10. Before a race: event, setup and plan

For a quick race you can just get in the car: the strategist works out fuel from your laps. For a long or team race,
set up an event on the **Event, setup & strategy** page.

1. **Create the event.** Enter a **New event name**, choose **Solo** or **Team**, then **Create event**.
   - **Set-up guide** opens a step-by-step panel.
   - Fields shaded red, and the list **Missing inputs before a reliable strategy**, show what still needs filling in.
2. **Drivers.**
   - Solo: **Add me as the driver**.
   - Team: pick members (they must exist on the Team page) and **Add driver**.
3. **Setups.**
   - Pick one **From the iRacing setups folder**: setups arrive after practice, when iRacing closes.
   - Or **import a file** (`.html`, `.htm`, `.txt`, `.json`). An `.sto` file is stored but not read.
   - Then **Select as baseline**, and **Driver confirms loaded** when it is in the car.
4. **Pit timing.** The pit fields (pit-lane loss, stationary time, fuel rate, tyre change time, driver change time)
   fill in from practice. The guided setup's pit-stop timing is the easiest way to measure them.
5. **Practice data.**
   - Turn on iRacing's telemetry recording (Alt+L in the car). A few minutes after iRacing closes, your practice laps
     and setups are filed by themselves.
   - The **Practice data** page lists **New practice sessions** to file, and **Datasets** per car and track that
     events use.
   - You can also add practice runs by hand (laps CSV).
6. **The plan.** Under **Pre-race strategy**, press **Compute plan & briefing**. For a team, then press **Publish as
   team plan**.

## 11. Files and settings (for reference)

Everything lives in `%LOCALAPPDATA%\RaceStrategist` (tray > **Open data folder**). You normally change these through
the page and the tray, not by hand.

| File | Holds |
|---|---|
| `config\tray.json` | The tray options: open the page on start, check for updates. |
| `config\appsettings.Local.json` | The page's address (default `http://127.0.0.1:5180`). |
| `controls.json` | Your wheel buttons and voice-command mode. |
| `speech.json` | Your chosen voice. |
| `guided-setup.json` | Which guided-setup parts are done. |
| `pronunciations.txt` | How the strategist pronounces names. |
| `data\` | Your account, events, plans, practice data and logs. |

To back up, stop the service (tray > **Stop service**) and copy the folder.

**Start with Windows.** The installer offers "Start Race Strategist (tray icon only) when Windows starts". To change
it later, add or remove the Race Strategist shortcut in your Startup folder: press Win+R and type `shell:startup`.
