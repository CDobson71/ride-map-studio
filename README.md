# Ride Map Studio

**Turn your GPS rides into printable wall-art maps.**
Version 1.1.0 · 1 December 2026

Ride Map Studio is a single HTML file that runs in your web browser. Drop in GPX, FIT or TCX files from Garmin (or Strava, Wahoo, phone apps and so on), style the terrain, add place names, a title and trip stats, check everything will print well, and export a high-resolution PNG or a print-shop PDF.

It works for any outdoor trip: motorbike tours, mountain biking, road cycling, running, hiking.

---

## Contents

- [What it can do](#what-it-can-do)
- [Quick start](#quick-start)
- [Requirements](#requirements)
- [Getting your ride files](#getting-your-ride-files)
- [The five-step workflow](#the-five-step-workflow)
  - [1. Import](#1-import)
  - [2. Style](#2-style)
  - [3. Map](#3-map)
  - [4. Text](#4-text)
  - [5. Export](#5-export)
- [The toolbar](#the-toolbar)
- [Projects vs templates](#projects-vs-templates)
- [Title placeholders](#title-placeholders)
- [Getting a great print](#getting-a-great-print)
- [Troubleshooting](#troubleshooting)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [File names](#file-names)
- [Data sources and credits](#data-sources-and-credits)
- [Version history](#version-history)
- [Design references](#design-references)

---

## What it can do

- **Rides:** any number of GPX, FIT and TCX files, or Garmin `.zip` downloads, or a whole folder at once. Split recordings from the same day are joined automatically. Each ride gets its own colour and line weight, or you can colour by day.
- **Terrain:** 3D shaded relief, contour lines and colour-by-height, or the *Joy Division* ridgeline style (or both together).
- **Background imagery:** satellite, topographic, street and plain canvas maps, with automatic gap filling for missing satellite tiles.
- **Map details from OpenStreetMap:** place names (with an *Auto City* mode that names only places you passed plus major towns), peaks, rivers and lakes, borders with the names of the land on each side, and roads.
- **Your own markers:** where you slept, viewpoints, food, fuel and more, with icons and two-line labels.
- **Text:** title and subtitle with placeholders like `{place} · {year}`, a trip stats panel (31 stats with sport presets), a legend, an elevation profile, a locator map, a north arrow and a scale bar.
- **Print checks:** warnings for lines or text too small to print, layout problems, a true-size screen view, a home-printer proof PDF, and a print-shop PDF with bleed, crop marks and optional CMYK.
- **Templates:** save the complete look of a poster and reuse it, or recreate a poster exactly.
- **Undo and redo** for almost everything, and help (**?**) beside every control.

---

## Quick start

1. Download `ride-map-studio_V1.1.0_YYYY-MM-DD.html` and open it in Chrome, Edge or Firefox on a computer.
2. **Import:** drag your ride files onto the drop area.
3. **Style:** pick a Quick style (colour scheme).
4. **Map:** press **Auto City** to name the places you rode through.
5. **Text:** type a title.
6. **Export:** look at the Print check and Layout check, press **Auto layout**, then **Export print PNG**.

> Open the file from your computer, not inside a chat app or email preview. Previews block the map tiles, so the terrain won't load.

---

## Requirements

- A desktop browser: Chrome or Edge (recommended), Firefox, or Safari 16.4+.
- An internet connection while designing. Terrain, imagery, place names and fonts load live. A saved project keeps the downloaded place names and rivers, so reopening it doesn't need OpenStreetMap again.
- Enough memory for large exports. An A1 poster at 300 dpi is about 7,000 × 9,900 pixels. If an export fails, lower the resolution to 200 or 150 dpi.

Nothing is installed and nothing is uploaded anywhere. Your files stay on your computer.

---

## Getting your ride files

**FIT files are best:** they include your pause points, heart rate, cadence and calories. GPX and TCX work too.

### Your own rides from Garmin
| Method | Best for | How |
|---|---|---|
| **Single activity** | A few rides | On **connect.garmin.com** in a web browser, open the activity, click the **gear icon** and choose **Export Original** (FIT, comes as a `.zip`) or **Export to GPX**. |
| **Straight off the watch** | A recent trip | Connect the watch by USB and copy files from its activities folder (on a Mac, use OpenMTP). Older activities may have been cleared from the watch. |
| **Full account export** | Everything you've ever recorded | Request your data from **Data Management** in your Garmin account. Garmin emails a download link, which can take days or weeks. |

You can drop the `.zip` files straight into the app; there's no need to unzip them.

### A friend's rides
Garmin only lets the **owner** of an activity export it. Ask your friend to use **Export Original** on each ride and send you the files.

> Note: the popular `garmin-connect-export` script no longer works since Garmin changed its login security in March 2026.

---

## The five-step workflow

The sidebar is split into five numbered tabs. Work left to right; you can always jump back. Every section and most controls have a **?** you can hover over, tap or tab to for a full explanation.

### 1. Import
*What goes on the map.*

| Section | What it does |
|---|---|
| **Rides** | Drop files, `.zip` downloads or a folder. Each ride has a colour, name, show/hide eye, weight multiplier, a **split** link (for joined rides) and **pin finish as sleep**. Tick rides and press **Join selected rides**, or **Combine rides by day**. Rides that overlap in time, like a friend's, stay separate. |
| **Markers & waypoints** | Add icons (Sleep, Camp, Waypoint, Viewpoint, Food, Fuel, Photo, Highlight, Flag) by clicking the map or pasting coordinates. Each has a label, a second line, a label side (Auto avoids rides) and a colour. Drag markers on the map to move them. Waypoints inside GPX files load automatically. |
| **Stops found in your rides** | Places you stayed still, found automatically from long pauses or slow wandering. Name, hide or **pin** each stop as a marker. Settings control the shortest stop and how far you can wander while stopped. |
| **Project file** | Save or open the whole job (see [Projects vs templates](#projects-vs-templates)). |

### 2. Style
*How the poster looks.*

| Section | What it does |
|---|---|
| **Quick styles** | Six colour schemes (Topo cream, Midnight glow, Blueprint, Ink & paper, Vintage survey, Satellite), ride colour pairs chosen to suit the background, colour tips, and **Your templates**. |
| **Print size & layout** | Paper size and orientation, margin, background colour, the line around the map, **Lock map scale** (with the current scale shown, e.g. 1 cm = 1.06 km), and line & text scale. Keep *Keep proportions when paper size changes* on so A4 and A1 look alike. |
| **Ride lines** | Colour by ride, by day, or day shades; line width; edge outline; glow; GPS smoothing. |
| **Terrain** | **Terrain style:** Shaded relief, Joy Division ridgelines, or Both. Relief has 3D shading (sun direction 315° looks most natural), contour lines (auto spacing recommended) and colour by height. Ridgelines have number of lines, peak height, line width, colours, fill strength, smoothing and **Drape rides onto the ridgelines**. |
| **Background map imagery** | Satellite, topographic, street, National Geographic style, grey canvases, or place labels only. Blend it with the terrain. **Filling gaps** patches blank satellite tiles from a lower zoom, then from Esri Clarity or Sentinel-2 cloudless. |

### 3. Map
*Which context appears around your route. All of it comes from OpenStreetMap.*

| Section | What it does |
|---|---|
| **Place names** | **Auto City** names places you rode through or right past, plus major towns for reference. Or show everything that fits, or only names you pick. The **Names in view** list lets you hide, force or rename each one. |
| **Peaks** | All named peaks, or **Auto Peaks**: the most prominent ones, spread apart. |
| **Rivers & lakes** | All water, or **Auto Rivers/lakes**: main named rivers and larger lakes only. **Water in view** lets you hide individual features. |
| **Borders & roads** | Country, province and district borders (each with its own dash style) and an optional highlight band; main or all roads. |
| **Map furniture** | **Locator map** (country outline with your area marked), **north arrow** (three styles) and **scale bar** (bar or line). Each goes in a corner; boxes sharing a corner stack. |

### 4. Text
*Every word on the poster.*

| Section | What it does |
|---|---|
| **Title & subtitle** | Wording (with [placeholders](#title-placeholders)), title font and size, letter spacing, capitals, colour. Long titles shrink to fit. |
| **Text placement** | In a band below the map, over the map in a corner (full bleed), or no text. Caption band height, alignment, and a solid box behind text over the map. |
| **Map labels** | Language (English, local or both), name size, font and colours, **names on each side of borders**, marker and stop label styles, halos, extra spacing, and **Keep names off ride lines**. |
| **Legend** | A key to everything showing (rides or days, markers, stops, contours with their spacing, water, roads, borders), in the caption or as a box. |
| **Trip stats** | A row or box of big numbers. Pick up to 8 from 31 stats, or use a preset (Motorbike, Mountain bike, Road cycling, Running, Hiking). Rename any stat; stats your files can't supply are greyed out. |
| **Elevation profile** | Off, in the caption, or along the top or bottom of the map. One line per rider, sleep stops marked, highest point labelled. |
| **Small print** | Small text font, a one-line ride summary, map centre coordinates, and data credits (keep these on if you share or sell prints). |

#### The 31 stats
- **Any activity:** distance, days, activities, moving time, total time, climbing, descent, highest point, lowest point, longest day, dates.
- **Motorbike:** top speed (fastest 10 seconds), average speed, corners, villages passed, provinces, countries, nights, fuel stops.
- **Cycling & MTB:** climb per distance, steepest grade, longest climb, average and max heart rate, average power, average cadence, Everests.
- **Running & hiking:** average pace, fastest split, calories, marathons.
- **Fun:** distance around the Earth.

### 5. Export
*Check, test, and save.*

| Section | What it does |
|---|---|
| **Checks** | **Print check:** real printed sizes of lines (warns under 0.1 mm), text (warns under about 5 pt) and contrast, with **Fix** buttons. **Layout check:** text near the trim, caption spacing and fit, contrast, boxes covering rides, labels on ride lines. Problems are outlined on the preview. **Auto layout** applies all the fixes it can. |
| **Test print** | Choose **Proof area** in the toolbar, click the busiest part of the page, then **Export proof PDF**. Print it at **100% / Actual size** and measure the 50 mm bar. **Calibrate screen** sets up the true-size view. |
| **Final files** | Resolution (150–400 dpi), **Export print PNG**, and **Export print shop PDF** with bleed, crop marks and RGB or CMYK. |

---

## The toolbar

| Button | What it does |
|---|---|
| **Inspect** | Scroll or **+ / −** to look closer at the page without changing the map. It sharpens itself when you pause. |
| **Frame map** | Drag to move the map, scroll to zoom it, **Shift-drag** a box to frame an area. |
| **Edit names** | Click a name, river or lake to hide it; click a faded one to show it; drag a label to move it (double-click to snap it back). |
| **Proof area** | Place the true-size patch for a proof print. |
| **↶ ↷** | Undo and redo. |
| **Whole page** | Zoom the view back out to the full page. |
| **Actual size** | 1 mm of poster = 1 mm on screen (after calibrating). |
| **Fit to rides** | Frame the map around all visible rides and markers. |
| **Reload tiles** | Clear and reload terrain, imagery and OpenStreetMap data. |

A progress bar under the toolbar shows tiles and data loading.

---

## Projects vs templates

| | **Project** (`.mapproject.json`) | **Template** (`.template.json`) |
|---|---|---|
| Purpose | One specific poster | The look of a poster, reusable on any trip |
| Rides | ✅ | ❌ never |
| All settings, colours, fonts, layers, toggles | ✅ | ✅ |
| Export settings (dpi, bleed, colour mode, crop marks) | ✅ | ✅ |
| Title and subtitle (including placeholders) | ✅ | ✅ |
| Name choices and moved labels | ✅ | ✅ optional (on by default) |
| Markers | ✅ | ✅ optional |
| Map framing | ✅ | ✅ optional |
| Downloaded OpenStreetMap data | ✅ | ❌ |

- **To recreate a poster exactly**, save a template with all three options ticked.
- **To make a series that matches**, save a template with **Lock map scale** on and use placeholders in the title. Every trip then prints at the same scale with its own place and year.
- Templates are stored in your browser. Use **⤓** to download one as a file to back it up or share it. Drop a template file onto the app to import it.

---

## Title placeholders

Type these in the title or subtitle and they fill in from the trip:

| Placeholder | Becomes |
|---|---|
| `{place}` | The biggest place near the map centre (needs place names loaded) |
| `{country}` | The country at the map centre |
| `{year}` | Year of the first ride |
| `{dates}` | e.g. `19 Nov – 21 Nov` |
| `{distance}` | e.g. `184 km` |
| `{days}` | Number of days |
| `{rides}` | Number of rides shown |

Example: `{place} · {year}` becomes **CHIANG MAI · 2026**, and `{dates} · {distance} · {country}` becomes **19 NOV – 21 NOV · 184 KM · THAILAND**.

---

## Getting a great print

1. **Design** with the Print check and Layout check visible. Press **Fix** or **Auto layout** for anything flagged.
2. **Sanity-check on screen** with **Actual size** (calibrate once with a bank card). Step back from the screen to judge it at wall distance.
3. **Proof the densest area:** use **Proof area**, then **Export proof PDF**, and print at **Actual size**. Check that the 50 mm bar measures 50 mm.
4. **Order the print:**
   - Most online services take the **PNG** at 300 dpi (200 dpi is fine for very large posters).
   - Professional printers take the **print shop PDF**. Tell them the trim size and that 3 mm bleed is included.
   - Send **RGB** unless the shop insists on CMYK. CMYK conversion here is basic and has no colour profile, so ask for a proof.
5. **Dark designs** (black or navy backgrounds) print darker than they look on screen. Order a small test print first.

**Rules of thumb:** lines at least 0.1 mm, text at least 6 pt (credits at least 4 pt), contrast at least 4.5:1 for small text, and important text at least 5 mm inside the trim.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| **No terrain or imagery** | Open the file directly in Chrome, not in a preview window. Check your connection, then press **Reload tiles**. The status bar shows the exact error. |
| **"Waiting for OpenStreetMap…" for a long time** | The free OpenStreetMap servers (Overpass) are shared and sometimes busy. The app waits 30 seconds, then tries backup servers. Press **Reload tiles** to retry later. Saving the project keeps the data once it has loaded. |
| **Blank patches in satellite imagery** | These are areas where the imagery provider has no detailed picture at that zoom, not hidden areas. Set **When imagery has gaps** to fill them. Turn on **Outline filled patches** to see what was patched. |
| **Too many names** | Use **Auto City**, raise **Extra space between names**, or hide names in **Edit names** mode. |
| **Names sit on ride lines** | Turn on **Keep names off ride lines** (Text → Map labels), or press **Fix** on *Labels touching rides*. |
| **A stat is greyed out** | Your files don't contain that data (e.g. heart rate, power, elevation). |
| **Locator map missing** | It needs internet the first time to load country outlines. Press **Reload tiles**. |
| **Can't zoom the map** | **Lock map scale** is on (Style → Print size & layout). |
| **Export fails or is very slow** | Lower the resolution. Very large sizes at 400 dpi can exceed browser limits. |
| **Templates not saving** | Some browsers block storage for local files. Use **⤓** to download templates as files instead. |

---

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` or `Ctrl/Cmd + Y` | Redo |
| `+` / `−` | Zoom the inspect view |
| `0` | Whole page |

---

## File names

Every file the app saves ends with a timestamp so versions never overwrite each other:

```
chiang-mai-2026-594x841mm-300dpi_2026-12-01_090929.png
chiang-mai-2026-594x841mm-rgb-print_2026-12-01_090736.pdf
chiang-mai-2026-proof-351-240mm_2026-12-01_090850.pdf
chiang-mai-2026_2026-12-01_090657.mapproject.json
thailand-poster_2026-12-01_091200.template.json
```

App builds themselves are named `ride-map-studio_V<major>.<minor>.<patch>_<date>.html`.

---

## Data sources and credits

Keep **Data credits** turned on if you share or sell prints. The app adds the right credits automatically.

| Data | Source | Terms |
|---|---|---|
| Elevation | AWS Terrain Tiles (Mapzen "terrarium", from SRTM and other public datasets) | Open data, attribution |
| Place names, peaks, water, borders, roads | © OpenStreetMap contributors, via the Overpass API | ODbL, attribution required |
| Satellite and canvas imagery | Esri World Imagery, Clarity and basemaps | Esri terms of use, attribution required |
| Backup satellite | Sentinel-2 cloudless by EOX IT Services GmbH (contains modified Copernicus Sentinel data) | Free for non-commercial use with attribution |
| OpenTopoMap | © OpenTopoMap (CC-BY-SA), © OpenStreetMap contributors | CC-BY-SA |
| Country outlines (locator map) | Natural Earth, via `world-atlas` | Public domain |
| Fonts | Google Fonts | SIL Open Font License |
| Proof PDFs | jsPDF | MIT |

---

## Version history

| Version | Date | Highlights |
|---|---|---|
| **1.1.0** | 2026-12-01 | Garmin `.zip` and folder import; elevation profile (caption, top or bottom); Joy Division ridgeline terrain (relief, ridgelines or both, drape rides); locator map, north arrow and scale bar; templates that recreate a poster exactly (export settings, name choices, markers, framing); title placeholders; lock map scale. |
| **1.0.0** | 2026-11-29 | First full release: five-step workflow; Text tab; satellite gap filling; border names and highlight band; legend; layout and print checks with Auto layout; 31 trip stats; templates; print-shop PDF with CMYK; proofs; undo and redo; Auto City, Auto Peaks and Auto Rivers/lakes. |

---

## Design references

These informed the print and layout checks, and are worth reading if you want to push your designs further.

- **Robert Bringhurst**, *The Elements of Typographic Style*: type sizes, hierarchy, letter spacing for capitals.
- **Ellen Lupton**, *Thinking with Type*: hierarchy, alignment and spacing.
- **Josef Müller-Brockmann**, *Grid Systems in Graphic Design*: margins, alignment and consistent spacing.
- **Eduard Imhof**, *Positioning Names on Maps* (1975): the classic rules for map label placement (labels beside, not on, features; consistent sides; avoiding line crossings).
- **Eduard Imhof**, *Cartographic Relief Presentation*: why light from the north-west (315°) reads naturally.
- **WCAG 2.x contrast ratios**: 4.5:1 for normal text and 3:1 for large text, used here as print guidelines.
- **Print-shop safe zone**: keep important content about 3–6 mm inside the trim; the app uses 5 mm.
