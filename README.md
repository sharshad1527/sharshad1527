<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-dark.svg" alt="Harshad Sundar - Application Security, Python Automation, Self-Hosted Systems" width="100%">
  </picture>

  <br><br>

  <a href="https://linkedin.com/in/sharshad1527"><img src="https://img.shields.io/badge/LinkedIn-1B365D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" height="26"/></a>
  <a href="mailto:dev.sharshad1527@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" height="26"/></a>
  <img src="https://img.shields.io/badge/TryHackMe-AoC%202025%20Verified-0F766E?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe AoC 2025" height="26"/>
</div>

<br>

<table>
  <tr>
    <td width="54%" valign="top">
      <h3>About</h3>
      <p>
        Self-taught developer finishing 12th grade (NIOS, 2027) and running Linux daily since 2021.
        I use AI tools to move faster, while putting the real time into the fundamentals: reading network traffic, tracing code paths, and fixing root causes when systems break.
      </p>
      <ul>
        <li><b>Running live:</b> Local LLM redaction proxy &amp; WebRTC voice agent on Oracle ARM64</li>
        <li><b>Security focus:</b> Request inspection, broken access control, safe file handling, OWASP Top 10</li>
        <li><b>Active labs:</b> TryHackMe Advent of Cyber 2026 (in progress)</li>
      </ul>
    </td>
    <td width="46%" valign="top">
      <h3>Core Toolkit</h3>
      <p>
        <img src="https://skillicons.dev/icons?i=python,bash,linux,fastapi,sqlite,git,qt,react,ts,java&perline=5" alt="Tech Stack Icons" />
      </p>
      <sub>
        <b>Primary:</b> Python, Bash, Linux, Chrome DevTools<br>
        <b>Media &amp; Voice:</b> FFmpeg, Whisper, LiveKit, PySide6<br>
        <b>Earlier / Project stack:</b> TypeScript/React (MV3), Java (2021 Android)
      </sub>
    </td>
  </tr>
</table>

---

## Featured Systems & Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>DLP Sandbox Gateway</h3>
      <sub><code>RUNNING · PRIVATE</code> &nbsp;·&nbsp; Python · FastAPI · SQLite WAL · Faker</sub>
      <p>
        Local reverse proxy sitting between LLM clients and an upstream model router. Masks API keys (prefix &amp; randomness checks), PII, and custom DB terms with consistent fake placeholders before prompts leave the server, then restores real values in regular and split SSE streaming replies.
      </p>
      <p>Coordinates VPN egress IP rotation across 4 Uvicorn workers using file locking (<code>fcntl.flock</code>) and an hourly cap on rate-limit (HTTP 429) errors.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Hermes Voice Agent</h3>
      <sub><code>RUNNING · PRIVATE</code> &nbsp;·&nbsp; Python · Matrix · LiveKit · ONNX</sub>
      <p>
        Self-hosted WebRTC voice &amp; video calling service on Oracle ARM64 bridging Matrix (MSC3401) and LiveKit rooms. Uses background noise filtering, Silero VAD v5 speech detection (for natural barge-in), and 20 ms monotonic audio pacing.
      </p>
      <p>Routes live calls through Gemini Live (with tool calling &amp; scheduled reminder callbacks) and falls back to Groq Whisper / Moonshine Base STT and Azure Edge / Kokoro-82M TTS.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/sharshad1527/H.A.V.E">H.A.V.E.</a></h3>
      <sub><code>PUBLIC · GPLv3</code> &nbsp;·&nbsp; Python · PySide6 · FFmpeg · Whisper</sub>
      <p>
        Automated a ~20-hour/week manual video editing workflow by syncing visuals to Whisper word timestamps, generating highlighted <code>.ass</code> captions, and rendering clips in parallel with FFmpeg.
      </p>
      <p>Includes a desktop UI, a headless CLI, and an experimental MCP server with project-scoped file access, external API key storage, and caption text cleanup.</p>
      <a href="./HAVE_AUTONOMOUS_PIPELINE.md">Read architecture notes →</a>
    </td>
    <td width="50%" valign="top">
      <h3>Flow NextGen</h3>
      <sub><code>OFFLINE · 40–50 INSTALLS</code> &nbsp;·&nbsp; Chrome MV3 · React · Supabase RLS</sub>
      <p>
        Browser extension built to queue bulk prompts and auto-download media from Google Flow by inspecting internal batch requests and streaming responses in Chrome DevTools.
      </p>
      <p>Found a client-side limit bypass during self-testing (sending a negative count bypassed the free tier) and moved quota checks to Supabase RLS on the backend. Currently offline after upstream API and policy changes.</p>
    </td>
  </tr>
</table>

<details>
  <summary><b>Architecture Flows (DLP Proxy &amp; Hermes Voice)</b></summary>
  <br>

  **DLP Sandbox Gateway**
  ```mermaid
  flowchart LR
    A["LLM Client"] --> B["FastAPI Proxy (127.0.0.1:8443)"]
    B --> C["Mask Keys, PII & Custom Terms"]
    C --> D[("SQLite WAL")]
    C --> E["Upstream Router"]
    E -->|"HTTP 429 IP limit"| F["fcntl.flock: Rotate VPN IP"]
    F --> E
    E --> G["Restore Values (JSON & SSE)"]
    G --> A
  ```

  **Hermes Voice Agent**
  ```mermaid
  flowchart LR
    A["Matrix + LiveKit Room"] --> B["Noise Filter + Silero VAD v5"]
    B -->|"Primary"| C["Gemini Live (Tools + Callbacks)"]
    B -->|"Fallback"| D["Groq Whisper / Moonshine Base"]
    D --> E["LLM"]
    E --> F["Azure Edge / Kokoro-82M"]
    C --> G["20 ms Audio Pacer"]
    F --> G
    G --> A
  ```
</details>

<details>
  <summary><b>More Public Repos &amp; Earlier Journey (2019–2026)</b></summary>
  <br>

  - **[HIVE-NextGen](https://github.com/sharshad1527/HIVE-NextGen)** *(Paused pre-alpha, GPLv3)* — PySide6/PyAV desktop video editor prototype with timeline UI, background FFmpeg proxies, safe archive extraction, HTTPS-only remote catalog downloads, and companion JSON effects store ([HIVE-Effects-Store](https://github.com/sharshad1527/HIVE-Effects-Store)).
  - **[DailySelfieV2](https://github.com/sharshad1527/DailySelfieV2)** *(WIP)* — PySide6 daily photo app with a custom theming engine that parses Google Material Theme Builder JSON exports.
  - **[Oracle-Capacity-Sentinel](https://github.com/sharshad1527/Oracle-Capacity-Sentinel)** — Adapted cross-platform Python/Bash automation tool I ran for ~2 months for Oracle Cloud capacity polling before switching to PAYG.
  - **2024–2025:** Reverse-engineering fundamentals, protocol analysis, and hands-on web security labs.
  - **2023:** Linux infrastructure tinkering (automated Waydroid setup scripts in Bash) and Burp Suite / OWASP Top 10 study.
  - **2021:** Built an Android chat app in Java &amp; Firebase (voice/video calls and message reactions) and early Python GUI/OpenCV experiments.
  - **2019–2020:** Started in Termux on Android, learned Lua scripting and basic game/memory exploration, and experimented with Unity, Unreal Engine, and Blender.
</details>

---

## Certifications & Labs

<table>
  <tr>
    <td width="62%" valign="top">
      <ul>
        <li><b>TryHackMe Advent of Cyber 2025</b> — 24 hands-on challenges across web exploitation, network forensics, and defensive security<br><sub>Certificate ID: <code>THM-2BGHUQRNUB</code></sub></li>
        <li><b>TryHackMe Advent of Cyber 2026</b> — In progress</li>
        <li><b>Self-directed labs:</b> TryHackMe, Hack The Box, PortSwigger Web Security Academy, Metasploitable</li>
      </ul>
    </td>
    <td width="38%" align="center" valign="middle">
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sharshad1527&layout=compact&theme=transparent&hide_border=true&title_color=1B365D&text_color=64748B" alt="Top Languages" width="100%" />
    </td>
  </tr>
</table>
