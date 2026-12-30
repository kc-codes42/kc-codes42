<h1 align="center">
  <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="30px"> Hi there, I'm Kaustubh
</h1>

<div align="center">

**Computer Science Engineering Student &middot; Full-Stack Developer &middot; Aspiring Application Security Engineer**

Building full-stack systems, secure API architectures, and practical local-AI tooling through deliberate engineering practice.

<br />

[![Portfolio](https://img.shields.io/badge/Portfolio-kc--codes42.github.io-1f2937?style=flat-square&logo=googlechrome&logoColor=white)](https://kc-codes42.github.io/Kaustubh/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kaustubh--c-0A66C2?style=flat-square)](https://www.linkedin.com/in/kaustubh-c-5304b2252/)
[![Email](https://img.shields.io/badge/Email-kaustubhchauhan308%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:kaustubhchauhan308@gmail.com)
![Location](https://img.shields.io/badge/India-IST-475569?style=flat-square)

</div>

---

## About Me

I am a Computer Science Engineering student from India focused on full-stack development, backend architecture, and application security. I started programming in 2018 with C and C++, moved into Java and Kotlin/Jetpack Compose Android development, and now spend most of my time building Python/FastAPI and Next.js/TypeScript systems with security and local AI built in from the ground up.

- **Current Focus:** API security, deterministic threat detection, incident response workflows, and advisory local-LLM integration
- **Flagship Work:** Designing a multi-layer FastAPI secure API gateway with 11 threat detectors, automated defense controls, and four role-specific Next.js consoles
- **Engineering Style:** Preference for reproducible testing, explicit architecture, privacy-first local AI (Ollama, Whisper), and clear separation between prototypes and production hardening
- **Looking To:** Learn from security-minded engineering teams and collaborate on full-stack, backend, and application security projects

---

## Areas of Interest

| Area | What I Build & Study |
| :--- | :--- |
| **Application Security** | Injection, authorization (BOLA/BFLA), SSRF, and API abuse detection; role-based access control and audit logging |
| **Secure API Development** | Reverse-proxy gateways, JWT/API-key auth lifecycles, Redis-backed rate limiting, and runtime security config validation |
| **Full-Stack Engineering** | End-to-end applications across Next.js, React, TypeScript, FastAPI, Express, Spring Boot, and PostgreSQL/Supabase |
| **AI-Powered Applications** | Non-blocking advisory LLM workers via Ollama, offline speech/avatar pipelines, and citation/hallucination verification |
| **Backend Architecture** | Multi-service systems, event correlation, CRDT real-time sync, async queues, and reproducible performance benchmarking |

---

## Featured Projects

### Flagship Project

<table>
  <tr>
    <td>
      <h3>Secure API Gateway with AI-Based Threat Detection</h3>
      <p>
        <img src="https://img.shields.io/badge/Private_Repository-334155?style=flat-square" alt="Private Repository" />
        <img src="https://img.shields.io/badge/Status-Active_Development-0f766e?style=flat-square" alt="Active Development" />
        <img src="https://img.shields.io/badge/Focus-AppSec_%26_API_Security-1e3a8a?style=flat-square" alt="AppSec and API Security" />
      </p>
      <p>
        <strong>Problem:</strong> APIs are frequently exposed to injection, broken authorization, and abuse attacks, while security analysts face noisy alerts and blocking LLM latency when adding AI to request paths.
      </p>
      <p>
        <strong>Solution:</strong> A multi-layered FastAPI reverse-proxy gateway that scans authenticated traffic deterministically, triggers automated defensive actions, correlates SOC events into attack chains, and offloads advisory LLM log analysis to a non-blocking Ollama worker.
      </p>
      <ul>
        <li><strong>11 Threat Detectors:</strong> SQLi, XSS, Path Traversal, Command Injection, NoSQLi, Brute Force, API Abuse/Rate Limits, BFLA, BOLA (IDOR), Sensitive Flow Abuse, and SSRF</li>
        <li><strong>Auth &amp; Defense Controls:</strong> PyJWT Bearer auth, bcrypt hashing, static &amp; DB-backed API keys, RBAC, IP blocking/unblocking, key revocation, and session termination</li>
        <li><strong>Advisory AI Pipeline:</strong> Bounded <code>asyncio.Queue</code> worker calling Ollama so LLM inference never blocks live request/response traffic</li>
        <li><strong>Multi-Console UI &amp; Verification:</strong> Four Next.js 16 consoles (Org Admin/Security, Developer Portal, SOC Analyst, Super Admin), standalone DB viewer, <code>pytest</code> suite, and non-AI baseline benchmarks</li>
      </ul>
      <p>
        <code>Python 3.12</code> &middot; <code>FastAPI</code> &middot; <code>SQLAlchemy</code> &middot; <code>PostgreSQL</code> &middot; <code>Redis</code> &middot; <code>PyJWT</code> &middot; <code>bcrypt</code> &middot; <code>Ollama</code> &middot; <code>Next.js 16</code> &middot; <code>TypeScript</code> &middot; <code>Tailwind CSS v4</code> &middot; <code>pytest</code> &middot; <code>Locust</code> &middot; <code>Playwright</code>
      </p>
      <p><sub>Source is currently private (academic research &amp; engineering project). Architecture walkthrough available on request.</sub></p>
    </td>
  </tr>
</table>

### Public Repositories

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/kc-codes42/TEAM_INNOVENTURES_PS_ID_9_11_SDG_9">Connect All — Rural Broadband Risk Visualizer</a></h4>
      <p>
        <img src="https://img.shields.io/badge/Public-1e293b?style=flat-square" alt="Public" />
        <img src="https://img.shields.io/badge/Hackathon_Project-475569?style=flat-square" alt="Hackathon Project" />
        <a href="https://cih30hackathon-ne9u.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-0f766e?style=flat-square" alt="Live Demo" /></a>
      </p>
      <p><strong>Problem:</strong> Rural broadband networks face preventable downtime from terrain obstruction and severe weather.</p>
      <p>Geospatial digital twin (SDG 9.11 team project) using open satellite, elevation (SRTM/DEM), population, and weather data to score failure risk, visualize zones on Leaflet heatmaps, simulate load/weather scenarios, and recommend relay node placements.</p>
      <p><code>Next.js 16</code> &middot; <code>TypeScript</code> &middot; <code>Leaflet</code> &middot; <code>FastAPI</code> &middot; <code>scikit-learn</code> &middot; <code>GeoPandas</code> &middot; <code>Rasterio</code> &middot; <code>Firebase</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/kc-codes42/HashHustlers_RSOC">Code Sync — Collaborative Code Editor</a></h4>
      <p>
        <img src="https://img.shields.io/badge/Public-1e293b?style=flat-square" alt="Public" />
        <img src="https://img.shields.io/badge/Hackathon_Project-475569?style=flat-square" alt="Hackathon Project" />
      </p>
      <p><strong>Problem:</strong> Remote teams and interviews need conflict-free multi-user editing paired with shared execution output.</p>
      <p>Real-time coding platform (team hackathon build) combining a Monaco editor with Yjs CRDT synchronization, cursor awareness, isolated room sessions, Firebase Auth/Firestore metadata, and a synchronized output terminal supporting JS, Python, C++, and Java.</p>
      <p><code>Next.js 16</code> &middot; <code>TypeScript</code> &middot; <code>Monaco Editor</code> &middot; <code>Yjs</code> &middot; <code>Express 5</code> &middot; <code>Socket.IO</code> &middot; <code>Firebase</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/kc-codes42/TeamSDK_Cybersecurity_GDGoC_GHRCE">NetShield — Network Threat Monitoring</a></h4>
      <p>
        <img src="https://img.shields.io/badge/Public-1e293b?style=flat-square" alt="Public" />
        <img src="https://img.shields.io/badge/Prototype-475569?style=flat-square" alt="Prototype" />
      </p>
      <p><strong>Problem:</strong> Small teams lack lightweight SOC-style visibility and triage for failed logins and anomalous network events.</p>
      <p>Cybersecurity hackathon prototype featuring a Next.js monitoring dashboard with Recharts visualizations, a rate-limited Express API using JWT and Firebase Admin auth, and an architecture designed for AI-assisted risk explanations and mitigation suggestions.</p>
      <p><code>Next.js 16</code> &middot; <code>TypeScript</code> &middot; <code>Recharts</code> &middot; <code>Express 5</code> &middot; <code>JWT</code> &middot; <code>express-rate-limit</code> &middot; <code>Firebase</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/kc-codes42/Sentinel-Audit-Threat-Platform">Sentinel Audit &amp; Threat Platform</a></h4>
      <p>
        <img src="https://img.shields.io/badge/Public-1e293b?style=flat-square" alt="Public" />
        <img src="https://img.shields.io/badge/Early_Prototype-475569?style=flat-square" alt="Early Prototype" />
      </p>
      <p><strong>Problem:</strong> Backend services require authenticated, access-controlled audit log ingestion that avoids storing raw sensitive messages.</p>
      <p>Spring Boot 4 API implementing stateless JWT authentication, Spring Security method-level access control, BCrypt hashing, and PostgreSQL persistence via JPA, with a mock KMS encryption service currently active and a Google Cloud KMS integration drafted.</p>
      <p><code>Java 17</code> &middot; <code>Spring Boot 4</code> &middot; <code>Spring Security</code> &middot; <code>JPA</code> &middot; <code>PostgreSQL</code> &middot; <code>JJWT</code> &middot; <code>Maven</code></p>
    </td>
  </tr>
</table>

### Additional Selected Work

| Project | Visibility | Status | Summary | Stack |
| :--- | :--- | :--- | :--- | :--- |
| **[Offline AI Voice Assistant (`vcassis`)](https://github.com/kc-codes42/vcassis)** | Public | Experimental | Privacy-first local voice assistant combining Whisper ASR, quantized Qwen 1.5B chat, TTS synthesis, talking-avatar video output, and Gradio UI | `Python` `PyTorch` `Transformers` `Whisper` `Gradio` |
| **CiteGuard-AI** | Private | Active Dev | AI hallucination detection and citation verification platform with document parsing (PDF/DOCX), queued jobs, and LLM/database verification | `Next.js 16` `Express 5` `BullMQ` `Redis` `Supabase` |
| **Hana AI** | Private | Experimental | Local-first persistent AI companion mobile app with structured memory, mood state, and offline Ollama/Qwen3 inference | `Expo` `React Native` `SQLite` `FastAPI` `Ollama` |
| **Umesh Chauhan Portal** | Private | Completed | Bilingual (EN/MR) book and government resource portal with admin CMS, Supabase Row-Level Security, and storage | `Next.js 16` `TypeScript` `Supabase` `PostgreSQL` `Vercel` |
| **3D InfraTwin** | Private | Prototype | Infrastructure dependency-graph platform for modeling services, DBs, and networks to simulate cascading failures | `Next.js 16` `Express 5` `TypeScript` `Firebase` |
| **Acadex** | Private | Academic | Android college management app combining Jetpack Compose UI with Firebase Auth/Firestore and Supabase storage/data | `Kotlin` `Jetpack Compose` `Ktor` `Firebase` `Supabase` |
| **[PaFiVisu](https://github.com/kc-codes42/PaFiVisu)** &middot; **[SortSage](https://github.com/kc-codes42/SortSage)** | Public | Completed | Interactive browser-based pathfinding and sorting algorithm visualizers with custom controls and themes | `JavaScript` `HTML5` `Tailwind CSS` |
| **[YouLoader](https://github.com/kc-codes42/YouLoader)** | Public | Completed | Local web UI around `yt-dlp` for format filtering and organized audio/video downloads (local-only utility) | `Python` `Flask` `yt-dlp` |

---

## Technical Skills

*Only technologies evidenced in my repositories or engineering coursework are listed below.*

<table>
  <tr>
    <td><strong>Languages</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Python-1e293b?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
      <img src="https://img.shields.io/badge/TypeScript-1e293b?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
      <img src="https://img.shields.io/badge/JavaScript-1e293b?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
      <img src="https://img.shields.io/badge/Java-1e293b?style=flat-square&logo=openjdk&logoColor=ED8B00" alt="Java" />
      <img src="https://img.shields.io/badge/Kotlin-1e293b?style=flat-square&logo=kotlin&logoColor=7F52FF" alt="Kotlin" />
      <img src="https://img.shields.io/badge/SQL-1e293b?style=flat-square&logo=postgresql&logoColor=4169E1" alt="SQL" />
      <img src="https://img.shields.io/badge/HTML5-1e293b?style=flat-square&logo=html5&logoColor=E34F26" alt="HTML5" />
      <img src="https://img.shields.io/badge/CSS3-1e293b?style=flat-square&logo=css&logoColor=1572B6" alt="CSS3" />
    </td>
  </tr>
  <tr>
    <td><strong>Frontend &amp; Mobile</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Next.js-1e293b?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
      <img src="https://img.shields.io/badge/React-1e293b?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-1e293b?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />
      <img src="https://img.shields.io/badge/Vite-1e293b?style=flat-square&logo=vite&logoColor=646CFF" alt="Vite" />
      <img src="https://img.shields.io/badge/React_Native-1e293b?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
      <img src="https://img.shields.io/badge/Expo-1e293b?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
      <img src="https://img.shields.io/badge/Jetpack_Compose-1e293b?style=flat-square&logo=jetpackcompose&logoColor=4285F4" alt="Jetpack Compose" />
      <img src="https://img.shields.io/badge/Leaflet-1e293b?style=flat-square&logo=leaflet&logoColor=199900" alt="Leaflet" />
    </td>
  </tr>
  <tr>
    <td><strong>Backend &amp; APIs</strong></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-1e293b?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Flask-1e293b?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
      <img src="https://img.shields.io/badge/Node.js-1e293b?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js" />
      <img src="https://img.shields.io/badge/Express-1e293b?style=flat-square&logo=express&logoColor=white" alt="Express" />
      <img src="https://img.shields.io/badge/Spring_Boot-1e293b?style=flat-square&logo=springboot&logoColor=6DB33F" alt="Spring Boot" />
      <img src="https://img.shields.io/badge/Socket.IO-1e293b?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
      <img src="https://img.shields.io/badge/SQLAlchemy-1e293b?style=flat-square&logo=sqlalchemy&logoColor=D71F00" alt="SQLAlchemy" />
      <img src="https://img.shields.io/badge/Pydantic-1e293b?style=flat-square&logo=pydantic&logoColor=E92063" alt="Pydantic" />
    </td>
  </tr>
  <tr>
    <td><strong>Databases &amp; Data</strong></td>
    <td>
      <img src="https://img.shields.io/badge/PostgreSQL-1e293b?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=003B57" alt="SQLite" />
      <img src="https://img.shields.io/badge/Redis-1e293b?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
      <img src="https://img.shields.io/badge/Supabase-1e293b?style=flat-square&logo=supabase&logoColor=3FCF8E" alt="Supabase" />
      <img src="https://img.shields.io/badge/Firebase-1e293b?style=flat-square&logo=firebase&logoColor=FFCA28" alt="Firebase" />
      <img src="https://img.shields.io/badge/BullMQ-1e293b?style=flat-square" alt="BullMQ" />
    </td>
  </tr>
  <tr>
    <td><strong>AI / ML &amp; Local LLM</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Ollama-1e293b?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
      <img src="https://img.shields.io/badge/PyTorch-1e293b?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
      <img src="https://img.shields.io/badge/Transformers-1e293b?style=flat-square&logo=huggingface&logoColor=FFD21E" alt="Hugging Face Transformers" />
      <img src="https://img.shields.io/badge/scikit--learn-1e293b?style=flat-square&logo=scikitlearn&logoColor=F7931E" alt="scikit-learn" />
      <img src="https://img.shields.io/badge/LangChain-1e293b?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
      <img src="https://img.shields.io/badge/Whisper-1e293b?style=flat-square" alt="OpenAI Whisper" />
      <img src="https://img.shields.io/badge/Gradio-1e293b?style=flat-square&logo=gradio&logoColor=FF7C00" alt="Gradio" />
    </td>
  </tr>
  <tr>
    <td><strong>Security &amp; Auth</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Spring_Security-1e293b?style=flat-square&logo=springsecurity&logoColor=6DB33F" alt="Spring Security" />
      <img src="https://img.shields.io/badge/JWT_(PyJWT%2FJJWT)-1e293b?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
      <img src="https://img.shields.io/badge/bcrypt-1e293b?style=flat-square" alt="bcrypt" />
      <img src="https://img.shields.io/badge/RBAC_%26_API_Keys-1e293b?style=flat-square" alt="RBAC and API Keys" />
      <img src="https://img.shields.io/badge/Rate_Limiting-1e293b?style=flat-square" alt="Rate Limiting" />
      <img src="https://img.shields.io/badge/Supabase_RLS-1e293b?style=flat-square" alt="Supabase RLS" />
    </td>
  </tr>
  <tr>
    <td><strong>Tools &amp; Testing</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Git-1e293b?style=flat-square&logo=git&logoColor=F05032" alt="Git" />
      <img src="https://img.shields.io/badge/GitHub_Actions-1e293b?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/Vercel-1e293b?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
      <img src="https://img.shields.io/badge/pytest-1e293b?style=flat-square&logo=pytest&logoColor=0A9EDC" alt="pytest" />
      <img src="https://img.shields.io/badge/Playwright-1e293b?style=flat-square" alt="Playwright" />
      <img src="https://img.shields.io/badge/Locust-1e293b?style=flat-square" alt="Locust" />
      <img src="https://img.shields.io/badge/Maven_%26_Gradle-1e293b?style=flat-square&logo=gradle&logoColor=02303A" alt="Maven and Gradle" />
      <img src="https://img.shields.io/badge/PowerShell-1e293b?style=flat-square" alt="PowerShell" />
    </td>
  </tr>
</table>

<sub><strong>Foundations / Earlier Coursework:</strong> C and C++ (console projects and problem-solving fundamentals). <strong>Currently Exploring:</strong> Google Cloud KMS integration (drafted in Sentinel), automated API security benchmarking, and structured hallucination/citation verification.</sub>

---

## Currently Exploring

- **API Security Evaluation &amp; Hardening:** Precision/recall/latency benchmarking for deterministic OWASP-style detectors alongside non-blocking incident response
- **Applied AI Verification:** Claim extraction, citation validation, and keeping LLM outputs strictly advisory inside security-critical workflows
- **Secrets &amp; Key Management:** Moving from mock local encryption adapters toward real KMS-backed audit log protection
- **Local-First AI Engineering:** Efficient quantized inference, structured memory, and offline multimodal pipelines

---

## GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/kc-codes42/kc-codes42/blob/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/kc-codes42/kc-codes42/blob/output/github-contribution-grid-snake.svg  " />
  <img alt="github-snake" src="https://github.com/kc-codes42/kc-codes42/blob/output/github-contribution-grid-snake.svg" />
</picture>

<br />

<div>
  <img src="https://raw.githubusercontent.com/kc-codes42/github-stats/master/generated/overview.svg#gh-dark-mode-only" alt="GitHub Stats" height="170"/>
  <img src="https://raw.githubusercontent.com/kc-codes42/github-stats/master/generated/languages.svg#gh-dark-mode-only" alt="Top Languages" height="170"/>
</div>

</div>

---

<div align="center">

<sub>Kaustubh Chauhan &middot; <a href="https://kc-codes42.github.io/Kaustubh/">Portfolio</a> &middot; <a href="https://www.linkedin.com/in/kaustubh-c-5304b2252/">LinkedIn</a> &middot; <a href="mailto:kaustubhchauhan308@gmail.com">Email</a> &middot; <a href="https://github.com/kc-codes42">GitHub</a></sub>

</div>
