<div align="center">

# H.A.V.E. — Autonomous Media Pipeline

*Turning a ~20-hour/week manual video editing workflow into a structured, script-driven Python pipeline.*

![Python](https://img.shields.io/badge/Python-3.10%2B-1B365D?style=flat-square&logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/UI-PySide6-0F766E?style=flat-square&logo=qt&logoColor=white)
![FFmpeg](https://img.shields.io/badge/Render-FFmpeg-EA580C?style=flat-square&logo=ffmpeg&logoColor=white)
![Whisper](https://img.shields.io/badge/Sync-Whisper-334155?style=flat-square)

**[View Repository →](https://github.com/sharshad1527/H.A.V.E)**

</div>

---

## Objective

Traditional video editing involves repetitive track snapping, manual audio syncing, and repeated visual placement. The goal of this pipeline was to convert a ~20-hour/week manual editing workflow into a structured local data pipeline where human effort stays focused on curation and final review.

---

## System Architecture

```mermaid
flowchart TD
    classDef aiEngine fill:#18181b,stroke:#ea580c,stroke-width:2px,color:#f8fafc;
    classDef guiApp fill:#292524,stroke:#ea580c,stroke-width:2px,color:#f8fafc;
    classDef database fill:#1c1917,stroke:#94a3b8,stroke-width:2px,color:#f8fafc;
    classDef renderCore fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;

    subgraph S1 ["Stage 1 · Content Ingestion"]
        direction TB
        A1("Topic Idea") --> A2("Deep Research")
        A2 --> A3("Scripting Engine")
        A3 --> A4("Editor Lines")
        A3 --> A5("Visual Prompts")
        A3 --> A6("SEO Metadata")
        class A1,A2,A3,A4,A5,A6 aiEngine;
    end

    subgraph S2 ["Stage 2 · Asset Collection"]
        direction TB
        B1["Prompt Batch Input"] --> B2["Raw Visual Assets Folder"]
        class B1,B2 database;
    end

    subgraph S3 ["Stage 3 · Data Bridge"]
        direction TB
        C1{"ExpressoSort GUI"}:::guiApp
        C1 -->|"Maps & Serializes"| C2[("Master Routing CSV")]:::database
    end

    subgraph S4 ["Stage 4 & 5 · H.A.V.E. Render Matrix"]
        direction TB
        D2["Local Whisper STT"]:::aiEngine -->|"Word-Level Timestamps"| D1{"H.A.V.E. Matrix"}:::guiApp
        D1 -->|"Parallel Chunks"| D3["FFmpeg Subprocess Threads"]:::renderCore
        D3 -->|"Concat Demuxer"| D4(["Final Rendered Video"])
        class D4 renderCore;
    end

    A5 --> B1
    A4 --> C1
    B2 --> C1
    C2 --> D1
```

---

## Pipeline Stages

### Stage 1 · Structured Ingestion (`engine.md`)
Instead of loose ad-hoc chat prompts, the pipeline starts with a structured prompt chain that produces deterministic outputs:
1. **Topic Generation:** Finds niche video concepts.
2. **Research:** Gathers facts and references before scripting.
3. **Scripting:** Drafts the narration aligned to the research.
4. **Data Splitting:** Breaks the script into isolated **Editor Lines**, **Visual Prompts**, and **SEO Metadata** (tags, description, hashtags).

### Stage 2 · Asset Collection
Visual prompts generated in Stage 1 are collected into a structured local folder of raw images, indexed sequentially so the sorting bridge can pair each file with its script line without manual renaming.

### Stage 3 · ExpressoSort Data Bridge
Raw image folders cannot be fed straight into an automated renderer. **ExpressoSort** (PySide6) solves this mapping step:
- **State-driven carousel:** Displays `[Previous]`, `[Active]`, and `[Next]` assets side by side.
- **Line indexing:** Aligns incoming images with chronological script lines from Stage 1.
- **CSV serialization:** Compiles a master routing CSV pairing each asset path with its exact script line.

### Stage 4 · H.A.V.E. Render Matrix & Whisper Sync
Instead of a horizontal drag-and-drop timeline, **H.A.V.E.** treats the video as structured row data:

![H.A.V.E. Main UI](https://raw.githubusercontent.com/sharshad1527/H.A.V.E/main/assets/images/main_ui.png)

- **Word-level alignment:** Runs OpenAI Whisper locally and matches transcripts to CSV script lines using `rapidfuzz` to calculate cut timestamps.
- **Dynamic captions:** Generates `.ass` subtitle files with active word highlighting from Whisper word timestamps.
- **Silence trimming:** Detects dead-air gaps between lines to tighten pacing automatically.
- **Per-clip overrides:** Property inspector supports entry transitions, pan/zoom effects, cropping, and caption toggles.

### Stage 5 · Parallel FFmpeg Assembly
Putting every filter and animation into a single huge FFmpeg graph gets fragile and memory-heavy. Instead, the renderer splits the job:
1. **Parallel chunk encoding:** Spawns FFmpeg CLI subprocesses across threads (`ThreadPoolExecutor`) to encode each clip into MPEG-TS segments with trim and animation filters.
2. **Stream concat:** Joins segments with FFmpeg's `concat` demuxer.
3. **Final mux & captions:** Merges the voiceover audio track and burns the `.ass` subtitles into the final MP4.

### Stage 6 · Pre-Flight Thumbnail Prep (`PyThumb-Optimizer`)
A lightweight companion PySide6 utility crops, resizes (`1280×720`), and compresses thumbnails to stay under YouTube's 2 MB upload limit without relying on web editors.

---

<div align="center">
  <sub><a href="./README.md">← Back to Profile README</a></sub>
</div>
