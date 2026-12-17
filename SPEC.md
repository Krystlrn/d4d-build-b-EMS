# Build B specification: EMS · Vascular Weather

## Overview

The Display is a living diagram of the vascular system for the Madison College EMT program: branching arteries and veins joined by capillaries, with yellow blood cells flowing from artery to vein. Live weather for Madison, WI changes how the body responds. Cold narrows the vessels and heat dilates them, cloud cover lays a silver hatch over the network, wind shears it sideways, and UV adds overhead glare. Together the four inputs set one agitation level that drives the heart rate and blood flow. Two hero effects change the vessels themselves: Soften blurs them under cloud, and Glow lights them in sunlight.

The Display is a Planar SLE65 65-inch commercial panel mounted portrait at 2160 × 3840 (Ultra HD). Reference frames are designed at 1080 × 1920 and exported at 2×, and `sketch.js` draws at the full 2160 × 3840. One Mac mini (M4) runs the Display and the touchscreen, each in its own full-screen browser window.

[Figma project file](https://www.figma.com/design/GtbedTdfOreeGXvOriJLDq/D4D-Build-B?node-id=0-1&t=yJ43IGbEMUjVHDKi-1)

## Inputs

All five inputs come from one Open-Meteo request for Madison, WI (43.07°N, 89.40°W), polled every 15 minutes. Values outside the design range hold at the nearest end.

| Input | Open-Meteo variable | Unit | Range you design for | How often it updates |
|---|---|---|---|---|
| Temperature | `temperature_2m` | °F (`temperature_unit=fahrenheit`) | 0 to 96 | Every 15 minutes |
| Cloud cover | `cloud_cover` | % | 0 to 100 | Every 15 minutes |
| Wind speed | `wind_speed_10m` | mph (`wind_speed_unit=mph`) | 0 to 45 | Every 15 minutes |
| Wind gusts | `wind_gusts_10m` | mph (`wind_speed_unit=mph`) | 0 to 70 | Every 15 minutes |
| UV index | `uv_index` | index (WHO scale) | 0 to 11 | Every 15 minutes; the value itself changes hourly |

Request:

```
https://api.open-meteo.com/v1/forecast?latitude=43.073051&longitude=-89.40123&current=temperature_2m,cloud_cover,wind_speed_10m,wind_gusts_10m,uv_index&temperature_unit=fahrenheit&wind_speed_unit=mph&timezone=America%2FChicago
```

Open-Meteo's current conditions come from 15-minute model data, and `uv_index` is its hourly UV variable ([Open-Meteo GFS docs](https://open-meteo.com/en/docs/gfs-api)). Use `uv_index`, not a daily maximum, so Glow can follow the sun through the day and fade at night.

Weather data comes from Open-Meteo. Credit line: "Weather data by Open-Meteo.com", linked to https://open-meteo.com/, shown on the Display in small type in the bottom corner. The Display reference frame (Input Studies page) sets it as "Weather data by Open-Meteo.com (CC BY 4.0)". It needs to be readable from the 15 ft viewing distance on the plan view.

## Mapping table

Every behavior scales smoothly between the ends of its range; nothing accumulates, and the plate always shows the current weather. Pixel sizes are on the 900 × 1600 prototype canvas. Multiply them by 2.4 on the 2160 × 3840 build canvas (for example, the 680 px cloud patch radius becomes 1632 px).

| Input | Range in | What changes | Range out | Over a whole day |
|---|---|---|---|---|
| Temperature | 0 to 96°F | Vessel width | 50% to 155% of normal width (98% at 61°F) | Vessels narrow overnight and widen through the afternoon. |
| Temperature | 0 to 96°F | Vessel color | #003ec3 blue at 0°F, #601e96 violet at about 64°F, #c30d00 red at 96°F; mixes toward #ff2814 above 83°F | Color warms from blue toward violet or red as the day heats up. |
| Temperature | 0 to 96°F | Capillary brightness | 8% to 50% opacity | Capillaries brighten in the afternoon heat. |
| Cloud cover | 0 to 100% | Silver hatch patch size | No patches below 12%; 60 to 680 px radius from 12% to 100% | Patches drift slowly all the time; size follows each reading. |
| Cloud cover | 0 to 100% | Hatch line weight and opacity | Lines 0.8 to 4 px, spacing 34 to 22 px, opacity 14% to 52%; single lines below 30%, diamonds at 30% and up | Hatch thickens and thins as clouds come and go. |
| Wind speed | 0 to 45 mph | Sideways shear of the vessels | 0 to 58 px on the finest vessels, 0 to 10 px on the main trunks | Network leans more in windy afternoons, settles when calm. |
| Wind speed | 0 to 45 mph | Wind streaks across the plate | 0 to 150 streaks, 60 to 300 px long | Streaks appear and vanish with the wind. |
| Wind gusts | 0 to 70 mph | Gust surge on shear and streak speed | 1× to 1.9×, in waves that come faster as gusts rise | Bursts only during gusty hours. |
| UV index | 0 to 11 | Light shafts from the top | 0 to 9 shafts | None at night; peaks around midday. |
| UV index | 0 to 11 | Falling light flecks | 0 to 340 flecks | None at night; peaks around midday. |
| UV index | 0 to 11 | Overhead glare | 8% to 50% opacity | Rises through the morning, fades by sunset. |
| UV index | 0 to 11 | Capillary flush toward burn red #ff5c70 | 0% to 65% mix | Capillaries redden around midday on sunny days. |
| Agitation (from all four inputs) | 0 to 1 | Heart rate | 58 to 150 bpm | Pulse slows at night, quickens in heat, wind or strong sun. |
| Agitation (from all four inputs) | 0 to 1 | Blood cells and flow speed | 90 to 520 cells, moving 35 to 265 px per second | Flow is calmest at night, busiest on extreme afternoons. |
| Hero effect: Soften (cloud cover) | 0 to 100% | Vessel edge blur | 0 to 8 px | Crisp on clear days, soft when overcast; eases over about 10 minutes. |
| Hero effect: Glow (UV index) | 0 to 11 | Halo around the vessels, in each vessel's own color | 0 to 24 px wide, 0% to 60% opacity | Grows toward midday, fades out at sunset; eases over about 10 minutes. |

Hero effects: Soften and Glow (last two rows). They change the vessels only and do not change agitation.

Agitation combines the four inputs, each first scaled to 0–1 across its design range (t = temperature, c = cloud cover, w = wind speed, u = UV index):

```
a = 1 - (1 - 0.92t²)(1 - 0.8c)(1 - 0.95w)(1 - 0.88u²)
```

The strongest input dominates: any one input at its extreme pushes agitation near 1. At the Madison baseline (64°F, 10% cloud, 3 mph wind, UV 1), agitation is about 0.35 and the pulse about 90 bpm. Temperature scales in two straight segments: t = 0 at 0°F, 0.46 at 61°F and 1 at 96°F.

## Tokens

Colors come from the Program Colors frame on the System page, which gives each color a 50 to 950 scale. The vessel-only colors and the plate background come from the prototype, and the touchscreen colors come from the screens on the Touchscreen page. The Figma file has no variables yet, so the names below are proposed and need creating in Figma to match. `app.css` still holds only the template token `--color-display-bg: #111111`; replace it with these.

| Figma variable | CSS token in app.css | Value | Used for |
|---|---|---|---|
| color/ems-blue/500 | --color-ems-blue-500 | #003ec3 | Vessels at 0°F |
| color/red/500 | --color-red-500 | #c30d00 | Vessels at 96°F |
| color/yellow/400 | --color-yellow-400 | #f8e006 | Blood cells in arteries, UV glare, shafts and flecks; touchscreen eyebrow line and band labels |
| color/aluminum/500 | --color-aluminum-500 | #bfb6af | Blood cells returning through the veins |
| color/vessel/violet | --color-vessel-violet | #601e96 | Vessels at about 64°F |
| color/vessel/hot | --color-vessel-hot | #ff2814 | Vessels above 83°F |
| color/vessel/burn | --color-vessel-burn | #ff5c70 | Capillary flush at high UV |
| color/plate/background | --color-plate-background | #07080c | Display background |
| color/aluminum/950 | --color-aluminum-950 | #272320 | Touchscreen background |
| color/aluminum/900 | --color-aluminum-900 | #3a3531 | Touchscreen cards and control panels |
| color/aluminum/800 | --color-aluminum-800 | #5a5450 | "Back to live weather" button outline |
| color/aluminum/700 | --color-aluminum-700 | #7c7570 | Slider track |
| color/aluminum/400 | --color-aluminum-400 | #cec7c2 | Touchscreen secondary text and icons |
| color/aluminum/50 | --color-aluminum-50 | #f5f3f2 | Touchscreen title, values and button text |
| color/ems-blue/300 | --color-ems-blue-300 | #7ca2ec | Slider fill and thumb outline, selected preset outline, "On the Display" chip |
| color/ems-blue/950 | --color-ems-blue-950 | #00124c | Text on the "On the Display" chip |
| color/white | --color-white | #ffffff | Slider thumb |
| font/display | --font-display | Roboto Condensed, ExtraBold and Regular | Display titles and the credit line |
| font/body | --font-body | Roboto, Regular, Medium and Bold | Touchscreen text |

The other steps of each Program Color are on the System page (for example, ems-blue/200 is #aac6f9). Add them as `color/<name>/<step>` if the build needs them.

## Touchscreen

The touchscreen is an Elo 2702L 27-inch landscape display (1920 × 1080) beside the Display. Its screens are on the Touchscreen page, designed at 3840 × 2160 (2×). Every screen shares a header: "Emergency Medical Technician · Madison College", the title "Vascular Weather", a one-line status, the time and "Madison, WI". Sliders and presets override the live inputs so visitors can see how weather changes the body. Band names on the cards (for example, "Mild to warm") come from the steps on the Mapping page.

| Screen | Control | Mapping row it drives |
|---|---|---|
| Live weather (default) | Readout cards for temperature, cloud cover, wind speed / gusts and UV index, each with its current value and band name | None (display only) |
| Live weather | "Try the weather" button opens Try the weather | None (navigation) |
| Try the weather | Temperature slider, 0 to 95°F | Vessel width, vessel color, capillary brightness; agitation |
| Try the weather | Cloud cover slider, 0 to 100% | Hatch patch size, hatch line weight and opacity, Soften; agitation |
| Try the weather | Wind speed / gusts slider, 0 to 40+ mph, showing speed and gust together (for example, 18 / 29 mph) | Sideways shear, wind streaks, gust surge; agitation |
| Try the weather | UV index slider, 0 to 11+ | Light shafts, light flecks, glare, capillary flush, Glow; agitation |
| Weather presets | Four preset cards. Tapping one sets every input and marks the card "On the Display": Calm (68°F, 10%, 2 / 3 mph, UV 3), Wisco Winter (5°F, 85%, 14 / 22 mph, UV 1), Wisco Summer (88°F, 20%, 8 / 13 mph, UV 9), Storm (72°F, 100%, 42 / 67 mph, UV 0) | All rows; agitation |
| Try the weather and Weather presets | "Back to live weather" button. The touchscreen also returns to live weather after 2 minutes without a touch. | All rows (hands control back to Open-Meteo) |

Try the weather has two layouts in Figma, horizontal sliders and vertical sliders. Build one of them.

The Open-Meteo credit is on the Display, not the touchscreen.

Reference frames and screen exports go in `design/` as PNG. The Display reference frame is on the Input Studies page; the touchscreen screens are on the Touchscreen page.
