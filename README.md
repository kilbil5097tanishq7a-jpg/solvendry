# Solvendry — Multi-Agent AI Desktop Studio

**Solvendry** is a dark obsidian & neon cyberpunk Electron desktop studio for orchestrating autonomous multi-agent AI workflows (**Researcher**, **Architect**, **Coder**, **Reviewer**, **Tester**, **Synthesizer**) directly inside isolated browser-based AI provider tabs (**Gemini**, **ChatGPT**, **Claude**, **Grok**, and more).

It features **Sequential Pipeline** and **Parallel Fan-Out** execution, **Auto (Dynamic)** round budgeting with quality circuit breakers, role-aware live provider failover, automatic workspace extraction (`working` & `final` folders) with truncation/elision guards and test execution, a compact floating **Live HUD**, and full session **History** with follow-up continuation.

---

## Setup Guide

### 1. Install Using the Windows `.exe` (Easiest)
1. Open the [**Releases**](https://github.com/kilbil5097tanishq7a-jpg/solvendry/releases/latest) page on GitHub.
2. Under **Assets**, download the latest Windows installer (`Solvendry-2.0.1-x64.exe`).
3. Run the installer and launch **Solvendry** — first-time users get an interactive spotlight walkthrough (replayable anytime via **`?`**).
4. Add your AI provider tabs (such as **Gemini**, **ChatGPT**, **Claude**) in the left sidebar and sign in inside each isolated tab before starting a multi-agent run.

> **Upgrading from AllAI Chat:** Solvendry automatically migrates your existing `ALLAI-CHAT` / `allai-chat` local profile directory (`tabs`, sessions, and history) on first launch.

### 2. Build From Source
To run or package Solvendry from source on Windows (Node.js `>=22.12.0`):

```powershell
git clone https://github.com/kilbil5097tanishq7a-jpg/solvendry.git
cd solvendry
npm install
npm run typecheck
npm test
npm run dist:win
```

The Windows NSIS installer will be output to `dist-electron\Solvendry-2.0.1-x64.exe`.

---

## How to Use Solvendry Studio

### Step 1: Open Solvendry Studio
- Click the **Solvendry Studio** pill in the top-right corner of the workspace to open the Studio modal.
- Stay on the **Workspace & Roles** tab to configure your pipeline.

### Step 2: Configure Mode, Dynamic Rounds, and Task
- **Global Mode:**
  - **Sequential Pipeline (Role by Role):** Chains active roles in order across rounds.
  - **Parallel Fan-Out (All Workers + Synth):** Runs worker roles concurrently and feeds combined results into final synthesis.
- **Rounds (`Auto (Dynamic)` recommended):**
  - **Auto (Dynamic)** estimates the initial round budget from task complexity (`2–10` cap), monitors weighted net `DefectScore` burndown with strict late-round diminishing-returns gating past Round 6, automatically rolls back objective regressions to the cleanest earlier round checkpoint, and halts early via circuit breakers if outputs stop converging.
  - You can also pin an explicit planned ceiling (`1–10` rounds).
- **Task & Attachments:** Describe your task in the prompt box and optionally click **+ Attach Files** to attach reference specs or source files.

### Step 3: Assign Agents & Failover
1. Click **+ Add** inside any role (**Researcher**, **Architect**, **Coder**, **Reviewer**, **Tester**, **Synthesizer**) — up to **3 agents per role** (18 agents total) — or click **⚡ Starter Team (3)** for a 1-click setup.
2. Add **2+ agents** in the same role (for example, two **Architects**) to toggle **Auto / Parallel / Sequential** execution specifically for that stage.
3. Choose each agent's **Tab**, **Model**, **Thinking Effort**, and optional **Focus / Angle**.
4. If an AI provider hits a quota/message limit, attachment cap, composer refusal, or stall, Solvendry automatically activates **role-aware live failover** to another healthy provider tab and preserves the active workspace state.

### Step 4: Monitor via the Side Live HUD
Once you click **Start Run**, the Studio shrinks into the compact floating **Live HUD**:
- **Pause / Resume / Stop:** Inject a supervisor note or additional files while paused, or stop at any time while keeping all artifacts in **History**.
- **Capture Now:** Force-capture an assistant reply when waiting if needed.
- **Parallel Tab Controls:** Switch or focus concurrent tabs (`Switch Tab` / `Show Tabs`) during parallel stages.
- **Expand / Minimize:** Reopen the full Studio modal or collapse back to the status pill.

### Step 5: Inspect Verified Workspace Outputs
- **Open Final Folder:** Opens the verified `final/` directory containing complete, syntax-checked files extracted from `### FILE: path/to/name` blocks (with automatic truncation/elision guards, pre-commit test checks, and incomplete-file protection).
- **History & Continue Project:** Revisit any previous session, inspect turn transcripts, open `Working` or `Final` folders, and continue work with extra rounds and follow-up instructions.

---

## Credits, Contributors & License (MIT)

**Solvendry** uses [**AllAI Chat (`sotger/allai-chat`)**](https://github.com/sotger/allai-chat) as its baseline (which itself built upon **AI BANK** by **Sakthi Kuppan**) and extends it with:
- A 6-role **Multi-Agent Studio** (`Researcher`, `Architect`, `Coder`, `Reviewer`, `Tester`, `Synthesizer`) with Sequential Pipeline & Parallel Fan-Out execution
- **Auto (Dynamic)** round control using Weighted `DefectScore` burndown, late-round strictness (`2–10` cap), circuit breakers, and best-checkpoint rollback
- **Role-aware live provider failover**, **CDP file handoff / workspace verification**, floating **Live HUD**, **session history continuation**, **default-browser Google OAuth sign-in**, and a dark obsidian cyberpunk UI overhaul

Both upstream projects are licensed under the **MIT License**. In full compliance with the MIT License, all upstream copyright notices (`Sakthi Kuppan` for AI BANK and `sotger` for ALLAI-CHAT) and the MIT permission notice are preserved in [LICENSE](LICENSE), [CHANGELOG.md](CHANGELOG.md), and inside distributed builds.
