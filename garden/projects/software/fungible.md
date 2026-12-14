---
title: "Fungible: Privacy-First Portfolio Accumulation Visualizer"
date: 2026-12-13
tags:
  - software
  - self-hosted
  - local-first
  - finance
  - data-visualization
  - digital-garden
status: evergreen
---

# Fungible

> *A self-hosted, privacy-first portfolio accumulation visualizer that tracks share counts only—rendering holdings as a living Pacific Northwest forest floor and 2.5D subterranean mycelial network.*

**Fungible** ([`mosswild/fungible`](https://github.com/mosswild/fungible) · [Live Demo](https://mosswild.github.io/fungible/)) is an MIT-licensed, self-hostable web app that visualizes long-term portfolio accumulation without ever displaying `$` fiat balances in the UI or sending telemetry to the cloud.

![[fungible-forest-floor-day.png]]
*Fungible top-down Pacific Northwest forest floor in Day Mode.*

---

## Why I Built It

Most portfolio trackers obsess over daily dollar fluctuations, which encourages short-term noise over long-term accumulation. Fungible flips that framing: it tracks **share counts only**, using a hidden reference-price weight purely to normalize visual territory sizes across low- and high-priced tickers.

Instead of spreadsheets or red/green ticker charts, each holding grows as a living mushroom colony on a 32-bit woodland floor—with an underground mycelial root system you can scrub through over time.

---

## Core Features

- **Day & Night Woodland Modes:** Switch between warm twilight Pacific Northwest daylight (streaming sunbeams, drifting dust motes) and bioluminescent deep-forest night (glowing caps, fireflies, valley mist).
- **Top-Down Infinite Forest Floor:** Watertight soap-bubble Voronoi territories over a modular 32-bit mossy forest floor (ferns, fallen logs, mossy stumps) with wind-swaying canopy shade and organic single/pair/trio clustering.
- **30 Hand-Crafted Mushroom Variants:** Customize each holding's species across 10 morphologies × 12 palettes.
- **2.5D Ant-Farm Mycelial View:** Click any holding to inspect its subterranean root network growing through stepped geological soil strata and 16-bit buried inclusions, with 4 live branching styles (`Hierarchy`, `Organic`, `Spine`, `Strata`) and a collapsible docked share chart.
- **Timeframes & 60fps Playback:** Scrub or play smoothly across `1M`, `3M`, `6M`, `YTD`, `1Y`, and `ALL` with continuous frame interpolation.
- **Monarch Money Sync & CSV Import:** Connect a Monarch Money account (including MFA/TOTP) or import historical share balances via CSV, plus an automatic **Demo Mode** with a 3-year synthetic portfolio.

![[fungible-forest-floor-night.png]]
*Bioluminescent deep-forest Night Mode.*

![[fungible-ant-farm-day.png]]
*2.5D Ant-Farm Mycelial View (Day Mode, `Hierarchy` branching).*

![[fungible-ant-farm-night.png]]
*2.5D Ant-Farm Mycelial View (Night Mode, `Organic` branching).*

![[fungible-species-customizer.png]]
*Species Customizer across 10 morphologies and 12 palettes.*

---

## Tech Stack

- **Backend:** Python, FastAPI, SQLite, APScheduler (`uv`, `pytest`)
- **Frontend:** React 18, Vite
- **Deployment:** Docker / Docker Compose (`http://localhost:8080`) + GitHub Pages static demo
- **Architecture:** Self-hosted, share-count-only (zero fiat `$` in UI), zero cloud telemetry

---

## Interconnected Notes

- [[centrd|Centrd: A Pottery Throwing Diary]]
- [[open-camp|open-camp: Creative Commons Music Discovery & YouTube Attribution Manager]]
- [[ftms-rower]]
- [[qr8]]
