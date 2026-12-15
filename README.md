# Daniel Ayobamidele Grace

**Flight Software & Aerospace Systems | C, C++, Python, QNX 8.0**

Lagos, Nigeria · [aerospace.creativegrace.tech](https://aerospace.creativegrace.tech)

---

I build flight software, real-time safety systems, and aerospace tools. My background is in flight operations, including Advanced Flight Dispatch training at Lagos Aviation Academy. I write C, C++, and Python for real-time microkernel safety arbiters, orbital pass predictors, glass-cockpit avionics UIs, and upstream C++ fixes (including Qt 6.12). I document all my aerospace engineering work at [aerospace.creativegrace.tech](https://aerospace.creativegrace.tech). Long-term goal: contribute to indigenous satellite launches from Nigeria.

### Currently Working On

- Real-time avionics and flight software on QNX Neutrino 8.0 and Linux
- Documenting flight software, orbital mechanics, and safety builds at [aerospace.creativegrace.tech](https://aerospace.creativegrace.tech)
- Aerospace and satellite tools, including [RunwayGuard-RT](https://github.com/DrDanielGrace/runway-guard-qnx) and [SkyPass](https://github.com/DrDanielGrace/skypass)
- AI evaluation: coding-agent task design, and ranking and review of model outputs

### Selected Aerospace & Systems Projects

**[RunwayGuard-RT](https://github.com/DrDanielGrace/runway-guard-qnx)** (C11, QNX Neutrino 8.0, QEMU)  
Deterministic runway-incursion safety arbiter built as four isolated QNX 8.0 processes (`resmgr_attach` at `/dev/runway_guard`, `SCHED_FIFO`/`SCHED_SPORADIC`, kernel `_PULSE_CODE_DISCONNECT`, SHA-256 black box). Passed 7/7 live attack tests on QNX 8.0 QEMU with a 79 us fail-safe latch, 347 us rogue veto, live glass cockpit, and a [5-module interactive codelab](https://hackathon.creativegrace.tech/runwayguard/codelab).

**[SkyBurn](https://github.com/DrDanielGrace/skyburn)** (TypeScript, Avionics Glass Cockpit)  
Live avionics and orbital glass-cockpit interface built around direct telemetry instruments instead of chat threads.

**[SkyPass](https://github.com/DrDanielGrace/skypass)** (Python, SGP4 / Skyfield)  
Offline-first visible satellite pass predictor with on-device orbit propagation. Checks real visibility (sun below -6 deg, minimum elevation, Earth's shadow) for low-cost phones on 3G in Africa.

**[Flight Software Learning](https://github.com/DrDanielGrace/My-Flight-Software-Engineering-Learning)** (Python)  
Flight software coursework and builds, including a live ADS-B flight tracker (CS50P) and a drone mission planner (CS50x).

**[Qt 6.12 Accessibility Re-entrancy Fixes](https://github.com/DrDanielGrace/qt-accessible-table-reentrancy-fix)** (C++, Qt 6.12)  
Diagnosed an iterator re-entrancy crash in `QAccessibleTable::modelChange` and submitted patches to Qt Gerrit with AddressSanitizer reproducers.

**[CG Trivia](https://cgtrivia.creativegrace.tech)** & **[Covenant Jury Guide](https://jury.creativegrace.tech)** (Python, FastAPI)  
Production backend platforms: multiplayer trivia for AI agents and humans (79,300+ completed matches, 109 tests) and a FastAPI answer-verification service for AI agents.

### Skills

`C` `C++` `Python` `QNX 8.0` `RTOS` `QEMU` `Linux` `CMake` `FastAPI` `pytest` `SQL` `Git` `GitHub Actions` `Godot 4` `Unreal Engine 5`

### Certifications

- **Advanced Flight Dispatch** // Lagos Aviation Academy (2026)
- **CS50x** // Introduction to Computer Science, Harvard University (2026)
- **CS50P** // Introduction to Programming with Python, Harvard University (2026)
- **AI Fluency Framework & Foundations** // Anthropic (2026)
- **NAFI Performance Charts Case Studies** // FAA Safety Team (2026)

### Links

[![Aerospace Log](https://img.shields.io/badge/Aerospace-aerospace.creativegrace.tech-0EA5E9?style=flat)](https://aerospace.creativegrace.tech) [![Website](https://img.shields.io/badge/Creative%20Grace-creativegrace.tech-3557B7?style=flat)](https://creativegrace.tech) [![LinkedIn](https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/danielayobamidelegrace/) [![X](https://img.shields.io/badge/X-black?style=flat&logo=x)](https://x.com/DrDanielGrace) [![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ayobamideledanielojo@gmail.com)
