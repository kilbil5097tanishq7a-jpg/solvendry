# Solvendry

**Solvendry** is a dark obsidian & neon desktop application for Windows that unifies your AI chats and multi-agent workflows in one streamlined workspace.

Run **ChatGPT**, **Claude**, **Gemini**, **Grok**, and other web AI tools side by side in isolated sessions, then coordinate multi-step tasks across specialized roles (**Researcher**, **Architect**, **Coder**, **Reviewer**, **Tester**, **Synthesizer**) without juggling browser windows.

---

## Download & Install (Windows x64)

1. Open the [**Releases**](https://github.com/kilbil5097tanishq7a-jpg/solvendry/releases/latest) page.
2. Under **Assets**, download **`Solvendry-2.0.0-x64.exe`**.
3. Run the installer to install **Solvendry** on your PC.
4. Launch **Solvendry** from the Start Menu, add your AI provider tabs in the left sidebar, and sign in to your accounts inside each tab.

> This repository hosts public installer releases, documentation, and license notices.

---

## What Changed From the Baseline

Solvendry uses [**AllAI Chat (`sotger/allai-chat`)**](https://github.com/sotger/allai-chat) (`<= v1.9.2`) as its baseline — which provided isolated multi-provider web tabs, session persistence, and unified login/download handling — and builds major capabilities on top:

- **Solvendry Studio (6-Role Multi-Agent Engine):** Assign up to 3 agents per role across **Researcher**, **Architect**, **Coder**, **Reviewer**, **Tester**, and **Synthesizer** in **Sequential Pipeline** or **Parallel Fan-Out** mode.
- **Weighted `DefectScore` & Auto (Dynamic) Rounds (`2–10` cap):** Automatically sizes round budgets from task complexity, evaluates net defect burndown with strict late-round diminishing-returns gating past Round 6, trips stagnation/regression/thrashing circuit breakers, and rolls back to the cleanest verified checkpoint if a late edit regresses.
- **Role-Aware Live Failover:** Automatically shifts turns to healthy backup AI tabs when a provider hits usage limits, blocks file attachments, or stalls.
- **Workspace File Handoff & Verification:** Extracts `### FILE:` outputs into `working/` and verified `final/` folders with syntax, link, runtime test, and truncation/elision guards.
- **Floating Live HUD & Session History Continuation:** Monitor active runs from a minimal overlay, pause with supervisor notes, switch parallel tabs, and continue projects from **History**.
- **Default-Browser Google OAuth Sign-In & Cyberpunk Redesign:** Opens your system default browser for Google sign-in handoff and introduces the dark obsidian & neon Solvendry branding with automatic migration from legacy `ALLAI-CHAT` profiles.

---

## Quick Start Guide

1. **Open Solvendry Studio:** Click the **Solvendry Studio** pill in the top-right corner of the app.
2. **Choose Mode & Rounds:** Select **Sequential Pipeline** (with **Auto (Dynamic)** or a `1–10` round limit) or **Parallel Fan-Out**, enter your task prompt, and attach any reference files if needed.
3. **Assign Roles:** Click **+ Add** inside any role to choose the AI tab, model preset, thinking level, and optional focus note.
4. **Start & Monitor:** Click **Start Run** to track live execution from the floating **Live HUD**.
5. **Open Your Output:** When a run finishes, click **Open Final Folder** to access the generated deliverables.

---

## Credits, Contributors & License (MIT)

- **Baseline Project:** [**AllAI Chat**](https://github.com/sotger/allai-chat) by **sotger** (MIT License)
- **Original Foundation:** **AI BANK** by **Sakthi Kuppan** (MIT License)
- **Solvendry Modifications & Multi-Agent Studio:** **kilbil5097tanishq7a-jpg**

In compliance with the **MIT License**, the full copyright notices for **Sakthi Kuppan (AI BANK)**, **sotger (ALLAI-CHAT)**, and **kilbil5097tanishq7a-jpg (Solvendry)** along with the MIT permission notice are preserved verbatim in [LICENSE](LICENSE) and bundled inside the distributed Windows application (`resources/LICENSE`).
