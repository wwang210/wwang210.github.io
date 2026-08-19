# William Wang

Developer with an interest in application security and building practical, well-documented tools. I like turning security concepts into clean, usable software — and writing the docs to match.

📫 [williamwang.wangyi@gmail.com](mailto:williamwang.wangyi@gmail.com) · [github.com/wwang210](https://github.com/wwang210)

🌐 **Live site:** [wwang210.github.io](https://wwang210.github.io)

---

## Skills & Tech

**Languages:** C/C++, JavaScript/Node.js, Python, Rust, CMake, SQL, Verilog

**Platforms/Tools:** Linux/Ubuntu, macOS, Docker, VS Code/Cursor IDE, GitHub, Terminal/CLI, SSH

**Web Development:** React, CSS, REST APIs

**Hardware/Embedded:** ESP32-C3 (ESP-IDF), serial communication (uses `/dev/cu.usbmodem1101`), FPGA

---

## Featured Projects

### 🎮 [project-larp](https://github.com/wwang210/project-larp) `🚧 WIP`

An AI agent that learns to play Pokémon FireRed by compiling a human strategy guide into grounded, verifiable decisions instead of hand-tuned rewards. A local LLM reads the guide alongside live game-memory state, hands navigation off to a RAM-grounded planner, verifies outcomes against memory, and replans on failure — combining reinforcement-learning research with a hierarchical LLM-planning architecture on top of a real GBA emulator core.

- **Guide → reward compilation** — turns walkthrough steps into unit-test-style RL signals
- **Hierarchical LLM planner** — a small local model decomposes objectives into executable tasks
- **RAM-grounded execution** — a frontier planner navigates and verifies against live memory, not pixels

`Python` · `Reinforcement Learning` · `LLM Agents (Ollama)` · `mGBA / Emulation` · `Docker` · `SvelteKit` · `WebSockets`

### 🔎 [web-vuln-scanner](https://github.com/wwang210/web-vuln-scanner)

A lightweight Python CLI tool that crawls a target website and automatically checks for common web security vulnerabilities. Built for educational use, authorized penetration testing, and CTF challenges.

- **Reflected XSS** — injects probe payloads and detects unescaped reflection
- **SQL Injection** — error-based detection plus boolean-blind indicators
- **Open Redirect** — flags redirect parameters that follow off-domain responses
- **CORS Misconfiguration** — probes for origin reflection with credentialed access

Crawls same-origin pages, scans every discovered parameter, and reports findings color-coded by severity (with optional JSON export).

`Python` · `Security` · `CLI`

---

## About this page

This is my personal landing page. More projects and writing to come — find everything on [my GitHub profile](https://github.com/wwang210).
