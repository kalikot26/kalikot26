# Hey, I'm Kalikot 👋

**Full-Stack Software Engineer • Applied AI • DevOps**

I build, integrate, deploy and maintain real-world software systems, and the AI engineering setup that helps build them.

🌐 **[HireJVA — Portfolio & Projects](https://hirejva.com/)**

---

## 🧠 AI Engineering Ecosystem

Most people use AI to write code. I built an environment where several independent AI systems work as one engineering team: they coordinate, share memory, check each other's work and ship through human-approved releases.

### The AI systems
| System | Role in the workflow |
|---|---|
| **Claude Code** | Main engineering orchestrator: breaks work into lanes, assigns and coordinates implementation, review and QA; Claude builders also handle architecture, design and development |
| **OpenAI Codex** | Implementation, investigation, debugging and verification |
| **Grok** | Multi-provider builder runs and orchestration during an earlier phase of the workflow |
| **ChatGPT** | Planner: strategy, product concepts, architecture discussions, research and prompt engineering |
| **KaliDot (ChatGPT)** | My day-to-day coordination partner: hands scoped tasks to the main orchestrator over the Fleet Bus and follows up on decisions and progress |
| **KaliClaude (Duet)** | Independent planning and review partner: challenges assumptions, risks and acceptance criteria with KaliDot, then reconciles one brief before the main orchestrator starts implementation |

They joined at different stages as the workflow evolved, and the providers in active use change over time. The infrastructure below is what lets any of them collaborate.

### The infrastructure that makes them a team
- **Fleet Bus**: a small file-based message bus for agent-to-agent tasks, gates, reports and handoffs.
- **Knowledge OS**: Obsidian vaults exposed over MCP as persistent, shared memory, so knowledge survives between sessions.
- **MCP integrations**: tool access to repositories, documents, browsers and services.
- **Specialized roles**: orchestrators plan and gate, builders implement, fixers repair, and recon and watcher agents investigate and monitor.
- **Isolated worktrees**: every task gets its own git worktree and environment, and keeps the same owner until it is done.
- **Automated PR review and repair**: every pull request goes through automated code review, and the same builder repairs confirmed findings.
- **Dependency mapping**: knowledge graphs of the codebase for blast-radius analysis before changes.
- **Human-governed releases**: agents prepare, test and stage; production deploys happen only on the owner's go.
- **Multi-provider orchestration**: routing work across providers and models, with context kept small and focused.

```mermaid
flowchart TB
    owner["Human owner<br/>direction and release approval"]
    chatgpt["ChatGPT<br/>planner: strategy, product, research"]
    kalidot["KaliDot<br/>day-to-day coordination partner"]
    duet["KaliClaude (Duet)<br/>independent planning and review partner"]
    mo["Main orchestrator · Claude Code<br/>breaks work into lanes, coordinates build, review and QA"]
    infra["Collaboration infrastructure<br/>Fleet Bus · Knowledge OS on Obsidian + MCP"]
    roles["Specialized agents<br/>builders · fixers · reviewers · QA<br/>Claude Code · Codex"]
    repo["GitHub repositories<br/>isolated worktrees per task"]
    gates["Quality gates<br/>automated review · tests · smoke checks"]
    approve{"Owner approval"}
    prod["Production"]

    owner --> chatgpt
    owner <--> kalidot
    owner <--> duet
    owner --> mo
    chatgpt -.-> kalidot
    kalidot <-->|Independent planning and reconciliation| duet
    kalidot <-->|Reconciled briefs · Fleet Bus handoffs| mo
    duet -.->|Plan review and reconciliation| mo
    mo <--> infra
    mo --> roles
    roles --> repo
    repo --> gates
    gates --> approve
    approve --> prod
```

---

## 🏗️ Systems I Build

### Enterprise CRM · private · production
A full business platform built for a company, replacing a patchwork of SaaS tools and spreadsheets. I'm the engineer behind it.
- **Operations**: leads, deals, pricing calculators, contracts with e-sign, measurements, permits, projects, purchase and work orders, scheduling and ticketing.
- **Communications**: email, SMS, voice, WhatsApp and team chat in one place, with an AI-assisted email risk checker and a companion browser security extension.
- **Finance and integrations**: invoicing and accounting sync with QuickBooks, plus Microsoft 365, RingCentral and Zoho.
- **Production infrastructure**: role-based access with 2FA, blue/green deploys, smoke tests and hourly backups.

### Obsidian Vault Community · private · in production use
Self-hosted, multi-user Obsidian vaults that AI agents read and write over MCP. Each person's vault stays private: admins manage accounts and keys but cannot read anyone's notes.

### Developer tooling · public
- [**KaliClaude**](https://github.com/kalikot26/KaliClaude-Claude-Profile-Switcher): isolated Claude Desktop profiles that run side by side, a CLI pool with usage-limit failover, and history sync across accounts.
- [**Codex Profile Switcher + KalikotAISW**](https://github.com/kalikot26/Codex-Profile-Switcher): switch Codex accounts without ending sessions, with live usage bars and rotation. KalikotAISW extends it into a multi-provider manager (Codex, Claude Code, Google Antigravity), built on the open-source `aisw` CLI.
- [**Kalikot Macro**](https://github.com/kalikot26/Kalikot-Macro): Windows keyboard and mouse macro recorder with a step editor, loops, background playback and several macros at once, shipped as a standalone app.

### Campaign Management Platform · private
Multi-tenant PWA for running client campaigns: campaign and batch operations, approvals and content review, task and workload distribution, team collaboration, and reporting dashboards. Co-built with a teammate.

### Business Intelligence · Power BI
Multi-page Power BI reports built for business stakeholders: data modeling, Power Query transformations, DAX measures, KPI and SLA tracking, and guided report tours, with scripted generation to keep reports consistent and repeatable.

### PET Bottle Reverse Vending Machine · delivered
Arduino-based reverse vending machine built for a client: hardware reverse engineering, firmware development and physical component integration, from bench prototype to a working machine.

### Also
Commercial websites and a car rental reservation system with its own staff console (private).

---

## ⚙️ Technology by Purpose
- **Applications**: `TypeScript` `Next.js` `React` `Node.js` `Python` `C#` `Java`
- **Data and analytics**: `MySQL / MariaDB` `PostgreSQL` `SQLite` `Prisma` `Supabase` `Power BI (DAX, Power Query, dashboards)`
- **Infrastructure**: `AWS` `Linux` `Docker` `Nginx` `Caddy` `Cloudflare` `Git / GitHub` `Playwright`
- **Operations and security**: `DNS` `TLS` `blue/green deploys` `backups and rollback` `access reviews` `server hardening` `SPF / DKIM / DMARC`
- **Applied AI and automation**: `n8n` `Claude Code` `Codex` `MCP` `Obsidian` `multi-agent orchestration`
- **Desktop and hardware**: `Tkinter` `customtkinter` `PyInstaller` `Arduino`

---

## 🧭 Engineering Philosophy
I don't just want to know how something works. I want to understand why it works, how it can break, and how it can be improved.

**Build. Understand. Automate. Evolve.**

---

## 🕰️ Earlier Work
- ✈️ [Flight Reservation App (Java)](https://github.com/kalikot26/FlightReservation): 1st Runner-Up, STI CodeFest 2024
- 🗣️ [Root-Bot Voice Control (C#)](https://github.com/kalikot26/root-bot-voice-control): custom voice assistant with command mapping
- 🎤 [PR2 Voice Presentation (C#)](https://github.com/kalikot26/pr2-voice-presentation): voice-controlled classroom tool
- 🏫 [SchoolMonitor (Java)](https://github.com/kalikot26/schoolmonitor-id-tracking-system): campus ID verification and role-based login
- 🧩 [Aztec Validator Script (Bash)](https://github.com/kalikot26/aztec-validator-registration-script): validator onboarding automation

---

## 📫 Reach Me
johnvenice261999@gmail.com · open to backend, systems and AI-engineering collaborations.
