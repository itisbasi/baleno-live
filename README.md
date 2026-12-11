# Baleno Live

A phone web app that reads live engine data from a Vgate iCar Pro 2S (or another ELM327-compatible Bluetooth LE adapter), shows it as a dashboard, logs each drive, and exports trips as CSV files for analysis.

Runs in **Chrome on Android**. iPhone browsers don't support Web Bluetooth, so on an iPhone only the demo works.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (layout, styles, code) |
| `manifest.webmanifest`, `icon-*.png` | Lets Chrome install it to the home screen |
| `sw.js` | Offline cache, so it opens without mobile data |

## Put it online (free, about 5 minutes, from your laptop)

Web Bluetooth only works on an `https://` address, so the files need hosting. GitHub Pages is free:

1. Sign in at github.com → **New repository** → name it `baleno-live` → Public → Create.
2. **Add file → Upload files** → drag in every file from this folder → **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → **Save**.
4. After a minute or two the page shows your address: `https://<your-username>.github.io/baleno-live/`.
5. Open that address in Chrome on the phone → ⋮ menu → **Add to Home screen** (or **Install app**).

To update the app later, upload the new `index.html` over the old one.

## First connection

1. Plug the adapter in and switch the ignition ON (engine running is best).
2. Close Car Scanner or any other OBD app; the adapter serves one app at a time.
3. Open Baleno Live → **Connect adapter** → pick the Vgate entry in Chrome's list. Don't pair it in Android's Bluetooth settings.
4. If the list is empty: give Chrome the **Nearby devices** permission and turn Location on.
5. **Setup → Adapter** then shows the protocol and every reading your car reports.

Keep the app on screen while driving. It holds a screen wake lock while connected; if Android sends Chrome to the background, logging pauses.

Tap **Disconnect** when you park. If you forget, the app disconnects by itself after the car has stopped answering for 2 minutes, so the adapter can sleep (about 3 mA) instead of staying awake.

## Trips and CSV

A trip starts when you connect (switch this off in Setup) and is saved every 15 seconds and when you disconnect. **Trips → Share CSV** sends the file to any app, including Claude.

Columns, one row per second:

`time` (UTC ISO), `t_s`, `speed_kmh`, `rpm`, `throttle_pct`, `load_pct`, `map_kpa`, `maf_gs`, `coolant_c`, `intake_c`, `stft_pct`, `ltft_pct`, `timing_deg`, `volt_v`, `fuel_status` (SAE J1979 PID 03: 1 open loop cold, 2 closed loop, 4 open loop load/decel), `fuel_lph_est`, `kmpl_est`, `trip_km`, `trip_fuel_l_est`.

Blank cells mean the car didn't report that reading.

## How the fuel estimate works

If the car reports mass air flow (PID 10) that is used. Otherwise air mass is estimated by speed-density:

air (g/s) = MAP × displacement × rpm/120 × VE ÷ (287.05 × intake temperature in K)

fuel = air ÷ air–fuel ratio × (1 + fuel trims) × calibration, and zero during deceleration fuel cut-off.

It's an estimate. Calibrate it with one fill-to-fill test (Setup → Fuel estimate → Calibration = pump litres ÷ app litres).

## Limits

- Generic OBD2 engine data only. ABS, airbag and gearbox computers aren't read.
- Fault codes are read-only. The app never clears them.
- Not every car reports every reading. Tiles the car doesn't report are greyed out.
