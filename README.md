# Dragon Academy: The Vigilance Trial
A browser-based gamified PVT with original Night Fury-inspired SVG artwork. Open index.html or deploy the four source files to GitHub Pages. Desktop keyboard required. Practice five attempts, then complete a 180-second formal session. Press Space only when the stationary blue orb appears. No early game over.

## Measurement
Uniform 1000–3000 ms waiting time after fixed 1100 ms feedback. RT uses performance.now() at the animation-frame stimulus update and key handler; physical display and keyboard latency are not calibrated. A pending stimulus may finish after the 180-second deadline; no new stimulus begins after it. Early presses terminate that attempt; anticipations are RT <100 ms, normal 100–<500 ms, lapses >=500 ms, omissions after 2000 ms. Omission RT is blank. Practice excluded. Held-key repeats ignored; hidden tabs cancel the session.

Seven metrics: mean reciprocal valid RT, mean reciprocal non-lapse RT, P90–P10 reciprocal RT (linear interpolation), pre-stimulus false presses / presented stimuli, lapse count and percentage of valid RTs, mean reciprocal fastest and slowest 10% (ceil sample size). Valid RT includes normal and lapse responses. Assignment's >=500 ms boundary takes precedence over lecture's >500 ms. Anticipations are separately reported, not included in the lecture's pre-stimulus False RT numerator. All time fields in CSV are milliseconds relative to session start except delay and RT. Game score/ranks are not clinical metrics. Data stays local.

## Deployment
Upload index.html, style.css, pvt.js, game.js, README.md to repository root. Settings > Pages > Deploy from a branch > main > /(root) > Save.

V1.4: normal responses earn max(1, round(100 × (500 − RT_ms) / 400)) points; all other outcomes earn zero and trigger the same shield-break and knockback feedback after contact. For early presses the feedback orb is not a measured stimulus. CSV includes per-trial points.

V1.6: green SUCCESS +points or red FAILED +0 above the trainee during feedback only; static red-hot staff replaces the torch. V1.5 impact animations and timing retained.

V2.0: The dragon opens its mouth in the same animation-frame callback as orb onset, stays open through feedback, and closes before the next trial. No anticipatory mouth movement.

V2.6: final score = base score + 20 × best combo; character awards and certificate animation after formal completion. CSV remains trial-level.

V2.7: removed overhead SUCCESS/FAILED text; existing animation, HUD and scoring retained.

## V2.8
English welcome instructions, centered medal with five helmet rank indicators, and one-time viewport-triggered certification animation (with skip and reduced-motion support).

V2.9: Early presses break the shield without an orb or dragon mouth movement. Feedback audio is always enabled, subject to browser/device audio settings.
