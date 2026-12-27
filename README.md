<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/poster-dark.svg?v=8">
    <source media="(prefers-color-scheme: light)" srcset="./assets/poster-light.svg?v=8">
    <img src="./assets/poster-dark.svg?v=8" alt="Harshad Sundar - Building systems, automating workflows, and reverse-engineering the fundamentals" width="100%">
  </picture>

  <a href="https://github.com/sharshad1527/H.A.V.E"><img src="https://img.shields.io/badge/H.A.V.E.-0F766E?style=flat-square&logo=github&logoColor=white" alt="H.A.V.E." /></a>
  <a href="./HAVE_AUTONOMOUS_PIPELINE.md"><img src="https://img.shields.io/badge/H.A.V.E.%20Architecture-1B365D?style=flat-square" alt="H.A.V.E. Architecture" /></a>
  <a href="https://github.com/sharshad1527/HIVE-NextGen"><img src="https://img.shields.io/badge/HIVE--NextGen-334155?style=flat-square&logo=github&logoColor=white" alt="HIVE-NextGen" /></a>
  <a href="https://github.com/sharshad1527/DailySelfieV2"><img src="https://img.shields.io/badge/DailySelfieV2-334155?style=flat-square&logo=github&logoColor=white" alt="DailySelfieV2" /></a>
  <a href="https://github.com/sharshad1527/Oracle-Capacity-Sentinel"><img src="https://img.shields.io/badge/Oracle--Sentinel-334155?style=flat-square&logo=github&logoColor=white" alt="Oracle-Capacity-Sentinel" /></a>
  <a href="https://github.com/sharshad1527/PyThumb-Optimizer"><img src="https://img.shields.io/badge/PyThumb-334155?style=flat-square&logo=github&logoColor=white" alt="PyThumb-Optimizer" /></a>
  <a href="https://github.com/sharshad1527/meta-rayban-converter"><img src="https://img.shields.io/badge/meta--rayban-334155?style=flat-square&logo=github&logoColor=white" alt="meta-rayban-converter" /></a>

  <a href="https://linkedin.com/in/sharshad1527"><img src="https://img.shields.io/badge/LinkedIn-065F46?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" height="26"/></a>
  &nbsp;
  <a href="mailto:dev.sharshad1527@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" height="26"/></a>
  &nbsp;
  <img src="https://img.shields.io/badge/TryHackMe-AoC%202025%20Verified-B45309?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe AoC 2025" height="26"/>
</div>

<details>
  <summary><b>Plain Text Version &amp; Full Notes (if SVG doesn't load)</b></summary>
  <br>

### Harshad Sundar
**Building systems · Automating workflows · Application security**

Bridging the gap between AI-assisted development and core computer science fundamentals. I am a self-taught developer focused on Python architecture, headless automation, and application security. I learn by reverse-engineering software, optimizing complex systems, and building desktop tools to solve my own bottlenecks.

---

### Featured Systems & Projects

- **DLP Sandbox Gateway** *(Running, Private)* — `Python · FastAPI · Uvicorn · SQLite WAL · Faker`  
  Local reverse proxy between LLM clients and an upstream model router. Masks API keys (prefix and randomness checks), PII, and custom DB terms with consistent fake placeholders before prompts leave the server, then restores real values across JSON and split SSE streaming chunks. Coordinates VPN egress IP rotation across 4 Uvicorn workers using `fcntl.flock` and an hourly cap on non-account HTTP 429 errors.

- **Havia Voice Agent** *(Running, Private)* — `Python · Matrix · LiveKit · Silero VAD v5 · ONNX`  
  Self-hosted WebRTC voice and video calling agent on Oracle ARM64 bridging Matrix (MSC3401) and LiveKit rooms. Uses background noise filtering, Silero VAD v5 barge-in detection, and 20 ms monotonic audio pacing. Primary calls route through Gemini Live (with tool calling and scheduled reminder callbacks); fallbacks use Groq Whisper / Moonshine Base STT and Azure Edge / Kokoro-82M TTS.

- **[H.A.V.E. Video Pipeline](https://github.com/sharshad1527/H.A.V.E)** *(Public, GPLv3)* — `Python · PySide6 · Whisper · FFmpeg`  
  Automated a ~20-hour/week manual editing workflow by syncing visuals to Whisper word timestamps, generating highlighted `.ass` captions, and rendering clips in parallel via FFmpeg subprocess filter graphs. Includes a desktop UI, a headless CLI, and an experimental MCP server with project-scoped file access, external API key storage, and caption text cleanup. [Read architecture notes →](./HAVE_AUTONOMOUS_PIPELINE.md)

- **Flow NextGen** *(Offline, 40–50 installs)* — `Chrome MV3 · React · TypeScript · Supabase RLS`  
  Browser extension built to queue bulk prompts and auto-download media from Google Flow by inspecting internal batch requests and streaming replies in Chrome DevTools. Found a client-side limit bypass during self-testing (sending a negative count bypassed the free tier) and moved quota enforcement to Supabase RLS on the backend. Currently offline after upstream API and store policy changes.

---

### AppSec, Red Teaming & Certifications

- **Focus areas:** OWASP Top 10, request inspection & modification, broken access control / Supabase RLS, path traversal, safe archive extraction, input validation, protocol analysis, Burp Suite, hands-on CTF labs
- **TryHackMe Advent of Cyber 2025** — Completed 24 hands-on challenges across web exploitation, network forensics, and defensive security (`THM-2BGHUQRNUB`)
- **TryHackMe Advent of Cyber 2026** — In progress
- **Lab platforms:** TryHackMe, Hack The Box, PortSwigger Web Security Academy, Metasploitable

---

### More Public Repos & Earlier Journey (2019–2026)

- **[HIVE-NextGen](https://github.com/sharshad1527/HIVE-NextGen)** *(Paused pre-alpha, GPLv3)* — PySide6/PyAV desktop editor prototype with timeline UI, FFmpeg proxies, safe archive extraction, HTTPS-only catalog downloads, and companion [HIVE-Effects-Store](https://github.com/sharshad1527/HIVE-Effects-Store).
- **[DailySelfieV2](https://github.com/sharshad1527/DailySelfieV2)** *(WIP)* — PySide6 daily photo app with a custom theming engine driven by Google Material Theme Builder JSON exports.
- **[Oracle-Capacity-Sentinel](https://github.com/sharshad1527/Oracle-Capacity-Sentinel)** — Adapted cross-platform Python/Bash automation tool run for ~2 months for Oracle Cloud capacity polling before switching to PAYG.
- **[PyThumb-Optimizer](https://github.com/sharshad1527/PyThumb-Optimizer)** — PySide6 utility to crop, stretch, and compress YouTube thumbnails to 1280×720 under the 2 MB limit.
- **[meta-rayban-converter](https://github.com/sharshad1527/meta-rayban-converter)** — Client-side browser tool and Python CLI for resizing photos and writing Ray-Ban Meta camera EXIF tags locally.
- **2024–2025:** Reverse-engineering fundamentals, protocol analysis, and hands-on web security labs.
- **2023:** Linux infrastructure tinkering (automated Waydroid setup scripts in Bash) and Burp Suite / OWASP Top 10 study.
- **2021:** Built an Android chat app in Java & Firebase (voice/video calls and message reactions) and early Python GUI/OpenCV experiments.
- **2019–2020:** Started in Termux on Android, GameGuardian (Lua scripting), Unity, Unreal Engine, and Blender.

</details>
