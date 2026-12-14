---
title: "open-camp: Creative Commons Music Discovery & YouTube Attribution Manager"
date: 2026-12-13
tags:
  - software
  - self-hosted
  - local-first
  - video-editing
  - music
  - creative-commons
  - digital-garden
status: evergreen
---

# open-camp

> *Creative Commons music discovery, playlist curation, and YouTube TASL attribution manager for video creators.*

**open-camp** ([`mosswild/open-camp`](https://github.com/mosswild/open-camp)) is a free, MIT-licensed, two-tool web application built for finding Creative Commons and royalty-free music on Bandcamp, organizing candidate tracks across active video edits, and generating ready-to-paste YouTube TASL (*Title, Author, Source, License*) attribution blocks.

---

## Why I Built It

Finding Creative Commons music on Bandcamp for video editing is normally slowed down by single-tag search limits, unclear license terms, and having to buy or download albums before knowing whether a track actually fits an edit.

`open-camp` is designed around a 4-stage creator workflow:

1. **Discover & Stash on the Go:** Filter Bandcamp releases by license (`CC0`, `CC BY`, `CC BY-NC`, `CC BY-SA`, `CC BY-NC-SA`, plus Royalty-Free) and stacked genre/mood tags, audition tracks in a persistent floating player, and save promising finds to **General Stash** or a named project playlist.
2. **Sync Home to Persistent SQLite Storage:** Since mobile browser `localStorage` can be wiped, tap **Sync with Home Server** on home Wi-Fi to perform a 1-tap two-way LAN merge with your self-hosted SQLite database (`opencamp.db`).
3. **Shortlist Across Multiple Videos:** Review **General Stash** or pinned go-to playlists at your desk and route candidates into dedicated **Cue Sheet** playlists for each active video project.
4. **Buy Only What You Need & Copy Credits:** Audition against your cut, click through to Bandcamp to claim/download lossless WAV/FLAC files *only* for final selections, mark **`✓ Used in Cut`**, and copy the combined YouTube TASL attribution block into your video description.

---

## Two-Tool Architecture

- **Tool A — Public Web App (GitHub Pages):** A standalone, mobile-friendly PWA (`index.html`, `app.js`, `style.css`, `manifest.json`) powered by a static chunked catalog (`data/catalog.json`). Playlists and notes live in `localStorage` with JSON export/import and optional 1-tap LAN sync to a Studio Server.
- **Tool B — Self-Hosted Studio Server (Docker / Synology NAS):** Runs the same frontend backed by **FastAPI + Uvicorn + SQLite** (`server.py`, `DATA_DIR=/config/data/opencamp.db`) following the LinuxServer `PUID`/`PGID` container convention. Unlocks persistent SQLite storage, 1-tap LAN sync (`/sync`), Bandcamp wishlist/playlist import & export, and the **`⚙ Scraper`** manager.

---

## Core Features

- **Multi-Source Discovery & Seeding (`scraper.py`):** Combines Bandcamp Discover/tag scraping (`py_bandcamp` with `curl_cffi` stealth transport to handle Fastly bot challenges) with `--seed-ccbc` (`handeyeco/cc-bc`) and `--seed-musicbrainz` (MusicBrainz WS/2 CC URL relationships + `seen_mbids` cache).
- **Residential IP Scraping + GitHub Auto-Push:** Runs scheduled or on-demand scrapes from a home server's residential IP, deduplicates via `seen_urls` in SQLite, and commits updated catalog chunks directly to GitHub via the Contents API.
- **Cue Sheet Playlists & Vibe Notes:** Supports both individual tracks and full albums, per-track timestamps/vibe notes, `Used in Cut` toggles, and active/archived project states.
- **YouTube TASL Attribution Generator:** Automatically formats `Title`, `Author`, `Source`, `License`, and any artist-specific `custom_credit_note` into a clean description block.
- **Crate Digger / Sunlit Indie UI:** Responsive 3-column Cue Sheet layout with dark mode, mobile PWA support, and Settings modal.

---

## Tech Stack

- **Backend:** Python 3.12, FastAPI, Uvicorn, Pydantic, SQLite (`opencamp.db`)
- **Scraping & Metadata:** `py_bandcamp`, `curl_cffi`, `requests`, `beautifulsoup4`
- **Frontend:** Vanilla JS (`app.js`), HTML5 PWA (`index.html`, `manifest.json`), CSS (`style.css`)
- **Deployment:** Docker / Docker Compose (`python:3.12-alpine`, `su-exec`, LinuxServer-style `/config` volume) + GitHub Pages

---

## Interconnected Notes

- [[current-software-foss-alternatives|Creative & Maker Software Stack (and FOSS Alternatives)]]
- [[centrd|Centrd: A Pottery Throwing Diary]]
- [[ftms-rower]]
- [[qr8]]
