---
title: Creative & Maker Software Stack (and FOSS Alternatives)
date: 2026-12-13
tags:
  - software
  - foss
  - cad
  - maker-workflow
  - video-editing
  - digital-garden
status: evergreen
---
This is an inventory of the creative, CAD, and fabrication software I use on my Mac, alongside free and open-source (FOSS) alternatives—including established open-source projects and newer Rust/AI-native tools in the **ArtCraft** (`storytold`) ecosystem.

My workflow spans 3D modeling, 2D vector prep, laser/CNC toolpath generation, and video editing. Below is a comparison of the tools, followed by my personal notes on what I'm switching away from, what I'm keeping, and why.

## Stack Overview & Trade-offs

| Domain | Current Tool | FOSS Alternative(s) | Advantages Over Current Tool | Trade-offs & Limitations |
| :--- | :--- | :--- | :--- | :--- |
| **2D Vector & Layout** | **Affinity Designer** | **VectorCraft** (ArtCraft)<br>**Inkscape** | • **Open & scriptable:** VectorCraft uses a documented JSON native format (`.vectorcraft`), first-class SVG/PDF export, exact curve booleans, and an MCP/CLI control channel.<br>• **Cross-platform & web:** Runs natively on macOS/Linux/Windows and in the browser via WebAssembly.<br>• **Inkscape:** Mature SVG standard with extensive laser-cutting and plotting extensions. | • **Early maturity:** VectorCraft is under active development, with occasional quirks in pattern editing and pen curves compared to mature suites.<br>• **Print & hybrid polish:** Neither matches Affinity Designer's GPU responsiveness, CMYK/spot print prep, or seamless vector/pixel persona switching. |
| **Video Editing** | **DaVinci Resolve** | **FilmCraft** (ArtCraft)<br>**Kdenlive** | • **No feature paywalls:** Fully open-source (MIT/Apache-2.0) with no paid Studio tier gating hardware-accelerated codecs or noise reduction.<br>• **Lightweight & agent-ready:** FilmCraft is pure Rust with CLI and MCP automation support; Kdenlive runs with low hardware overhead on Linux and macOS. | • **Early alpha stability:** FilmCraft has active issue trackers for timeline zoom glitches, incomplete workspace layouts, and codec edge cases.<br>• **Missing finishing suites:** Neither approaches Resolve's node-based color grading, Fairlight audio mixing, or Fusion VFX. |
| **3D Parametric CAD** | **SolidCraft** *(FOSS)*<br>*(replacing **Fusion 360**)* | **FreeCAD** (v1.0+) | • **Mature geometry kernel:** Built on OpenCascade (OCCT), handling complex fillets, chamfers, and lofted surfaces more reliably.<br>• **Integrated workbenches:** Includes native 2D technical drawings (TechDraw), FEM simulation, and built-in CAM/CNC toolpaths. | • **Steeper UX:** Disjointed workbench switching and a heavier interface compared to SolidCraft's streamlined feature timeline.<br>• **Desktop-only:** No lightweight browser/WebAssembly build. |
| **2D Drafting & CAM** | **Rayforge** *(FOSS)*<br>*(replacing **LightBurn**)* | **CADCraft** (ArtCraft) | • **Dedicated 2D drafting & batching:** AutoCAD-style command-line 2D drafting plus `cadcraft-cli` for scripted DWG/DXF conversions before importing geometry into Rayforge. | • **Geometry only:** CADCraft strictly handles 2D CAD drafting—it has no laser/CNC toolpath generation, camera alignment, or machine G-code control. |

## Domain Notes & Migration Decisions

### 2D Vector & Layout — Affinity Designer

* **Why I chose it:** Originally picked up Affinity (and later bought Affinity 2) for its one-time purchase model during a wave of industry-wide subscriptions. The company has since moved to offering its entire software suite for free.
* **Where it stands:** Remains much faster and more reliable than FOSS alternatives for intricate multi-artboard layouts and print prep. Because it's free, there's little motivation to switch—though **VectorCraft** is useful as a scriptable sidecar for automated SVG cleanup or MCP-driven geometry.

### Video Editing — DaVinci Resolve

* **Where I'm at:** Still a noob with Resolve and haven't even begun to scratch the surface of what it can do. Even though many creators lean toward paid tools like Premiere Pro, Resolve is free and already far more capable than what I currently need.
* **Where it stands:** Remains my go-to for high-bitrate timelines and color/audio headroom. Because it's free, switching to **FilmCraft** or **Kdenlive** isn't a priority.

### 3D Parametric CAD — SolidCraft (Replacing Fusion 360)

* **Fusion 360:** Where I started my CAD journey, but it has gotten worse every year—increasingly bloated, very slow on my Mac, and locking more features behind an absurd subscription fee.
* **FreeCAD:** Tried picking it up and dropping it multiple times, but the workflow and UI always felt frustrating to use.
* **SolidCraft:** A coworker recently reintroduced me to it (it wasn't as mature when I first heard about it). Trying it again was a huge surprise—especially the AI workflow via Antigravity/Gemini, where short descriptions or even an image can produce functional 3D models without much manual UI work. When using the app directly, it also feels much closer to Fusion 360 than FreeCAD does.

### Laser Cutting & CAM — Rayforge (Replacing LightBurn)

* **LightBurn → Rayforge:** Previously used LightBurn for my laser cutter, but its updates are gated behind yearly renewal payments that have gotten more expensive. I'm planning to move to **Rayforge** (FOSS), which pairs cleanly with SolidCraft for parametric parts and laser/CNC jobs.
* **Sidecar fit:** **CADCraft** (`cadcraft-cli`) can serve as a lightweight, scriptable sidecar for batch DWG/DXF conversion and cleanup before importing geometry into Rayforge.

## Overall Takeaway

* **Where I'm moving to FOSS:** **3D CAD (Fusion 360 → SolidCraft)** and **laser CAM (LightBurn → Rayforge)**—where subscriptions, bloat, or yearly update paywalls pushed me to leave, and where the open-source alternatives (especially SolidCraft's AI-assisted workflow) genuinely improve on the experience.
* **Where I'm staying put:** **Affinity Designer** and **DaVinci Resolve**. Since both are essentially free now and far more polished than current FOSS equivalents, I'm not motivated to switch away from them.
* **How ArtCraft fits today:** Rather than full GUI replacements, tools like **VectorCraft** and **CADCraft** (`cadcraft-cli`) work best as lightweight, scriptable CLI/MCP sidecars feeding into the rest of the stack.
