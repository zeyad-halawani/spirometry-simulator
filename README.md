# Spirometry Simulator (v2)

Offline teaching tool for family medicine residents (National Guard Hospital, Medina). It is a **simulation**. It is not a spirometer and not for clinical decisions.

v2 adds a clinic session: 3 L syringe check, BTPS, mouthpiece and filter, up to eight coached trials, a printout (trial table, best values, grades, BEV, FET, time to PEF), and next-step decisions that follow SINA 2024, GOLD, and ATS/ERS. Quiet breathing on the setup screen uses the MIT-licensed rslab tidal model (see Credits).

Open `index.html`. The page is one file: CSS and JavaScript are inside it. It does not need the internet, a build step, or an account.

## Open it on a computer

1. Copy this folder anywhere (`index.html`, this README, and the optional `manifest.webmanifest` and `sw.js`).
2. Double-click `index.html`, or drag it into Chrome, Edge, or Firefox.
3. The address will start with `file://`. That is expected.

You do not need to run `node build.js`. That script only rebuilds `index.html` if you edit the files in `src/`.

## Open it on a phone

1. Copy the same folder to the phone (USB, Bluetooth, or a shared drive — the hospital network does not need the public internet).
2. Open `index.html` in Chrome or Safari.
3. The layout is meant for a narrow screen. Turn the phone upright. Buttons are large on purpose.

Optional: if someone serves the folder on a computer with `python3 -m http.server` and the phone can reach that address, the same file also works over `http://`. A service worker then caches it. The page does not require that.

## Microphone drill

**Perform → Blow** (or the candle card on the home screen) is a coaching game: eight candles go out while a **simulated** curve is drawn.

- **file:// usually blocks the microphone.** Browsers treat a disk file as an insecure page, so `getUserMedia` is missing or denied. Use **Press and hold**.
- If the page is opened from `http://localhost` (or https), **Try the microphone** can listen. It only detects that you are blowing. It does **not** measure litres.
- Deny the permission and the press-and-hold button still works.
- Speech (“Speak”) uses a voice already installed on the device. If there is no Arabic voice, the Arabic line stays on the screen.

## What is inside

- Performing the test: indications, situations that raise risk, preparation, withholding times, a bilingual coaching script, the candle drill, and salbutamol 400 mcg at 10–15 minutes.
- Quality (ATS/ERS 2019): acceptability, repeatability within 150 mL, grades A–F, picture examples, a spot-the-error round, and a grading drill.
- Flow-volume and volume-time curves drawn from numbers: normal, scooped obstruction, narrow-tall restriction, mixed, fixed and variable upper-airway patterns, poor effort. A dashed educational predicted loop sits behind them.
- Interpretation: LLN versus the GOLD 0.70 ratio, z-score severity, both bronchodilator rules, and 16 fictional cases (asthma with a bronchodilator response, the 2022 rule versus the older 12% and 200 mL rule, COPD GOLD 1–4, restriction, mixed, PRISm, poor effort, upper airway, and young/old discordance).
- A scored quiz in `localStorage` on this device only. There is no login, course, or certificate.
- English / Arabic. Arabic turns the chrome right-to-left. Curves stay in the usual left-to-right scientific layout. FEV1, FVC, and similar names stay in Latin letters.

## Predicted numbers

Labelled **for education only**. They are an original adult curve (about 18–90 years, height², sex, a constant coefficient of variation, z-score with L = 1). They are **not** GLI-2012 and **not** GLI Global.

Official GLI lookup tables are published by the European Respiratory Society under **CC BY-NC**, which does not allow commercial use without permission, so those tables are not in this file. There is no ethnicity adjustment. GLI-2012 also has no Saudi-specific equation. Do not paste these numbers into a patient chart.

## Credits

The in-app **Credits** tab lists every source that was reviewed, its licence, whether commercial use is allowed, and whether any of it was reused. Society statements (ATS/ERS 2019, ATS/ERS 2022, GOLD 2024/2025, GINA) are paraphrased, not copied word for word.

## Not included (ideas for a later version)

- Official GLI-2012 or GLI Global numbers, only if a licence allows the way the hospital will use them.
- A Middle Eastern reference set (for example published Jordanian equations) under a licence that allows reuse.
- Children.
- A real volume calibration. The microphone must stay a game.
- Recorded Arabic audio that does not depend on the phone’s voices.
- DLCO and lung-volume teaching.
- Three live blows that the app grades A–F from the user’s own session.
