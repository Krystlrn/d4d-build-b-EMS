# Coverage map: weather mapping (experimental direction)

## Overview

An alternate direction for the Display, separate from Build B (Vascular Weather) and not a change to it. Drive-time rings spread across a dark diamond plate (tread plate) from ten response stations. Red and yellow show where coverage overlaps, EMS Blue shows the gaps, and calls appear as pulsing diamonds while a lit route travels along the plate's channels to reach them. It runs as one continuous piece with no scene changes.

Live weather for Madison, WI changes the piece in two ways. **Precipitation is the core link: wet or snowy roads make drive times longer, so coverage shrinks.** The other four inputs change the light, colour and movement.

The prototype is one HTML file with WebGL2 shaders (`coverage-map-live-weather.html`). It is built landscape (16:9). Sizes are in screen heights, so it scales to any resolution, but the station layout needs re-laying for the portrait 2160 × 3840 Display.

## Inputs

All five inputs come from one Open-Meteo request for Madison, WI (43.07°N, 89.40°W), polled every 15 minutes. Values outside the design range hold at the nearest end, and every value eases toward a new reading over about 4 seconds.

| **Input** | **Open-Meteo variable** | **Unit** | **Range you design for** | **How often it updates** |
|---|---|---|---|---|
| Temperature | `temperature_2m` | °F (`temperature_unit=fahrenheit`) | 0 to 96 | Every 15 minutes |
| Precipitation | `precipitation` | inches over the 15-minute interval, scaled to in/h (`precipitation_unit=inch`) | 0 to 0.25 in/h | Every 15 minutes |
| Cloud cover | `cloud_cover` | % | 0 to 100 | Every 15 minutes |
| Wind speed | `wind_speed_10m` | mph (`wind_speed_unit=mph`) | 0 to 45 | Every 15 minutes |
| Wind gusts | `wind_gusts_10m` | mph; the piece uses gusts minus wind speed | 0 to 25 above wind speed | Every 15 minutes |
| UV index | `uv_index` | index (WHO scale) | 0 to 11 | Every 15 minutes; the value itself changes hourly |

Precipitation is the total of rain, showers and snow (as melted water), so one value covers rain and snow.

Request:

```
https://api.open-meteo.com/v1/forecast?latitude=43.073051&longitude=-89.40123&current=temperature_2m,precipitation,cloud_cover,wind_speed_10m,wind_gusts_10m,uv_index&hourly=uv_index&forecast_days=1&temperature_unit=fahrenheit&wind_speed_unit=mph&precipitation_unit=inch&timezone=America%2FChicago
```

The hourly `uv_index` is a fallback: if `current.uv_index` is missing, use the hourly value for the current hour. Credit line "Weather data by Open-Meteo.com", linked to https://open-meteo.com/, in small type in a corner of the Display.

## Mapping table

| **Input** | **Range in** | **What changes** | **Range out** | **Over a whole day** |
|---|---|---|---|---|
| Precipitation | 0 to 0.25 in/h | Drive times (spacing of the coverage rings) | 100% to 150% of dry drive time | Rings tighten and warm coverage shrinks back toward the stations while it rains or snows, then recovers when it stops. |
| Precipitation | 0 to 0.25 in/h | Route travel speed | 100% to 67% | Responding units visibly take longer during storms. |
| Precipitation | 0 to 0.25 in/h | Wet plate | Highlight sharpness 20 to 48, highlight strength 100% to 175%, channel glow 3.5% to 10%, steel 25% darker | The plate looks wet and glossy in rain and snow. |
| Temperature | 0 to 96°F | Warm colours of the coverage | At 0°F: ems-blue/300 #7ca2ec and ems-blue/100 #d2e2ff; from 50°F up: red/400 #db604f and yellow/300 #faeb7d | EMS Blue on winter nights, red and yellow on summer afternoons. |
| Temperature (extremes) | Below 14°F or above 86°F (full at 0°F and 96°F) | How often calls appear | Every 3–8 s to every 1.9–5 s | More calls on the coldest and hottest days. |
| Wind speed | 0 to 45 mph | Contour ripple and drift (west to east) | Ripple 1% to 3.5% of screen height; drift speed 1× to 4× | Contours wander and slide more on windy afternoons, settle when calm. |
| Wind gusts | 0 to 25 mph above wind speed | Ring flicker | 0% to 25% | Shimmer only during gusty hours. |
| Cloud cover | 0 to 100% | Key light on the plate | Highlight sharpness 20 to 6, strength 100% to 41% | Bright glints on clear days, flat light when overcast. |
| Cloud cover | 0 to 100% | Cloud shadows drifting with the wind | 0% to 35% darker | Soft shadows pass over the plate as clouds come and go. |
| UV index | 0 to 11 | Sunlight on the plate's ridges | Strength 40% to 130%; colour ems-blue/200 #aac6f9 (cool) to yellow/50 #fffcdf (warm) | Strong warm glints around midday, none at night. |
| UV index | 0 to 11 | Overall brightness | 78% to 100% | The piece dims after sunset. |

Not driven by weather: ring speed and spacing, plate cell size (1/36 of screen height), ridge shape, station layout, and a maximum of 3 calls at once.

## Tokens

Colours come from the Program Colors frame on the System page, except the plate background, which is the Build B Display background. Names follow the Build B Tokens section; the Figma file has no variables yet, so these need creating to match. Glow in the build adds colours together, so overlaps can read brighter than the token value.

| **Figma variable** | **CSS token in app.css** | **Value** | **Used for** |
|---|---|---|---|
| color/plate/background | --color-plate-background | #07080c | Display background (shared with Build B) |
| color/ems-blue/400 | --color-ems-blue-400 | #4475d9 | Gaps in coverage (cool end of the rings) |
| color/red/400 | --color-red-400 | #db604f | Overlapping coverage and call markers, 50°F and up |
| color/yellow/300 | --color-yellow-300 | #faeb7d | Station cores, routes and the strongest coverage, 50°F and up |
| color/ems-blue/300 | --color-ems-blue-300 | #7ca2ec | Takes the place of red/400 at 0°F; blends between 0 and 50°F |
| color/ems-blue/100 | --color-ems-blue-100 | #d2e2ff | Takes the place of yellow/300 at 0°F; blends between 0 and 50°F |
| color/aluminum/700 | --color-aluminum-700 | #7c7570 | Diamond plate steel and ridges, drawn at about 13% brightness |
| color/aluminum/200 | --color-aluminum-200 | #e7e4e1 | Highlights on the ridges |
| color/ems-blue/200 | --color-ems-blue-200 | #aac6f9 | Sunlight at UV 0 (cool); readout text and the Open-Meteo credit |
| color/yellow/50 | --color-yellow-50 | #fffcdf | Sunlight at UV 11 (warm) |
| color/aluminum/50 | --color-aluminum-50 | #f5f3f2 | Place name in the readout |

## Demo weather

Keys 1 to 5 set demo weather so the piece can be shown without a network connection; 0 returns to live weather.

| **Preset** | **Temperature** | **Precipitation** | **Cloud** | **Wind / gusts** | **UV** |
|---|---|---|---|---|---|
| Clear summer noon | 84°F | 0 in/h | 10% | 5 / 9 mph | 8 |
| Rain | 57°F | 0.20 in/h | 95% | 14 / 24 mph | 1 |
| Heavy snow | 21°F | 0.12 in/h | 100% | 16 / 28 mph | 0.5 |
| Windy, overcast | 46°F | 0 in/h | 85% | 31 / 50 mph | 2 |
| Bitter cold night | −10°F | 0 in/h | 5% | 9 / 16 mph | 0 |

## Open items

- Re-lay the ten stations for the portrait 2160 × 3840 Display.
- Decide whether the touchscreen's sliders and presets should drive this piece too; precipitation would need its own slider.
