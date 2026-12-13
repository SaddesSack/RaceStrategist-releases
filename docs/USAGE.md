# Race Strategist — Usage

How to drive with the strategist, what it tells you, what you can ask it, and what to look at after the race.
Install and set it up first (see `INSTALLATION.md` and `SETUP_AND_CONFIGURATION.md`).

Written for version 2.03.010.

## 1. Starting and stopping the in-car strategist

The in-car strategist is the part that talks to you while you drive. iRacing doesn't start it; you do.

### Starting it

1. Make sure the gauge icon is by the clock (start Race Strategist if not).
2. Start iRacing and join your session.
3. Start the strategist, in either of two ways:
   - Press your **start/stop wheel button**, if you mapped one. The gauge icon must be running.
   - Or right-click the gauge icon > **Start live race strategist (in the car)**.
4. Get in the car. The strategist waits up to 10 minutes for you to be in the car. It greets you with your tank size
   and "Ask for fuel any time."

**How it runs.** It has no window. What it says (and what it only shows) is written to a log you can open from the
tray.

**Things to know:**
- **iRacing must be running**, or it stops with "BLOCKED".
- **One at a time:** only one in-car tool runs at once (the strategist or the practice program).
- **After a crash:** if it crashes, the gauge icon restarts it (at most 3 times in 10 minutes) and it tells you it
  has restarted.
- **"STALE":** if it reports iRacing's data as stale, close other telemetry apps (SimHub, Garage 61, overlays),
  restart iRacing, and start it again.

### Stopping it

- **From the car:** press your stop button, or say **"stop strategist"**. During a session it asks "Stop the race
  strategist? Yes or no." Say yes or press stop again. If you don't answer, it stays on.
- **From the tray:** **Stop race strategist / practice program** (it asks first during a session).
- **From the Setup page:** **Stop**, then **Yes, stop it**.

When it stops it says "Race strategist off." It saves what it learned, such as your pit-lane loss, fuel use and pace.

## 2. Talking to it

### How to ask

- **With a push-to-talk button:** hold it, say the command, release.
- **Without one:** start every phrase with **"strategist"**, for example "strategist, fuel".
- **On a wheel button:** any command can also go on a button (see `SETUP_AND_CONFIGURATION.md`).
- **When it asks you something:** just answer. Say **yes** ("yes please", "OK", "sure", "go ahead", "do it") or
  **no** ("no thanks", "skip", "not now", "leave it"). It asks again if you don't answer, then takes the safe
  default, usually no.

### What you can say

| You want | Say (any of) |
|---|---|
| Fuel and when to box | "fuel", "fuel status", "how much fuel", "when do I box", "pit window" |
| Fuel for qualifying / the race | "qualifying fuel", "race fuel", "how much fuel for the race" |
| Hear the last call again | "say again", "repeat", "what did you say" |
| Last lap time | "last lap", "lap time" |
| Laps or time left | "laps to go", "how many laps", "time left" |
| Cars around you | "nearby cars", "cars around me", "traffic report" |
| Who is in front | "who is ahead", "car in front", "next car" |
| Gaps | "gaps", "gap ahead", "gap behind", "where will I finish" |
| Where you'd rejoin after a stop | "where do I come out", "if I pit now", "rejoin position" |
| Undercut / overcut | "undercut", "overcut", "pit strategy", "who is pitting" |
| Tyres | "tyres", "tyre report", "how are my tyres", "tyre temps" |
| Wet or dry | "wet or dry", "is it raining", "is it drying", "what tyres are they on" |
| End of race | "end of race", "finish options", "last stop" |
| Incidents | "incidents", "incident points" |
| You're pitting | "box this lap", "box box", "I'm pitting" |
| Pit menu | "arm pit menu", "disarm pit menu", "test pit menu" |
| Next suggested dial change, and why | "next change", "why the change" |
| Fewer calls / full calls | "quiet" / "talk to me" |
| What it remembers / forget | "what do you remember", "forget the pit timing", "forget quiet mode", "forget everything" |
| Training | "guided setup", "coach me" |
| Help | "help", "what can I say" |
| Stop it | "stop strategist", "strategist off" |

**Tyre temperatures from your dash.** Say "tyre temps" followed by four numbers, left front first. "tyre window 80 to
95" saves a target window for the car.

## 3. The pit menu: the strategist only sets it with your yes

By default the strategist only **tells** you what to set in iRacing's pit menu. To let it set fuel and tyres for you:

1. **Test it once per car.** Parked in the pits or garage, say **"test pit menu"**. The strategist changes the fuel
   and tyre boxes, checks iRacing took them, and puts your menu back. The result is remembered for that car and
   iRacing version.
2. **Arm it for the session.** Say **"arm pit menu"**. Arming lasts for this session only. Next time, it may ask
   "Arm it again?"
3. **At each stop it asks, item by item.** From the lap before you box, for example "At the stop I recommend adding 18
   litres… Shall I set that in the pit menu? Yes or no." Nothing is set without your yes.
4. **Your own changes win.** If you change the pit menu yourself, it keeps your change and tells you.
5. **To stop it:** say "disarm pit menu".

**About fuel.** iRacing's pit menu sets the fuel to **add**. The strategist always says both the amount to add and
how much will be in the tank after the stop, so you don't mix them up.

## 4. What it tells you without being asked

### When a session starts

- **Race:** "Race session: fuel to the finish and pit calls are on."
- **Practice or qualifying:** "lap and fuel reports only, no finish calls."
- **Test or practice:** it may offer the guided setup.

### In practice and qualifying

- **Every lap:** your lap time, fuel left and laps of fuel. It warns when fuel is low or critical.
- **What it learns:** your fuel use and pace from clean laps, for this car and track.
- **When practice ends, or you return to the garage:** fuel for the sessions still to come, for example "Fuel to
  start with: qualifying 6.7 litres, the race 13.2 litres, each with a lap spare."
- **In qualifying:** parked in your box with too little fuel, it offers to add what qualifying needs.

### In the race

**Before the green:** a **pre-race check**: fuel against what the race needs, the plan, the incident limit and the
pit limiter.

**Each lap:** your lap time. Fuel figures are left out of race lap calls to keep them short; ask "fuel" any time.

**Fuel and stops:**
- the pit window ("box at the end of lap 23, in 4 laps"),
- "Box next lap",
- "Box this lap", with what to set in the pit menu.

When fuel is tight, it says how much to save a lap. When you have enough, it says so ("enough to the finish").

**Around stops:**
- where you'll rejoin,
- undercut and overcut chances,
- in the last stint, finish options.

**End of race:**
- "Two laps to go"
- "Final lap"
- "Chequered flag" (no more fuel or pit calls after that)
- If fuel was left over, how much less to start with next time.

### In every session

- **Flags:** blue, yellow, debris, warnings and black flags from race control, plus pit-lane speeding.
- **Cars around you** (5 ahead and 5 behind):
  - cars slowing, stopping, going off or into the pit lane,
  - black flags and fast repairs.

  At most a few such calls at once.
- **Pace:** your best lap, and every 5 clean laps your average against the 5 before.
- **Tyres:** tyre readings, warm-up, and how they are wearing. When the car's balance changes it gives tips, for
  example the fronts working harder, the rear stepping out under braking or sliding on exits, with a dial or driving
  suggestion such as brake bias.
- **Your dial changes, said back:** "You changed T C from 3 to 5." If it had suggested the other direction, it says
  so.
- **Weather:** rain starting or stopping, track temperature changes, rain in the forecast, and whether others are
  going to wets.
- **Incidents:** when your count goes up. It tells you when you near the event's penalty or disqualification limit.
- **Team:** messages and driver-change calls in team events.

### On screen only (not spoken)

- **Corner coaching:** where you lost time against your best lap.
- **Calls you switched off,** and the full working behind fuel figures.
- **The frame-rate check after each session.** If the voice keeps costing you frames, a note says what to do (see
  `INSTALLATION.md`).

Read these in the in-car log (tray > **Show the in-car tool's log**) or on the **Live race** page.

### How it times its calls

- **Waiting for a quiet moment:** routine calls wait up to about 10 seconds for a straight with no car alongside.
- **Dropping stale calls:** a call that is out of date by then is dropped rather than said late.
- **Lap calls:** these come a few seconds after you cross the line.

## 5. Fewer calls

- **"quiet"** keeps only the essentials:
  - box and pit-window calls,
  - fuel save and critical fuel,
  - flags and the limiter,
  - the finish,
  - tyre warnings,
  - team messages,
  - incidents,
  - answers to your own questions.

  Say **"talk to me"** for full reports again. Quiet mode is remembered for next time; "forget quiet mode" clears it.
- **Setup page > What the strategist says**: switch off whole kinds of call (nearby cars, gaps, pace, tyres,
  weather and so on). They still appear on screen.
- **Fewer calls also means less CPU**, which helps if the strategist costs you frame rate.

## 6. The web page while you race

Open http://127.0.0.1:5180 (tray > **Open Race Strategist**) on a second screen, laptop or tablet browser on this PC.
It's useful for a crew member, or for you between stints.

| Page | What's there |
|---|---|
| **Live race** | Fuel and the next stop, position and gaps, "If they pit", undercut, cars around you, timed stops, lap list, incident points, tyres with garage tips, to the flag, wet to dry, and **What the strategist said** (including lines not spoken). Saved sessions are kept for 90 days, searchable by car, track or date. |
| **Event, setup & strategy** | Your events, rules, drivers, setups, practice runs, and the pre-race plan and briefing. |
| **Practice data** | Practice sessions waiting to be filed, and datasets per car and track. |
| **Team** | Members and the PC key. |
| **Setup** | In-car tool status and stop, wheel buttons and button test, what the strategist says, what it remembers, microphone and speech, spotter. |
| **Status** | Health of each part, and the getting-started list. |
| **RaceLab** | A practice simulator, clearly labelled SYNTHETIC: run a made-up race, step through it, inject faults, request stops, and read the debrief. Nothing in RaceLab reaches iRacing. |

The Live race page needs this PC's agent key (see `SETUP_AND_CONFIGURATION.md`).

## 7. After the race

- **Reports:** each run leaves two files in `Documents\Race Strategist`:
  - `race-strategist-<date>-<time>.jsonl`: everything it measured and decided;
  - `.console.txt`: everything it said or showed.
- **Tyre report:** tray > **Tyre report from the last iRacing session** reads iRacing's newest telemetry file and
  writes a tyre report. You need telemetry recording on in iRacing (Alt+L).
- **Garage tips:** setup ideas from the race (camber, toe, pressure, balance) are saved for your next practice, and
  shown on the Live race page marked "for the next practice".
- **What it keeps for next time,** per car and track:
  - pit-lane loss,
  - fuel on the pace lap,
  - fuel use and pace,
  - the setup used,
  - your dial settings by stint.
- **Practice data:** filed by itself a few minutes after iRacing closes; it tries again after 15 minutes if it can't.
- **Saved sessions** on the Live race page let you look back at a race for 90 days.

## 8. Practice program

Tray > **Start practice program (in the car)** runs a structured practice session. It sets you tasks; say **"skip"**
or press your skip button to move to the next one. Like the strategist, it measures fuel, pace and pit stops for your
events.

## 9. Good habits

- **Do the guided setup once per car,** including **test pit menu**, before relying on the strategist in a race.
- **Run a practice session first.** Fuel and pace calls get better with clean laps on that car and track.
- **Keep telemetry recording on** in iRacing (Alt+L), so practice data and tyre reports work.
- **If iRacing stutters while it talks,** say "quiet" or switch to a Windows voice (`INSTALLATION.md`).
- **The strategist is a helper:** check its calls against what you see, especially in a race that matters to you.
  Race Strategist is not made, endorsed or supported by iRacing.com Motorsport Simulations.
