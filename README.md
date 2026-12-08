# Sajid Alam Chowdhury Omee

**Computer Science & Engineering undergraduate · Bangladesh**

I build software end to end, from embedded firmware and computer vision to full-stack web apps and LLM-backed systems. Most of my recent work sits where machine learning meets real users: making models explain themselves, handle uncertainty and stay safe to act on.

**Open to:** software engineering / ML internships and undergraduate research or thesis collaboration.

---

## Research interests

- **Applied machine learning & vision-language models**: interactive and few-shot learning, models that know when they don't know
- **Reliable LLM systems**: grounding LLM output with guardrails, verification and exact solvers
- **Remote sensing & geospatial data**: harmonizing multi-sensor satellite records (MODIS / VIIRS)
- **Embedded & assistive technology**: on-device sensing for accessibility

---

## Selected projects

### [Teach the Alien](https://github.com/Omee1612/knowhere) · [Live demo](https://teach-the-alien.netlify.app/) · [Video](https://www.youtube.com/watch?v=6Tjezu6M97s)
A story-driven pixel-art game where an AI alien knows only what the player teaches it. Players draw or show objects to a webcam; **CLIP runs fully in the browser** to learn, guess, say "???" when unsure, and correct its mistakes. Gemini handles language.
`JavaScript` `Phaser 3` `CLIP` `Gemini` `Netlify` · 71 tests, zero npm dependencies

### [GridWise: LLM-Assisted Campus Energy Optimizer](https://github.com/Omee1612/bup_hack) · BUP CSE Fest 2026
Turns free-text operator notes into a **provably cost-optimal 24-hour energy schedule**. An LLM interprets the directives, guardrails check them for safety, and an exact LP solver (HiGHS) produces the schedule in about a second. 92/92 live notes interpreted correctly; 186/186 judge checks passed.
`Python` `FastAPI` `HiGHS LP` `Groq / Gemini / OpenRouter` `Docker`

### [Kiln Watch](https://github.com/Aalvee-Aarham/nasaspaceappschallenge-2026-team-off-the-binary) · [Live](https://kiln-watch-seven.vercel.app) · [Video](https://www.youtube.com/watch?v=pXaGiUv_ifM) · NASA Space Apps Challenge 2026
Team Off The Binary. A fire record for any place on Earth from 2000 to today that doesn't jump when satellites change. We harmonized **7.3 million MODIS and VIIRS detections**. The artificial jump at the sensor switch was 3.5–10.6× in the raw data and is about 1.01× (median) after correction. It includes an interactive globe and an MCP server for AI agents.
`Remote sensing` `NASA FIRMS` `Python` `FastAPI` `DuckDB / GeoParquet` `React` `MapLibre`

### [Dunki: Safe Migration Platform for Overseas Workers](https://github.com/Samiul-777/Dunki)
Full-stack platform that protects migrant workers through the whole overseas hiring process: verified job listings, contracts, document vault, payments ledger and complaints. I built user auth, merged the frontend and backend into a monorepo, added **Gemini-based document verification** at login, and set up the Docker configuration. The platform also has a **RAG assistant over MongoDB vector search** and SSLCommerz payments, with CI/CD deployment.
`Laravel` `PHP` `React` `MongoDB` `Gemini` `RAG` `Docker` `GitHub Actions`

### [SignReader: Sign Language Decoder](https://github.com/Omee1612/FlexSensor)
Hardware sign-language translator. An **ESP32-S3 camera** captures a gesture and streams it to a Python backend, which uses a multimodal LLM to decode the sign into text.
`C++` `ESP32-S3` `Python` `Embedded` `Multimodal LLM`

### [A World For Them](https://github.com/Omee1612/A-World-For-Them)
Full-stack MERN platform for stray-animal adoption and vet care, with JWT auth, adoption request workflows, appointment booking and **real-time chat over Socket.IO**.
`MongoDB` `Express` `React` `Node.js` `Socket.IO`

### [Might is Right](https://github.com/Omee1612/Might-is-Right)
2D action game written from scratch in C/C++. It has four characters you can switch between in real time, each with its own stats, attacks and specials, plus timed blocking, enemy AI and custom collision detection.
`C` `C++` `iGraphics` `Game AI`

<details>
<summary><b>More projects</b></summary>

- **[Veil of Regret](https://github.com/Omee1612/Veil-of-regret)**: narrative 2D game in C/C++ (iGraphics)
- **[CSE-3104](https://github.com/Omee1612/CSE-3104)**: database-driven web application (PHP, SQL)
- **[CrookWatch](https://github.com/Omee1612/CrookWatch)**: "digital protector" mobile app in Flutter
- **[Snake](https://github.com/Omee1612/Snake-game-using-SFML)** and **[Flappy Bird clone](https://github.com/Omee1612/flappy-bird-clone)**: C++ / SFML games built around state management and game loops

</details>

---

## Tech stack

- **Languages:** C · C++ · Python · JavaScript · TypeScript · Java · Dart · PHP · SQL
- **ML / AI:** CLIP · LLM APIs (Gemini, Groq, OpenRouter) · RAG / vector search · prompt engineering · LP optimization (HiGHS)
- **Web:** React · Node.js · Express · Laravel · FastAPI · Socket.IO · Tailwind CSS
- **Mobile & embedded:** Flutter · ESP32 · SFML · Phaser
- **Data & infra:** MongoDB · MySQL · DuckDB · Docker · GitHub Actions · Netlify · Railway · Vercel · Git

---

## Hackathons

- **NASA Space Apps Challenge 2026**, Mymensingh: Kiln Watch (Team Off The Binary)
- **BUP CSE Fest 2026 Hackathon**: GridWise
- **Teach the Alien**: hackathon build, deployed with a live demo

---

## Contact

Open to internship and research opportunities. The quickest way to reach me:

- **Discord:** `omee9394`
- **GitHub:** [@Omee1612](https://github.com/Omee1612)
