# AeroRide

Speed-aware resistance control for the **Elite Suito** (Web Bluetooth / FTMS). Single file, no build step.

You set a **base resistance %** (easy spinning). AeroRide adds a small, capped extra as the trainer's **wheel speed** rises (see *Aero strength explained*). Easy at tempo, but heavier in a sprint so you can't spin out. It also shows and records a **virtual road speed** calculated from your power (display and ride file only; it doesn't change resistance). **This is not ERG** – the app never targets a power.

## Open it
- Double-click `index.html` (opens from `file://`), **or** run `npx serve` in this folder and open the localhost URL.
- Use **Chrome or Edge on desktop** (Windows). Firefox/Safari have no Web Bluetooth.
- Keep the tab visible/unminimised while riding; the control loop runs in a Web Worker to resist background throttling, but Windows can still suspend BLE for minimised windows.

## Layout
The app has five pages (tabs under the header). The header (connect buttons, ride timer, Finish & Save) is on every page.
- **Workout** (opens by default): load a .FIT workout, current step + countdown + set dots, a big **lap average power** with a gauge against the target, the workout profile, quick stats and the lap table.
- **Live**: big power / cadence / speed / HR / resistance tiles.
- **Controls**: base resistance, aero strength, headwind, mass, CdA, Crr.
- **Service**: health check, device/firmware/battery info, spin-down, zero offset.
- **Debug log**: every Bluetooth write and response.

## iPad
The layout adapts to iPad in both orientations (compact header, step + lap-average side by side, 44 px touch targets, no zoom on input focus). While the ride timer runs, the screen is kept awake via the Wake Lock API when the browser supports it.

**Battery:** the screen is the main drain, so keep brightness low indoors (or charge while riding). The app itself saves power by only redrawing what changed: numbers update only when their value changes, only the page you're looking at is refreshed, the workout profile redraws only when its marker moves a pixel, and there are no blur effects or constantly running animations.

**Bluetooth on iPad:** Safari and Chrome on iPad cannot use Bluetooth from web pages (Apple restriction), so the Connect buttons won't work there. Use a browser that supports Web Bluetooth, such as **Bluefy** (App Store). Not tested on a real iPad yet.
- An iPad can't open a local `index.html` with scripts from the Files app, so host the file at a URL (e.g. GitHub Pages, or `npx serve` on your PC and open `http://<pc-ip>:3000` — note Web Bluetooth needs https or localhost, so a hosted https URL is the reliable route).
- Finished rides download to Files → Downloads; a **Share / Save to Files** button also appears so you can send the .FIT straight to Strava or Files.
- When loading a workout on iOS, the file picker shows all files (iOS greys out `.fit` if filtered).

## Aero strength explained
The Suito's resistance % is the strength of its magnetic brake, and that brake already gets heavier on its own as the flywheel spins faster (a fixed % feels harder in a bigger gear or at higher cadence). So AeroRide adds only a small, **capped, linear** extra on top, driven by the **trainer's wheel speed** (gear × cadence):

`extra = Aero strength × (wheel km/h − Starts above) / (50 − Starts above)`, limited to **Max extra**, 0 below *Starts above*.

Defaults: Aero strength 10, Starts above 30 km/h, Max extra +15 % → base 6 gives 6 % at 25 km/h, 9 % at 35, 14 % at 45, 19 % at 55, max 21 %.

Why not the original design: the first version raised resistance with *virtual speed calculated from power* (× speed²). That is a feedback loop — more resistance → more watts at the same cadence → higher virtual speed → more resistance — so in sprints it kept climbing until you were grinding. Following wheel speed can't feed back like that (more resistance only slows your cadence). The old behaviour was removed (2026-12-02). If the trainer sends no wheel speed, the aero extra is 0 and you ride on base only.

## Service page
- **Health check** – one tap: trainer/power-meter data rates, wheel speed present, last resistance command result, resistance range, battery levels (incl. HR strap), trainer vs crank power (30 s).
- **Devices** – name, manufacturer, model, firmware/hardware/software version, serial, battery and live data rate for the trainer, power meter and HR strap (read from the standard Bluetooth Device Information and Battery services, when the device provides them). Firmware itself must be updated in Elite's My E-Training app / the Magene app.
- **Trainer spin-down** – uses the standard FTMS spin-down command; follow the on-screen prompts (target speed, then "stop pedalling"). Resistance control pauses while it runs. If the Suito refuses it over Bluetooth, use My E-Training. Not yet tested on a real Suito.
- **Power meter zero offset** – standard Cycling Power "start offset compensation"; crank vertical, no weight on the pedals.

## Accuracy notes
- Lap power and cadence are time-weighted at 4 Hz from the crank power meter; timed steps end exactly on their planned length (the leftover part of a tick goes to the next step).
- The .FIT lap power / cadence / duration are written exactly as shown on screen; records are per-second averages.
- Average cadence (screen and .FIT) excludes time spent not pedalling (0 rpm).
- Crank cadence restarts cleanly after pauses longer than 4 s (the power meter's crank clock wraps every 64 s).

## Lock screen & auto-reconnect
- **🔒 Lock** (header, next to the timer) covers the whole screen so sweat drops and accidental taps can't press anything, scroll, or pull-to-refresh. The dashboard stays visible and keeps updating. To unlock, **press and hold the pill at the bottom for 1.5 s**. Keyboard shortcuts are blocked while locked. Pull-to-refresh/bounce is disabled everywhere, even when unlocked.
- **Auto-reconnect**: if the HR strap, power meter or trainer drops mid-ride, AeroRide reconnects on its own without the device picker (retries every 1 s, slowing to every 10 s, until it's back). The button shows "retrying…"; tap it to stop trying. The trainer re-requests control and resumes resistance automatically; the ride timer and laps keep going. Disconnecting on purpose never triggers it.

## Capture planner
The **Capture** tab is where you plan photos/videos for a workout before you ride; once you press *Start workout* it's fully automatic.
- **Rules** apply across the workout: what (📸 photo, 🎥 video of N s, or both) · when (start / middle / end of lap, N s into the lap, N s before it ends) · which laps (every lap, work intervals, recovery, warm-up & cool-down, final set only, or laps with a specific name). Presets: photo at every lap start, video mid every interval, last 10 s of every interval, final set.
- **Timeline**: tap an empty spot on the workout graph to add a custom point (choose photo/video/both above the graph), drag it to adjust, tap it to change type, video length or delete. Blue markers come from rules, yellow ones are custom. Points are stored as "lap + seconds into the lap", so skipping a lap simply drops that lap's points.
- **Overlay**: tick which stats are burned in (step & set, time left, ride time, power, lap avg power coloured vs target, target, target gauge, cadence, lap avg cadence, HR, resistance, speed, mini workout profile), position, landscape 16:9 or portrait 9:16 (Stories), default video length, and an on-screen 3-2-1 countdown. The preview uses the same drawing code that will go over the camera image.
- Plans are saved per workout (by name); *Use these rules for new workouts* makes them the default.
- **Recording**: the camera switches on when you tap *Start workout* (that tap lets the iPad ask for camera permission before you ride) and stays on until the workout ends. Photos are 1280×720 JPEGs (720×1280 in portrait) and videos are MP4 (WebM on browsers without MP4) at ~4 Mbit/s, both with the overlay burned in. If the browser can't burn the overlay into video, it records the plain camera and logs it; if it can't record video at all, it takes a photo instead.
- **Saving**: everything is kept inside AeroRide on the device (IndexedDB), so a refresh doesn't lose it. When the workout ends, a banner offers **Save to device** — one tap opens the iPad share sheet: *Save N items* puts them in Photos, or *Save to Files*. Capture → **Photos & videos** shows them all with Save/Delete per item, *Save all*, *Clear*, and a *Snap now* button. iPadOS doesn't let a web page save to Photos without that one tap.

## Power zones
Controls → **Power zones**: 7 standard zones by default (% of FTP: Recovery <56, Endurance 56–75, Tempo 76–90, Threshold 91–105, VO2max 106–120, Anaerobic 121–150, Neuromuscular 151+). Rename them, change the boundaries and colours, add/remove zones, or switch to absolute watts. They colour the workout graph (with a legend), the step chip ("Z5 VO2max"), the capture timeline and the overlay's mini profile, using each step's target midpoint. Saved on the device (survive refreshes); changing FTP on the Workout page moves %-based zones with it.

## Camera source
Capture → **Camera**: front camera, rear camera, any external/USB camera the browser can see (*Find external cameras*), or "Insta360 / GoPro / other camera recording on its own". **Test camera** shows the live feed with your overlay and checks whether this browser can record video and burn the overlay in. Insta360 can't be controlled from a web page: either use its USB webcam mode (if the iPad browser accepts it) or let it record the whole ride while AeroRide runs the capture plan; adding the overlay to its footage after the ride is planned, not built.

## "No response to op 0x04" (trainer not confirming resistance)
Each resistance command (FTMS op 0x04) normally gets a confirmation from the trainer. If one goes missing, AeroRide now:
1. checks the resistance level the trainer itself reports in its data stream — if it matches, the command worked and only the confirmation was lost; after two of those it stops waiting for confirmations (updates every ~0.8 s instead of 3 s+), shown in Service → Health check;
2. otherwise re-subscribes to the trainer's replies, re-requests control, restarts and retries;
3. if it still gets nothing twice, shows one banner with **Reconnect**. If it keeps happening: power-cycle the Suito and make sure no other app (Zwift, My E-Training, phone apps) is connected to it.

## Ride files (no more lost rides)
**Finish & Save** now stores the ride inside AeroRide on the device *first* (Workout → **Ride files**), and only then clears the recording. On iPad it no longer relies on an automatic download (Bluefy can silently ignore those): the banner's **Save .FIT** button, or the same button in Ride files, opens the share sheet — *Save to Files* or Strava. Rides stay in the list until you delete them (deleting one that was never saved asks first). The ride in progress is backed up every 10 s and instantly whenever the page is hidden (refresh, app switch, closing the tab), plus a kept **version every 5 min** (last 6). After a refresh or crash AeroRide shows **Resume ride**: the recording, timer, laps and workout position (and the capture plan) come back, you reconnect your devices and tap Resume. Earlier versions can be restored from Ride files.

## Suito prep (once)
1. Update firmware with Elite's **Upgrado** app.
2. Spindown-calibrate in **myETraining**.
3. **Close Zwift / TPV / myETraining / any app** holding the trainer – only one app can connect.
4. Make sure Windows Bluetooth is on.

## Using it
1. **Connect Trainer** → pick the Suito. Debug log should show `0x01` replies to `0x00` (Request Control), `0x07` (Start) and `0x04` (Set Resistance).
2. Optional: **Connect Power Meter** (any BLE Cycling Power device – pedals, crank, hub). While connected, its power and cadence **override** the trainer's. Falls back to the trainer if it drops out. (The Service page's health check still compares trainer vs crank power over the last 30 s.)
3. Optional: **Connect HR** (any BLE heart-rate strap/watch broadcasting HR). Its battery % shows under the heart-rate number on Live and Workout (or "strap doesn't report battery" if it has no Bluetooth battery service).
4. Press **Start** on the ride timer to begin recording. Pause/Resume works.
5. **Finish & Save .FIT** stops the ride and downloads `AeroRide_<date>_<time>.fit` (1 Hz records: power, cadence, HR, virtual speed, virtual distance; plus lap/session/activity summary, sport = indoor cycling). Upload it to Strava, Garmin Connect, TrainingPeaks, etc. If you press *Stop & Disconnect* first, a banner offers the save. Closing the tab with an unsaved ride triggers a browser warning.

## Structured workouts (.FIT)
Workout lap power, the target gauge and the recorded ride power use the **crank power meter** whenever it is sending (badge "crank PM"); they fall back to trainer power only if the meter is not connected or goes silent (badge "trainer").

Use **Workout (.FIT file)** to load a FIT *workout* file (from TrainingPeaks, Garmin Connect, Intervals.icu, TrainerRoad exports, etc.). Repeats are expanded into individual steps/laps automatically. Set your **FTP** if the file uses %FTP targets.
- **Start workout** also starts the ride timer/recording. It advances step by step on its own (beeps at the step change and for the last 3 s); open-ended steps wait for **Next lap**. **Skip to next lap** (big button under the countdown, the *Skip ⏭* toolbar button, or the **N** key) ends the current step early and starts the next one; the partial step is saved as a lap and marked *skipped* in the lap table. Double taps within 1 s are ignored.
- Live tiles: current step, time left, power target (the **midpoint** of the step's power range, e.g. 343–419 W → 381 W, with your difference from it; colour shows ▲ above / ✔ inside / ▼ below the range), **this lap's average power**, **last lap's average power**, **sets** (e.g. 3 / 8, 5 to go), and workout time left. A lap table lists duration, average power and target hit/miss.
- Each workout step is saved as a **lap in the exported .FIT**. The workout only *tracks* power; it never sets resistance (you still set base/aero).
- Duration types supported: time, distance (virtual), open. Heart-rate/calorie-based steps are treated as open (use Next lap).

## Bluetooth buttons greyed out / not working
The Connect buttons need **Web Bluetooth**: open `index.html` in **Google Chrome or Microsoft Edge on Windows**. Firefox, Safari and in-app/embedded previews don't have it. The red banner at the top says so when it's missing.

## Tuning
- **Base %** – resistance when you're soft-pedalling. ↑/↓ keys = ±1 %.
- **Aero strength / Starts above / Max extra** – see *Aero strength explained*. Grinding in sprints → lower Aero strength or Max extra; spinning out → raise them.
- **Headwind** is added to wheel speed for the aero extra (more resistance at the same speed). **Mass** (rider+bike), **CdA** and **Crr** only shape the virtual speed shown on Live and saved to the ride file. Its response is fixed (inertia scale 0.35: about 2 s to follow a jump from 200 W to 700 W).
- Rate limits: +20 %/s up, −10 %/s down. Commands go out at most every 250 ms, only if changed ≥ 0.5 %, plus a 2 s keep-alive.

## Safety
Resistance is always clamped 0–100 %. If **no power data for 3 s**, the virtual speed freezes and a "NO POWER" badge shows; resistance is unaffected. If **no wheel speed for 3 s**, the aero extra drops to 0 (base only). *Stop & Disconnect* sends the base resistance first.

## Troubleshooting
- **Picker shows no Suito / connect fails** – trainer is busy in another app, asleep (spin the pedals), or out of range. Close other apps, wake it, retry. Windows: toggle Bluetooth off/on.
- **"Web Bluetooth not available"** – use Chrome/Edge desktop, from `file://` or `localhost`/https.
- **Resistance doesn't change** – check the debug log. `0x05` = control not permitted (the app re-requests control and retries). 
- **Encoding fallback** – resistance is first sent as sint16 (0.1 resolution, scaled to the range read from `0x2AD6`). If the trainer answers `0x03 invalid parameter`, AeroRide switches automatically to uint8 (0–100) and logs it; the current encoding shows next to "last sent". Reload to reset to sint16.
- **Disconnected mid-ride** – a banner keeps the last data; click **Reconnect** (no picker needed). The recording continues from the timer.
- **Power looks doubled/odd** – if you connected a power meter, that's the source now; disconnect it to use the trainer's own power.
- **FIT upload rejected** – the file contains virtual speed/distance; if a service complains, tell me which one and the error text.
