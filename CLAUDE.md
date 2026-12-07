# Fueling the Cloud, notes for Claude

Scrollytelling site for Jayna's Communication Design group project at CMU (teammates Darcy and Grace). Topic is AI data centers, electricity and the environment. Jayna is a designer, not an engineer, so explain what you change in plain words and ask before big or visual changes.

## Working rules from Jayna

- Ask what she wants, and say what you plan to do, before changing anything visual. Never swap images, shapes or layouts on your own.
- The Figma file is the source of truth. File key `AAUDRnlL34jaZDMNvxIkzW`, page "Final Storyboard" (round 4 onward; the older page Emissions Storyboard is superseded). Inspect the frames before editing and match them. Where a prompt and a mockup disagree, ask.
- Real, trusted data only. Never invent numbers. Never imply that one thing caused another when the data only shows they move together.
- Copy is final as written in Figma. Do not reword it. (Jayna chose to keep the colons and hyphens that appear in her copy, such as "Source:", "Coal-fired" and "This reversed a long trend:".)
- Type is Meursault (Adobe Fonts, family "meursault-variable") for all story text and charts, with Crimson Text as the fallback until the Adobe Fonts web project link is added in the head of index.html. Inter for source lines. Darcy's handoff chart keeps her Public Sans.
- Label colours on the line charts (round 4): Coal #CD575A (#C56B6D at 76% once all five sources show), Gas #7FC7F8, Nuclear #EAEAEA, Wind #6BDA7C, Solar #FFE871. Since round 5 the lines also use these label colours at 5 px (share chart, monthly 2025 lines and their key swatches). The 2024 dashed lines stay grey, 2 px. The series colours below are still used by the glows.
- Colours, from Figma. Background #1E1E1E, cream #FFFDF3, muted #A9A8A0, dim #7C7C7C, key text #B6B6B6, yellow filter #F3E982. Series colours Coal #C56B6D, Gas #9CC8E6, Nuclear #EAEAEA, Wind #62B66F, Solar #F3E494. Red #FF5A4F only for coal. Pollutants in cream and grey only.
- Axes start at zero.
- Must be accessible (screen reader text, readable contrast, reduced motion shows each step's end state) and work on phones and laptops.
- Text blocks (round 6, matching Darcy's section): the outgoing block drifts up 20 px and fades over 600 ms; the incoming block starts 20 px lower and rises into place over 700 ms, 200 ms later. cubic-bezier(0.25, 0.1, 0.25, 1). When a step only adds a sentence, the existing text stays put and only the new part fades in.
- Highlights: `.hl`, colour change only, fading in over 800 ms, 1.5 s after the sentence has fully appeared. On dark: #F3E494. On the light smokestack slides: highlighted words go black at weight 600 and the rest of the paragraph dims to 70%. Only on "rose again in 2025", "Most of that increase came from a single fuel.", "17 million more cars", "not being documented", "So how much are we not seeing?".
- Narrative text: every block uses `.nar` (36 px, line height 1.08, from the CO₂ step). Exits from the smokestack slides are 1.2 s ease-in-out.
- Scrolling is stepped: one wheel gesture, swipe or arrow key moves exactly one step, input is locked for 900 ms. A fresh gesture past the last step scrolls on to the sources.
- No masks, wipes or clip reveals on text or images. The one exception is the CO₂ bars, which grow from the baseline with a clip so the photo inside does not stretch.
- Check that a Figma layer is visible before copying it. The yellow #F3E982 layer is only visible on 967:2033, 967:2081, 967:2036 and the CO₂ bar frames. The opener is greyscale.

## Layout grid (1920 by 1080 artboard, scaled to the screen)

- Margins 100 px on every side.
- Left text column x 100 to 835, first line at y 157.
- Chart title x 954, y 100, Crimson Text 20, #A9A8A0. Y axis labels at x 954. Plot area x 1010 to 1640. Line end labels from x 1660. Nothing past x 1820.
- Key (bottom left, x 100, bottom edge y 980). Source uses the shared `.source` style: Inter 20, 52 px from the bottom, left edge on the chart on chart slides (share x 954, monthly x 966, CO₂ x 989.34), otherwise on the copy block (x 100, or x 961 on the smokestack slides), rgba(255,255,255,.7) on dark and rgba(0,0,0,.7) on light. Bar steps all use the k14 key.
- Photo steps put their text on the right, starting at x 1010.
- Text never shifts when new text arrives. Later sentences are already laid out but transparent, then fade in. Earlier ones dim to #7C7C7C.

## How the site works

- `index.html` is the whole site. A sticky stage sits behind 25 empty scroll stops (one screen each). The current stop number picks a row in the `ST` table in the script, and `apply()` sets every layer from that row.
- Layers, back to front. Photo (`assets/smokestack.jpg`) and cloud texture, black squares, dark overlay, yellow overlays, grain, pollutant labels, then the content artboard (text, chart SVG, keys, sources).
- Photo crops come from Figma and live in `CROP` (percent of the frame). P1 full image, P3 first zoom into the smoke, P4 deep smoke for the charts, P16 full smokestack for the end. Moving between crops is a slow zoom.
- Charts are drawn in artboard units by the script. The CO₂ bars are filled with `assets/cloud-texture.jpg` so the photo runs across all bars. Glows recreate the Figma ellipses (screen blend, blur, noise) and only appear after their line has finished drawing.
- On phones (`.mob`), text sits at the top or bottom, the chart is cropped to its own area with bigger labels, and the pollutant labels stack vertically. `FOCUS` sets which part of the photo a phone shows.

Scroll stops (Figma page Final Storyboard)

| Stop | Figma frame | What happens |
| --- | --- | --- |
| 0, 1 | 978:2485, 967:2083 | One timed camera move (3 s, ease-in-out) on a single photo layer, triggered by one scroll. Darcy's chart fades over the first 40%, the photo eases from her crop to the 2083 crop, the words rise in once it settles. Reverses on scroll up |
| 2 | 967:1512 | "After nearly two decades…", "rose again in 2025" highlighted, source |
| 3 | (round 6) | "So why coal?…", same smoke |
| 4 | 967:1518 | "The sources…" with the chart frame fading in at the same moment and to full strength (the axes-only step 967:1516 was removed in round 7). X axis 2000 to 2025, ticks every 5 years, axis and gridlines 0.45 opacity, 1.5 px |
| 5 to 8 | 967:1533, 1580, 1660, 1738 (smoke held at the 2083 crop and brightness from step 1 to 8) | Coal, gas (no crossing marker since round 6), gas glow, all five sources with glows |
| 9, 10 | 967:1909, 1970 | Monthly 2025 against 2024, red coal glow. The standalone "emissions went up." screen (967:2033) was removed in round 6 |
| 11 to 15 | 967:2081, 2036, 2086, 2139, 2218 | CO₂ sentence, faint bars, bars grow with "Power sector emissions rose by 58 million metric tons in 2025…", coal split with "Coal alone added 78 million metric tons…", "This reversed a long trend" |
| 16, 17 | 967:1426, 967:1436 | Smokestack, then squares stamp in (half invert the photo, half are cutouts to #1E1E1E) and "So how much are we not seeing?" |
| 18 to 22 | 967:2297 to 967:2345 | Squares fall away, three pollutant clouds, closing sentence |
| 23 | 978:2678 | Handoff out. Clouds fade, grid draws line by line, then "So where is all of this happening?" |
| 24 | 978:3021 | Grace's first map slide. Grid stays, question fades, tiles build in random order, then her text. Holds one extra scroll |

## Facts already checked (keep wording accurate)

- EIA Monthly Energy Review, Table 7.2a (generation shares and monthly TWh) and Table 11.6 (power sector CO₂). The numbers are in the `SH`, `MO` and `CO` tables in the script.

## Files

- `index-before-round7.html` is round 6. `index-before-round6.html` is round 5. `index-before-round5.html` is round 4. `index-before-round4.html` is round 3. `index-before-round3.html` is round 2. `index-before-round2.html` is the earlier version with the cloud and data center opening. `index-cowork-original.html` is the version from Cowork.

## Testing

Run `python3 -m http.server 8000` in this folder and open http://localhost:8000. Check at laptop size (about 1440 by 900) and phone size (about 390 by 844), scrolling slowly through every step.
