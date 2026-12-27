<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/poster-dark.svg?v=2">
    <source media="(prefers-color-scheme: light)" srcset="./assets/poster-light.svg?v=2">
    <img src="./assets/poster-dark.svg?v=2" alt="Harshad Sundar - Systems & Projects Bento Poster" width="100%">
  </picture>

  <br><br>

  <a href="https://github.com/sharshad1527/H.A.V.E"><img src="https://img.shields.io/badge/H.A.V.E.-0F766E?style=flat-square&logo=github&logoColor=white" alt="H.A.V.E." /></a>
  <a href="./HAVE_AUTONOMOUS_PIPELINE.md"><img src="https://img.shields.io/badge/H.A.V.E.%20Architecture-1B365D?style=flat-square" alt="H.A.V.E. Architecture" /></a>
  <a href="https://github.com/sharshad1527/HIVE-NextGen"><img src="https://img.shields.io/badge/HIVE--NextGen-334155?style=flat-square&logo=github&logoColor=white" alt="HIVE-NextGen" /></a>
  <a href="https://github.com/sharshad1527/DailySelfieV2"><img src="https://img.shields.io/badge/DailySelfieV2-334155?style=flat-square&logo=github&logoColor=white" alt="DailySelfieV2" /></a>
  <a href="https://github.com/sharshad1527/Oracle-Capacity-Sentinel"><img src="https://img.shields.io/badge/Oracle--Sentinel-334155?style=flat-square&logo=github&logoColor=white" alt="Oracle-Capacity-Sentinel" /></a>
  <a href="https://github.com/sharshad1527/PyThumb-Optimizer"><img src="https://img.shields.io/badge/PyThumb-334155?style=flat-square&logo=github&logoColor=white" alt="PyThumb-Optimizer" /></a>
  <a href="https://github.com/sharshad1527/meta-rayban-converter"><img src="https://img.shields.io/badge/meta--rayban-334155?style=flat-square&logo=github&logoColor=white" alt="meta-rayban-converter" /></a>
</div>

<br>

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
  <summary><b>Certifications, Labs &amp; Core Toolkit</b></summary>
  <br>

  - **TryHackMe Advent of Cyber 2025** — 24 hands-on challenges across web exploitation, network forensics, and defensive security (`THM-2BGHUQRNUB`)
  - **TryHackMe Advent of Cyber 2026** — In progress
  - **Self-directed labs:** TryHackMe, Hack The Box, PortSwigger Web Security Academy, Metasploitable
  - **Toolkit:**
    <br><img src="https://skillicons.dev/icons?i=python,bash,linux,fastapi,sqlite,git,qt,react,ts,java&perline=10" alt="Tech Stack Icons" />
</details>

<br>

<div align="center">
  <a href="https://linkedin.com/in/sharshad1527"><img src="https://img.shields.io/badge/LinkedIn-1B365D?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" height="26"/></a>
  &nbsp;
  <a href="mailto:dev.sharshad1527@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" height="26"/></a>
  &nbsp;
  <img src="https://img.shields.io/badge/TryHackMe-AoC%202025%20Verified-0F766E?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe AoC 2025" height="26"/>
</div>
