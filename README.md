<!-- registry-sync: version=9.2.0; skills=1340; stars=28354; updated_at=2026-03-29T16:41:05+00:00 -->
# 🌌 Antigravity Awesome Skills: 1,340+ Agentic Skills for Claude Code, Gemini CLI, Cursor, Copilot & More

> **Installable GitHub library of 1,340+ agentic skills for Claude Code, Cursor, Codex CLI, Gemini CLI, Antigravity, and other AI coding assistants.**

Antigravity Awesome Skills is a GitHub repository and installer CLI for reusable `SKILL.md` playbooks. Instead of collecting random prompts, you get a searchable, installable skill library for planning, coding, debugging, testing, security review, infrastructure work, product workflows, and growth tasks across the major AI coding assistants.

**Start here:** [Star the repo](https://github.com/sickn33/antigravity-awesome-skills/stargazers) · [Install in 1 minute](#installation) · [Plugins for Claude Code and Codex](docs/users/plugins.md) · [Choose your tool](#choose-your-tool) · [Best skills by tool](#best-skills-by-tool) · [Bundles](docs/users/bundles.md) · [Workflows](docs/users/workflows.md)

[![GitHub stars](https://img.shields.io/badge/⭐%2028%2C000%2B%20Stars-gold?style=for-the-badge)](https://github.com/sickn33/antigravity-awesome-skills/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Anthropic-purple)](https://claude.ai)
[![Cursor](https://img.shields.io/badge/Cursor-AI%20IDE-orange)](https://cursor.sh)
[![Codex CLI](https://img.shields.io/badge/Codex%20CLI-OpenAI-green)](https://github.com/openai/codex)
[![Gemini CLI](https://img.shields.io/badge/Gemini%20CLI-Google-blue)](https://github.com/google-gemini/gemini-cli)
[![Latest Release](https://img.shields.io/github/v/release/sickn33/antigravity-awesome-skills?display_name=tag&style=for-the-badge)](https://github.com/sickn33/antigravity-awesome-skills/releases/latest)
[![Install with NPX](https://img.shields.io/badge/Install-npx%20antigravity--awesome--skills-black?style=for-the-badge&logo=npm)](#installation)
[![Kiro](https://img.shields.io/badge/Kiro-AWS-orange?style=for-the-badge)](https://kiro.dev)
[![Copilot](https://img.shields.io/badge/Copilot-GitHub-lightblue?style=for-the-badge)](https://github.com/features/copilot)
[![OpenCode](https://img.shields.io/badge/OpenCode-CLI-gray?style=for-the-badge)](https://github.com/opencode-ai/opencode)
[![Antigravity](https://img.shields.io/badge/Antigravity-AI%20IDE-red?style=for-the-badge)](https://github.com/sickn33/antigravity-awesome-skills)

**Current release: V9.2.0.** Trusted by 28k+ GitHub stargazers, this repository combines official and community skill collections with bundles, workflows, installation paths, and docs that help you go from first install to daily use quickly.

## Why Developers Star This Repo

- **Installable, not just inspirational**: use `npx antigravity-awesome-skills` to put skills where your tool expects them.
- **Built for major agent workflows**: Claude Code, Cursor, Codex CLI, Gemini CLI, Antigravity, Kiro, OpenCode, Copilot, and more.
- **Broad coverage with real utility**: 1,340+ skills across development, testing, security, infrastructure, product, and marketing.
- **Faster onboarding**: bundles and workflows reduce the time from "I found this repo" to "I used my first skill".
- **Useful whether you want breadth or curation**: browse the full catalog, start with top bundles, or compare alternatives before installing.

## Table of Contents

- [🚀 New Here? Start Here!](#new-here-start-here)
- [📖 Complete Usage Guide](docs/users/usage.md) - **Start here if confused after installation!**
- [🧠 Core Concepts](#core-concepts)
- [🔌 Compatibility &amp; Invocation](#compatibility--invocation)
- [🛠️ Installation](#installation)
- [🧩 Plugins For Claude Code And Codex](#plugins-for-claude-code-and-codex)
- [🧭 Integration Guides](#integration-guides)
- [🧰 Best Skills By Tool](#best-skills-by-tool)
- [❓ Quick FAQ](#quick-faq)
- [🛡️ Security Posture](#security-posture)
- [🧯 Troubleshooting](#troubleshooting)
- [🎁 Curated Collections (Bundles)](#curated-collections)
- [🧭 Antigravity Workflows](#antigravity-workflows)
- [⚖️ Alternatives &amp; Comparisons](#alternatives--comparisons)
- [📦 Features & Categories](#features--categories)
- [📚 Browse 1,340+ Skills](#browse-1340-skills)
- [🤝 Contributing](#contributing)
- [💬 Community](#community)
- [☕ Support the Project](#support-the-project)
- [🏆 Credits &amp; Sources](#credits--sources)
- [👥 Repo Contributors](#repo-contributors)
- [⚖️ License](#license)
- [🌟 Star History](#star-history)

---

## New Here? Start Here!

If you searched for **Claude Code skills**, **Cursor skills**, **Codex CLI skills**, **Gemini CLI skills**, or **AI agent skills on GitHub**, this is the fastest path to installing a serious working library and using it the same day.

### 1. 🐣 Context: What is this?

**Antigravity Awesome Skills** (Release 9.2.0) is a large, installable skill library for AI coding assistants. It includes onboarding docs, bundles, workflows, generated catalogs, and a CLI installer so you can move from discovery to actual usage without manually stitching together dozens of repos.

AI agents are smart, but they still need **task-specific operating instructions**. Skills are focused markdown playbooks that teach an agent how to perform a workflow repeatedly and with better context, whether that means deployment, API design, testing, product strategy, SEO, or documentation.

### 2. ⚡️ Quick Start (1 minute)

Install once; then use Starter Packs in [docs/users/bundles.md](docs/users/bundles.md) to focus on your role.

1. **Install**:

   ```bash
   # Default: ~/.gemini/antigravity/skills (Antigravity global). Use --path for other locations.
   npx antigravity-awesome-skills
   ```
   The npm installer uses a shallow clone by default so first-run installs stay lighter than a full repository history checkout.
2. **Verify**:

   ```bash
   test -d ~/.gemini/antigravity/skills && echo "Skills installed in ~/.gemini/antigravity/skills"
   ```
3. **Run your first skill**:

   > "Use **@brainstorming** to plan a SaaS MVP."
   >
4. **Pick a bundle**:

   - **Web Dev?** start with `Web Wizard`.
   - **Security?** start with `Security Engineer`.
   - **General use?** start with `Essentials`.

### 3. 🧠 How to use

Once installed, just ask your agent naturally:

> "Use the **@brainstorming** skill to help me plan a SaaS."
> "Run **@lint-and-validate** on this file."

👉 **NEW:** [**Complete Usage Guide - Read This First!**](docs/users/usage.md) (answers: "What do I do after installation?", "How do I execute skills?", "What should prompts look like?")

👉 **[Full Getting Started Guide](docs/users/getting-started.md)**

---

## Core Concepts

Before you compare bundles or start installing tool-specific paths, it helps to separate four ideas:

- **Skills**: reusable `SKILL.md` playbooks that teach an AI assistant how to execute a workflow well.
- **MCP tools**: integrations and external capabilities the assistant can call. Tools provide actions; skills provide operating instructions.
- **Plugins**: installable, marketplace-friendly distributions of the repository for Claude Code and Codex, including root plugins and curated bundle plugins.
- **Bundles**: curated recommendations for which skills to start with for a role or domain.
- **Workflows**: ordered execution playbooks that show how to combine multiple skills step by step.

If you want the clearest explanation of **skills vs MCP/tools**, start here:

- [Skills vs MCP Tools](docs/users/skills-vs-mcp-tools.md)
- [Plugins for Claude Code and Codex](docs/users/plugins.md)
- [Bundles](docs/users/bundles.md)
- [Workflows](docs/users/workflows.md)

## Integration Guides

If your real question is "how do I use Antigravity Awesome Skills with my tool?", use the matching guide:

- **[Claude Code](docs/users/claude-code-skills.md)**: install paths, starter prompts, plugin marketplace flow, and first-use guidance.
- **[Cursor](docs/users/cursor-skills.md)**: chat-first usage, frontend/full-stack starter skills, and practical prompts.
- **[Codex CLI](docs/users/codex-cli-skills.md)**: planning, implementation, debugging, testing, and review loops for local coding work.
- **[Gemini CLI](docs/users/gemini-cli-skills.md)**: broad engineering, agent systems, integrations, and AI workflow coverage.
- **[AI agent skills guide](docs/users/ai-agent-skills.md)**: how to evaluate this repo against broader or narrower alternatives.

## Quick FAQ

### What is Antigravity Awesome Skills?

It is an installable GitHub library of reusable `SKILL.md` playbooks for Claude Code, Cursor, Codex CLI, Gemini CLI, Antigravity, and related AI coding assistants.

### How do I install it?

Use `npx antigravity-awesome-skills`, or a tool-specific flag like `--codex`, `--cursor`, `--gemini`, or `--claude` when you want the installer to target a specific skills directory.

### What is the difference between skills and MCP tools?

Skills are reusable playbooks that tell an AI assistant how to execute a workflow. MCP tools expose external systems or actions the assistant can call. Skills guide behavior; MCP tools provide capabilities.

### What is the difference between bundles and workflows?

Bundles are curated sets of recommended skills. Workflows are ordered execution playbooks for concrete outcomes.

For the expanded version, read [FAQ](docs/users/faq.md).

---

## Compatibility & Invocation

These skills follow the universal **SKILL.md** format and work with any AI coding assistant that supports agentic skills.

| Tool                  | Type | Invocation Example                  | Path                                                                      |
| :-------------------- | :--- | :---------------------------------- | :------------------------------------------------------------------------ |
| **Claude Code** | CLI  | `>> /skill-name help me...`       | `.claude/skills/`                                                       |
| **Gemini CLI**  | CLI  | `(User Prompt) Use skill-name...` | `.gemini/skills/`                                                       |
| **Codex CLI**   | CLI  | `(User Prompt) Use skill-name...` | `.codex/skills/`                                                        |
| **Kiro CLI**    | CLI  | `(Auto) Skills load on-demand`    | Global:`~/.kiro/skills/` · Workspace: `.kiro/skills/`                |
| **Kiro IDE**    | IDE  | `/skill-name or (Auto)`           | Global:`~/.kiro/skills/` · Workspace: `.kiro/skills/`                |
| **Antigravity** | IDE  | `(Agent Mode) Use skill...`       | Global:`~/.gemini/antigravity/skills/` · Workspace: `.agent/skills/` |
| **Cursor**      | IDE  | `@skill-name (in Chat)`           | `.cursor/skills/`                                                       |
| **Copilot**     | Ext  | `(Paste content manually)`        | N/A                                                                       |
| **OpenCode**    | CLI  | `opencode run @skill-name`        | `.agents/skills/`                                                       |
| **AdaL CLI**    | CLI  | `(Auto) Skills load on-demand`    | `.adal/skills/`                                                         |

> [!TIP]
> **Default installer path**: `~/.gemini/antigravity/skills` (Antigravity global). Use `--path ~/.agent/skills` for workspace-specific install. For manual clone, `.agent/skills/` works as workspace path for Antigravity.
> **OpenCode Path Update**: opencode path is changed to `.agents/skills` for global skills. See [Place Files](https://opencode.ai/docs/skills/#place-files) directive on OpenCode Docs.

> [!TIP]
> **Windows Users**: use the standard install commands. The legacy `core.symlinks=true` / Developer Mode workaround is no longer required for this repository.

## Installation

To use these skills with **Claude Code**, **Gemini CLI**, **Codex CLI**, **Kiro CLI**, **Kiro IDE**, **Cursor**, **Antigravity**, **OpenCode**, or **AdaL**:

### Option A: npx (recommended)

```bash
npx antigravity-awesome-skills
```

2. Verify the default install:

```bash
test -d ~/.gemini/antigravity/skills && echo "Skills installed"
```

3. Use your first skill:

```text
Use @brainstorming to plan a SaaS MVP.
```

4. Browse starter collections in [`docs/users/bundles.md`](docs/users/bundles.md) and execution playbooks in [`docs/users/workflows.md`](docs/users/workflows.md).

### Option B: Claude Code plugin marketplace

If you use Claude Code and prefer the plugin marketplace flow, this repository now ships a root `.claude-plugin/marketplace.json`:

```text
/plugin marketplace add sickn33/antigravity-awesome-skills
/plugin install antigravity-awesome-skills
```

This installs the same repository-backed skill library through Claude Code's plugin marketplace entrypoint.

The Claude plugin is a plugin-safe filtered distribution of the repo. Skills that still contain host-specific paths or undeclared setup remain in the repository, but are excluded from the plugin until they are hardened.

### Option C: Codex plugin marketplace metadata

If you use Codex and prefer a marketplace-style plugin source instead of copying skills into `.codex/skills/`, this repository now ships:

- `.agents/plugins/marketplace.json`
- `plugins/antigravity-awesome-skills/.codex-plugin/plugin.json`

The Codex plugin points at the same curated `skills/` tree through a repo-local plugin entry, so the library can be exposed as an installable Codex plugin source without duplicating the catalog.

Bundle users can also install focused Claude Code and Codex bundle plugins from the generated marketplace metadata instead of taking the full library at once.

Like the Claude distribution, the Codex plugin only exposes plugin-safe skills. Repo-only skills are still available through clone or installer flows while they are being hardened for marketplace use.

## Plugins for Claude Code and Codex

Release `9.0.0` formalizes plugins as a first-class distribution model for this repository.

- The **full library install** remains the broadest path: use `npx antigravity-awesome-skills --claude` or `--codex` when you want the largest available catalog.
- The **root plugin** gives Claude Code or Codex a marketplace-friendly installable distribution of the repository.
- **Bundle plugins** give you narrower role-based installs such as `Essentials`, `Security Engineer`, or `Web Wizard`.
- Plugin distributions are intentionally **plugin-safe**. Skills that still depend on host-specific paths, undeclared setup, or extra hardening remain in the repository, but stay out of marketplace publication until they are ready.

If you want the full explanation of root plugins, bundle plugins, full-library installs, and the difference between Claude Code and Codex plugin surfaces, read:

- [Plugins for Claude Code and Codex](docs/users/plugins.md)

## Choose Your Tool

| Tool           | Install                                                                  | First Use                                              |
| -------------- | ------------------------------------------------------------------------ | ------------------------------------------------------ |
| Claude Code    | `npx antigravity-awesome-skills --claude` or Claude plugin marketplace | `>> /brainstorming help me plan a feature`           |
| Cursor         | `npx antigravity-awesome-skills --cursor`                              | `@brainstorming help me plan a feature`              |
| Gemini CLI     | `npx antigravity-awesome-skills --gemini`                              | `Use brainstorming to plan a feature`                |
| Codex CLI      | `npx antigravity-awesome-skills --codex`                               | `Use brainstorming to plan a feature`                |
| Antigravity    | `npx antigravity-awesome-skills --antigravity`                         | `Use @brainstorming to plan a feature`               |
| Kiro CLI       | `npx antigravity-awesome-skills --kiro`                                | `Use brainstorming to plan a feature`                |
| Kiro IDE       | `npx antigravity-awesome-skills --path ~/.kiro/skills`                 | `Use @brainstorming to plan a feature`               |
| GitHub Copilot | _No installer — paste skills or rules manually_                       | `Ask Copilot to use brainstorming to plan a feature` |
| OpenCode       | `npx antigravity-awesome-skills --path .agents/skills`                 | `opencode run @brainstorming help me plan a feature` |
| AdaL CLI       | `npx antigravity-awesome-skills --path .adal/skills`                   | `Use brainstorming to plan a feature`                |
| Custom path    | `npx antigravity-awesome-skills --path ./my-skills`                    | Depends on your tool                                   |

## Best Skills By Tool

If you want a faster answer than "browse all 1,340+ skills", start with a tool-specific guide:

- **[Claude Code skills](docs/users/claude-code-skills.md)**: install paths, starter skills, prompt examples, and plugin marketplace flow.
- **[Cursor skills](docs/users/cursor-skills.md)**: best starter skills for `.cursor/skills/`, UI-heavy work, and pair-programming flows.
- **[Codex CLI skills](docs/users/codex-cli-skills.md)**: planning, implementation, debugging, and review skills for local coding loops.
- **[Gemini CLI skills](docs/users/gemini-cli-skills.md)**: starter stack for research, agent systems, integrations, and engineering workflows.
- **[AI agent skills guide](docs/users/ai-agent-skills.md)**: how to evaluate skill libraries, choose breadth vs curation, and pick the right starting point.

## Security Posture

These skills are continuously reviewed and hardened, but the collection is not "safe by default". They are instructions and examples that can include risky operations by design.

- Runtime hardening now protects the `/api/refresh-skills` mutation flow (method/host checks and optional token gate) before any repo mutation.
- The published GitHub Pages catalog runs in static public-catalog mode, so the maintainer-only `/api/refresh-skills` flow is hidden in production unless you are using the local Vite dev server with the explicit sync flag.
- Skill saves in the web UI are intentionally browser-local today. Optional Supabase configuration is read-only and should not be treated as a shared write path or authoritative leaderboard.
- Markdown rendering in the web app avoids raw HTML passthrough (`rehype-raw`) and follows safer defaults for skill content display.
- A repo-wide `SKILL.md` security scan checks for high-risk command patterns (for example `curl|bash`, `wget|sh`, `irm|iex`, command-line token examples) with explicit allowlisting for deliberate exceptions.
- Pull requests that touch `SKILL.md` files now also run an automated `skill-review` GitHub Actions check, so contributors and maintainers get a second pass focused on skill structure and review quality.
- Maintainer-facing tooling has additional path/symlink checks and parser robustness guards for safer sync, index, and install operations.
- Security test coverage for endpoint authorization, rendering safety, and doc-risk patterns is part of the normal CI/release validation flow.

---

## What This Repo Includes

- **Skills library**: `skills/` contains the reusable `SKILL.md` collection.
- **Installer**: the npm CLI installs skills into the right directory for each tool.
- **Catalog**: [`CATALOG.md`](CATALOG.md), `skills_index.json`, and `data/` provide generated indexes.
- **Web app**: [`apps/web-app`](apps/web-app) gives you search, filters, rendering, and copy helpers.
- **Bundles**: [`docs/users/bundles.md`](docs/users/bundles.md) groups starter skills by role.
- **Workflows**: [`docs/users/workflows.md`](docs/users/workflows.md) gives step-by-step execution playbooks.

## Project Structure

| Path                   | Purpose                                                   |
| ---------------------- | --------------------------------------------------------- |
| `skills/`            | The canonical skill library                               |
| `docs/users/`        | Getting started, usage, bundles, workflows, visual guides |
| `docs/contributors/` | Templates, anatomy, examples, quality bar, community docs |
| `docs/maintainers/`  | Release, audit, CI drift, metadata maintenance docs       |
| `docs/sources/`      | Attribution and licensing references                      |
| `apps/web-app/`      | Interactive browser for the skill catalog                 |
| `tools/`             | Installer, validators, generators, and support scripts    |
| `data/`              | Generated catalog, aliases, bundles, and workflows        |

## Top Starter Skills

- `@brainstorming` for planning before implementation.
- `@architecture` for system and component design.
- `@test-driven-development` for TDD-oriented work.
- `@doc-coauthoring` for structured documentation writing.
- `@lint-and-validate` for lightweight quality checks.
- `@create-pr` for packaging work into a clean pull request.
- `@debugging-strategies` for systematic troubleshooting.
- `@api-design-principles` for API shape and consistency.
- `@frontend-design` for UI and interaction quality.
- `@security-auditor` for security-focused reviews.


### Community Contributed Skills

- [Overnight Worker](https://github.com/fullstackcrew-alpha/skill-overnight-worker) - Autonomous overnight work agent. Assign tasks before sleep, get structured results by morning.
- [Cost Optimizer](https://github.com/fullstackcrew-alpha/skill-cost-optimizer) - Save 60-80% on AI token costs with smart model routing, context compression, and heartbeat tuning.
- [DevOps Agent](https://github.com/fullstackcrew-alpha/skill-devops-agent) - One-click deploy, monitoring setup, scheduled backups, fault diagnosis with safety-first design.
- [CN Content Matrix](https://github.com/fullstackcrew-alpha/skill-cn-content-matrix) - Chinese multi-platform content generator for Xiaohongshu, WeChat, Douyin, Bilibili with true style transfer.
- [Smart PR Review](https://github.com/fullstackcrew-alpha/skill-smart-pr-review) - Opinionated AI code reviewer with 6-layer deep review, Devil's Advocate mode, MUST FIX/SHOULD FIX/SUGGESTION output.
- [HubSpot Admin Skills](https://github.com/TomGranot/hubspot-admin-skills) - 32 Claude Code skills for auditing, cleaning, enriching, and automating HubSpot CRM. Includes Python scripts, Breeze AI workflow prompts, and a full audit → plan → execute → maintain flow.
- [Tutor Skills](https://github.com/RoundTable02/tutor-skills) - Transform PDFs, docs, and codebases into Obsidian study vaults with interactive quiz-based learning and proficiency tracking.
- [CoinPaprika & DexPaprika Skills](https://github.com/coinpaprika/skills) - Two crypto data skills: CoinPaprika (12K+ coins, 350+ exchanges, OHLCV, tickers) and DexPaprika (34 chains, 30M+ DEX pools, real-time streaming). Free, no API key. Install: `npx skills add github.com/coinpaprika/skills`

## Three Real Examples

```text
Use @brainstorming to turn this product idea into a concrete MVP plan.
```

```text
Use @security-auditor to review this API endpoint for auth and validation risks.
```

## Curated Collections

**Bundles** are curated groups of skills for a specific role or goal (for example: `Web Wizard`, `Security Engineer`, `OSS Maintainer`).

They help you avoid picking through the full catalog one by one.

### ⚠️ Important: Bundles Are NOT Separate Installations!

**Common confusion:** "Do I need to install each bundle separately?"

**Answer: NO!** Here's what bundles actually are:

**What bundles ARE:**

- ✅ Recommended skill lists organized by role
- ✅ Curated starting points to help you decide what to use
- ✅ Time-saving shortcuts for discovering relevant skills

**What bundles are NOT:**

- ❌ Separate installations or downloads
- ❌ Different git commands
- ❌ Something most users need to activate during normal install

### How to use bundles:

1. **Install the repository once** (you already have all skills)
2. **Browse bundles** in [docs/users/bundles.md](docs/users/bundles.md) to find your role
3. **Pick 3-5 skills** from that bundle to start using in your prompts
4. **Reference them in your conversations** with your AI (e.g., "Use @brainstorming...")

If Antigravity starts hitting context limits with too many active skills, the optional activation scripts in [`docs/users/agent-overload-recovery.md`](docs/users/agent-overload-recovery.md) can materialize only the bundles or skill ids you want in the live Antigravity directory.

For detailed examples of how to actually use skills, see the [**Usage Guide**](docs/users/usage.md).

### Examples:

- Building a SaaS MVP: `Essentials` + `Full-Stack Developer` + `QA & Testing`.
- Hardening production: `Security Developer` + `DevOps & Cloud` + `Observability & Monitoring`.
- Shipping OSS changes: `Essentials` + `OSS Maintainer`.

## Antigravity Workflows

Bundles help you choose skills. Workflows help you execute them in order.

- Use bundles when you need curated recommendations by role.
- Use workflows when you need step-by-step execution for a concrete goal.

Start here:

- [docs/users/workflows.md](docs/users/workflows.md): human-readable playbooks.
- [data/workflows.json](data/workflows.json): machine-readable workflow metadata.

Initial workflows include:

- Ship a SaaS MVP
- Security Audit for a Web App
- Build an AI Agent System
- QA and Browser Automation (with optional `@go-playwright` support for Go stacks)
- Design a DDD Core Domain

## Alternatives & Comparisons

Need to compare this repository with other skill libraries before you install? Start here:

- **[Antigravity Awesome Skills vs Awesome Claude Skills](docs/users/antigravity-awesome-skills-vs-awesome-claude-skills.md)** for breadth vs curated-list tradeoffs.
- **[Best Claude Code skills on GitHub](docs/users/best-claude-code-skills-github.md)** for a high-intent shortlist.
- **[Best Cursor skills on GitHub](docs/users/best-cursor-skills-github.md)** for Cursor-compatible options and selection criteria.

## Features & Categories

The repository is organized into specialized domains to transform your AI into an expert across the entire software development lifecycle:

| Category       | Focus                                              | Example skills                                                                        |
| :------------- | :------------------------------------------------- | :------------------------------------------------------------------------------------ |
| Architecture   | System design, ADRs, C4, and scalable patterns     | `architecture`, `c4-context`, `senior-architect`                                |
| Business       | Growth, pricing, CRO, SEO, and go-to-market        | `copywriting`, `pricing-strategy`, `seo-audit`                                  |
| Data & AI      | LLM apps, RAG, agents, observability, analytics    | `rag-engineer`, `prompt-engineer`, `langgraph`                                  |
| Development    | Language mastery, framework patterns, code quality | `typescript-expert`, `python-patterns`, `react-patterns`                        |
| General        | Planning, docs, product ops, writing, guidelines   | `brainstorming`, `doc-coauthoring`, `writing-plans`                             |
| Infrastructure | DevOps, cloud, serverless, deployment, CI/CD       | `docker-expert`, `aws-serverless`, `vercel-deployment`                          |
| Security       | AppSec, pentesting, vuln analysis, compliance      | `api-security-best-practices`, `sql-injection-testing`, `vulnerability-scanner` |
| Testing        | TDD, test design, fixes, QA workflows              | `test-driven-development`, `testing-patterns`, `test-fixing`                    |
| Workflow       | Automation, orchestration, jobs, agents            | `workflow-automation`, `inngest`, `trigger-dev`                                 |

Counts change as new skills are added. For the current full registry, see [CATALOG.md](CATALOG.md).

## Browse 1,340+ Skills

- Open the interactive browser in [`apps/web-app`](apps/web-app).
- Read the full catalog in [`CATALOG.md`](CATALOG.md).
- Start with tool-specific guides in [`docs/users/claude-code-skills.md`](docs/users/claude-code-skills.md), [`docs/users/cursor-skills.md`](docs/users/cursor-skills.md), [`docs/users/codex-cli-skills.md`](docs/users/codex-cli-skills.md), and [`docs/users/gemini-cli-skills.md`](docs/users/gemini-cli-skills.md).
- Start with role-based bundles in [`docs/users/bundles.md`](docs/users/bundles.md).
- Follow outcome-driven workflows in [`docs/users/workflows.md`](docs/users/workflows.md).
- Use the onboarding guides in [`docs/users/getting-started.md`](docs/users/getting-started.md) and [`docs/users/usage.md`](docs/users/usage.md).

## Documentation

| For Users                                                       | For Contributors                                                          | For Maintainers                                                                                                                          |
| --------------------------------------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| [`docs/users/getting-started.md`](docs/users/getting-started.md) | [`CONTRIBUTING.md`](CONTRIBUTING.md)                                       | [`docs/maintainers/release-process.md`](docs/maintainers/release-process.md)                                                              |
| [`docs/users/usage.md`](docs/users/usage.md)                     | [`docs/contributors/skill-anatomy.md`](docs/contributors/skill-anatomy.md) | [`docs/maintainers/audit.md`](docs/maintainers/audit.md)                                                                                  |
| [`docs/users/faq.md`](docs/users/faq.md)                         | [`docs/contributors/quality-bar.md`](docs/contributors/quality-bar.md)     | [`docs/maintainers/ci-drift-fix.md`](docs/maintainers/ci-drift-fix.md)                                                                    |
| [`docs/users/plugins.md`](docs/users/plugins.md)                 | [`docs/contributors/examples.md`](docs/contributors/examples.md)           | [`docs/maintainers/repo-growth-seo.md`](docs/maintainers/repo-growth-seo.md) · [`docs/maintainers/skills-update-guide.md`](docs/maintainers/skills-update-guide.md) · [`.github/MAINTENANCE.md`](.github/MAINTENANCE.md) |
| [`docs/users/claude-code-skills.md`](docs/users/claude-code-skills.md) · [`docs/users/cursor-skills.md`](docs/users/cursor-skills.md) · [`docs/users/codex-cli-skills.md`](docs/users/codex-cli-skills.md) · [`docs/users/gemini-cli-skills.md`](docs/users/gemini-cli-skills.md) |  |  |
| [`docs/users/visual-guide.md`](docs/users/visual-guide.md) · [`docs/users/ai-agent-skills.md`](docs/users/ai-agent-skills.md) · [`docs/users/best-claude-code-skills-github.md`](docs/users/best-claude-code-skills-github.md) · [`docs/users/best-cursor-skills-github.md`](docs/users/best-cursor-skills-github.md) |  |  |

## Troubleshooting

### Windows install note

Use the normal install flow on Windows:

```bash
git clone https://github.com/sickn33/antigravity-awesome-skills.git .agent/skills
```

If you have an older clone created around the removed symlink workaround, reinstall into a fresh directory or rerun the `npx antigravity-awesome-skills` installer.

### Windows truncation or context crash loop

If Antigravity or a Jetski/Cortex-based host keeps reopening into a truncation error, use the dedicated recovery guide:

- [`docs/users/windows-truncation-recovery.md`](docs/users/windows-truncation-recovery.md)

That guide includes:

- backup paths before cleanup
- the storage folders that usually need to be cleared
- an optional batch helper adapted from [issue #274](https://github.com/sickn33/antigravity-awesome-skills/issues/274)

### Linux and macOS agent overload

If Antigravity becomes unstable only when too many skills are active at once, use the cross-platform overload guide:

- [`docs/users/agent-overload-recovery.md`](docs/users/agent-overload-recovery.md)

### Fixing agent overload (activation scripts)

If your agent is struggling with context window limits due to too many loaded skills, use the activation scripts. They keep the full library in a separate archive folder and only activate the bundles or skills you need into the live Antigravity skills directory.

**Important Usage Instructions:**

1. **First, manually close the repository** (e.g., exit your AI agent or close your IDE).
2. Open a terminal inside the folder where you cloned this repository (NOTE: repository has to be cloned).
3. Run the script located in the `scripts` folder.

macOS/Linux examples:

```bash
# Activate specific bundles
./scripts/activate-skills.sh "Web Wizard" "Integration & APIs"

# Activate literal skill ids
./scripts/activate-skills.sh brainstorming systematic-debugging

# Clear and reset (archives the live directory first)
./scripts/activate-skills.sh --clear
```

Windows examples:

```bat
:: Activate specific bundles
.\scripts\activate-skills.bat "Web Wizard" "Integration & APIs"

:: Clear and reset (removes all skills except the Essentials bundle)
.\scripts\activate-skills.bat --clear
```

## Web App

The web app is the fastest way to navigate a large repository like this.

**Run locally:**

```bash
npm run app:install
npm run app:dev
```

That will copy the generated skill index into `apps/web-app/public/skills.json`, mirror the current `skills/` tree into `apps/web-app/public/skills/`, and start the Vite development server.

On the hosted GitHub Pages site, the same app runs as a static public catalog: dev-only sync controls stay hidden there, and save/star actions remain local to the browser.

**Hosted online:** The same app is available at [https://sickn33.github.io/antigravity-awesome-skills/](https://sickn33.github.io/antigravity-awesome-skills/) and is deployed automatically on every push to `main`. To enable it once: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## Contributing

- Add new skills under `skills/<skill-name>/SKILL.md`.
- Follow the contributor guide in [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Use the template in [`docs/contributors/skill-template.md`](docs/contributors/skill-template.md).
- Validate with `npm run validate` before opening a PR.
- Keep community PRs source-only: do not commit generated registry artifacts like `CATALOG.md`, `skills_index.json`, or `data/*.json`.
- If your PR changes `SKILL.md`, expect the automated `skill-review` check on GitHub in addition to the usual validation and security scans.
- If your PR changes skills or risky guidance, manual logic review is still required even when the automated checks are green.

## Community

- [Discussions](https://github.com/sickn33/antigravity-awesome-skills/discussions) for questions, ideas, showcase posts, and community feedback.
- [Issues](https://github.com/sickn33/antigravity-awesome-skills/issues) for reproducible bugs and concrete, actionable improvement requests.
- [Follow @sickn33 on X](https://x.com/sickn33) for project updates and releases.
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) for community expectations and moderation standards.
- [`SECURITY.md`](SECURITY.md) for security reporting.

## Support the Project

Support is optional. The project stays free and open-source for everyone.

- [Buy me a book on Buy Me a Coffee](https://buymeacoffee.com/sickn33)
- Star the repository
- Open reproducible issues
- Contribute docs, fixes, and skills

---

## Credits & Sources

We stand on the shoulders of giants.

👉 **[View the Full Attribution Ledger](docs/sources/sources.md)**

Key contributors and sources include:

- **HackTricks**
- **OWASP**
- **Anthropic / OpenAI / Google**
- **The Open Source Community**

This collection would not be possible without the incredible work of the Claude Code community and official sources:

### Official Sources

- **[anthropics/skills](https://github.com/anthropics/skills)**: Official Anthropic skills repository - Document manipulation (DOCX, PDF, PPTX, XLSX), Brand Guidelines, Internal Communications.
- **[anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks)**: Official notebooks and recipes for building with Claude.
- **[remotion-dev/skills](https://github.com/remotion-dev/skills)**: Official Remotion skills - Video creation in React with 28 modular rules.
- **[vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)**: Vercel Labs official skills - React Best Practices, Web Design Guidelines.
- **[openai/skills](https://github.com/openai/skills)**: OpenAI Codex skills catalog - Agent skills, Skill Creator, Concise Planning.
- **[supabase/agent-skills](https://github.com/supabase/agent-skills)**: Supabase official skills - Postgres Best Practices.
- **[microsoft/skills](https://github.com/microsoft/skills)**: Official Microsoft skills - Azure cloud services, Bot Framework, Cognitive Services, and enterprise development patterns across .NET, Python, TypeScript, Go, Rust, and Java.
- **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)**: Official Gemini skills - Gemini API, SDK and model interactions.
- **[apify/agent-skills](https://github.com/apify/agent-skills)**: Official Apify skills - Web scraping, data extraction and automation.

### Community Contributors

- **[rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills)**: For the massive contribution of 300+ Enterprise skills and the catalog generation logic.
- **[amartelr/antigravity-workspace-manager](https://github.com/amartelr/antigravity-workspace-manager)**: Official Workspace Manager CLI companion to dynamically auto-provision subsets of skills across unlimited local development environments.
- **[obra/superpowers](https://github.com/obra/superpowers)**: The original "Superpowers" by Jesse Vincent.
- **[guanyang/antigravity-skills](https://github.com/guanyang/antigravity-skills)**: Core Antigravity extensions.
- **[diet103/claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase)**: Infrastructure and Backend/Frontend Guidelines.
- **[ChrisWiles/claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase)**: React UI patterns and Design Systems.
- **[travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills)**: Loki Mode and Playwright integration.
- **[Dimillian/Skills](https://github.com/Dimillian/Skills)**: Curated Codex skills focused on Apple platforms, GitHub workflows, refactoring, and performance. Source for `app-store-changelog`, `github`, `ios-debugger-agent`, `macos-menubar-tuist-app`, `macos-spm-app-packaging`, `orchestrate-batch-refactor`, `project-skill-audit`, `react-component-performance`, `simplify-code`, `swift-concurrency-expert`, `swiftui-liquid-glass`, `swiftui-performance-audit`, `swiftui-ui-patterns`, and `swiftui-view-refactor` (MIT).
- **[zebbern/claude-code-guide](https://github.com/zebbern/claude-code-guide)**: Comprehensive Security suite & Guide (Source for ~60 new skills).
- **[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)**: Senior Engineering and PM toolkit.
- **[karanb192/awesome-claude-skills](https://github.com/karanb192/awesome-claude-skills)**: A massive list of verified skills for Claude Code.
- **[VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills)**: Curated collection of 61 high-quality skills including official team skills from Sentry, Trail of Bits, Expo, Hugging Face, and comprehensive context engineering suite (v4.3.0 integration).
- **[zircote/.claude](https://github.com/zircote/.claude)**: Shopify development skill reference.
- **[vibeforge1111/vibeship-spawner-skills](https://github.com/vibeforge1111/vibeship-spawner-skills)**: AI Agents, Integrations, Maker Tools (57 skills, Apache 2.0).
- **[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)**: Marketing skills for CRO, copywriting, SEO, paid ads, and growth (23 skills, MIT).
- **[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)**: SEO workflow collection covering technical SEO, hreflang, sitemap, geo, schema, and programmatic SEO patterns.
- **[jonathimer/devmarketing-skills](https://github.com/jonathimer/devmarketing-skills)**: Developer marketing skills — HN strategy, technical tutorials, docs-as-marketing, Reddit engagement, developer onboarding, and more (33 skills, MIT).
- **[kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)**: Obsidian-focused skills for markdown, Bases, JSON Canvas, CLI workflows, and content cleanup.
- **[Silverov/yandex-direct-skill](https://github.com/Silverov/yandex-direct-skill)**: Yandex Direct (API v5) advertising audit skill — 55 automated checks, A-F scoring, campaign/ad/keyword analysis for the Russian PPC market (MIT).
- **[vudovn/antigravity-kit](https://github.com/vudovn/antigravity-kit)**: AI Agent templates with Skills, Agents, and Workflows (33 skills, MIT).
- **[affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code)**: Complete Claude Code configuration collection from Anthropic hackathon winner - skills only (8 skills, MIT).
- **[whatiskadudoing/fp-ts-skills](https://github.com/whatiskadudoing/fp-ts-skills)**: Practical fp-ts skills for TypeScript – fp-ts-pragmatic, fp-ts-react, fp-ts-errors (v4.4.0).
- **[webzler/agentMemory](https://github.com/webzler/agentMemory)**: Source for the agent-memory-mcp skill.
- **[sstklen/claude-api-cost-optimization](https://github.com/sstklen/claude-api-cost-optimization)**: Save 50-90% on Claude API costs with smart optimization strategies (MIT).
- **[rafsilva85/credit-optimizer-v5](https://github.com/rafsilva85/credit-optimizer-v5)**: Manus AI credit optimizer skill — intelligent model routing, context compression, and smart testing. Saves 30-75% on credits with zero quality loss. Audited across 53 scenarios.
- **[Wittlesus/cursorrules-pro](https://github.com/Wittlesus/cursorrules-pro)**: Professional .cursorrules configurations for 8 frameworks - Next.js, React, Python, Go, Rust, and more. Works with Cursor, Claude Code, and Windsurf.
- **[nedcodes-ok/rule-porter](https://github.com/nedcodes-ok/rule-porter)**: Bidirectional rule converter between Cursor (.mdc), Claude Code (CLAUDE.md), GitHub Copilot, Windsurf, and legacy .cursorrules formats. Zero dependencies.
- **[SSOJet/skills](https://github.com/ssojet/skills)**: Production-ready SSOJet skills and integration guides for popular frameworks and platforms — Node.js, Next.js, React, Java, .NET Core, Go, iOS, Android, and more. Works seamlessly with SSOJet SAML, OIDC, and enterprise SSO flows. Works with Cursor, Antigravity, Claude Code, and Windsurf.
- **[MojoAuth/skills](https://github.com/MojoAuth/skills)**: Production-ready MojoAuth guides and examples for popular frameworks like Node.js, Next.js, React, Java, .NET Core, Go, iOS, and Android.
- **[Xquik-dev/x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper)**: X (Twitter) data platform — tweet search, user lookup, follower extraction, engagement metrics, giveaway draws, monitoring, webhooks, 19 extraction tools, MCP server.
- **[shmlkv/dna-claude-analysis](https://github.com/shmlkv/dna-claude-analysis)**: Personal genome analysis toolkit — Python scripts analyzing raw DNA data across 17 categories (health risks, ancestry, pharmacogenomics, nutrition, psychology, etc.) with terminal-style single-page HTML visualization.
- **[AlmogBaku/debug-skill](https://github.com/AlmogBaku/debug-skill)**: Interactive debugger skill for AI agents — breakpoints, stepping, variable inspection, and stack traces via the `dap` CLI. Supports Python, Go, Node.js/TypeScript, Rust, and C/C++.
- **[uberSKILLS](https://github.com/uberskillsdev/uberSKILLS)**: Design, test, and deploy Claude Code Agent Skills through a visual, AI-assisted workflow.
- **[christopherlhammer11-ai/tool-use-guardian](https://github.com/christopherlhammer11-ai/tool-use-guardian)**: Source for the Tool Use Guardian skill — tool-call reliability wrapper with retries, recovery, and failure classification.
- **[christopherlhammer11-ai/recallmax](https://github.com/christopherlhammer11-ai/recallmax)**: Source for the RecallMax skill — long-context memory, summarization, and conversation compression for agents.
- **[tsilverberg/webapp-uat](https://github.com/tsilverberg/webapp-uat)**: Full browser UAT skill — Playwright testing with console/network error capture, WCAG 2.2 AA accessibility checks, i18n validation, responsive testing, and P0-P3 bug triage. Read-only by default, works with React, Vue, Angular, Ionic, Next.js.
- **[Wolfe-Jam/faf-skills](https://github.com/Wolfe-Jam/faf-skills)**: AI-context and project DNA skills — .faf format management, AI-readiness scoring, bi-sync, MCP server building, and championship-grade testing (17 skills, MIT).
- **[fullstackcrew-alpha/privacy-mask](https://github.com/fullstackcrew-alpha/privacy-mask)**: Local image privacy masking for AI coding agents. Detects and redacts PII, API keys, and secrets in screenshots via OCR + 47 regex rules. Claude Code hook integration for automatic masking. Supports Tesseract and RapidOCR. 100% offline (MIT).

### Inspirations

- **[f/awesome-chatgpt-prompts](https://github.com/f/awesome-chatgpt-prompts)**: Inspiration for the Prompt Library.
- **[leonardomso/33-js-concepts](https://github.com/leonardomso/33-js-concepts)**: Inspiration for JavaScript Mastery.

### Additional Sources

- **[agent-cards/skill](https://github.com/agent-cards/skill)**: Manage prepaid virtual Visa cards for AI agents. Create cards, check balances, view credentials, close cards, and get support via MCP tools.

## Repo Contributors

<a href="https://github.com/sickn33/antigravity-awesome-skills/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=sickn33/antigravity-awesome-skills" alt="Repository contributors" />
</a>

Made with [contrib.rocks](https://contrib.rocks). *(Image may be cached; [view live contributors](https://github.com/sickn33/antigravity-awesome-skills/graphs/contributors) on GitHub.)*

We officially thank the following contributors for their help in making this repository awesome!

- [@sickn33](https://github.com/sickn33)
- [@github-actions[bot]](https://github.com/apps/github-actions)
- [@sck000](https://github.com/sck000)
- [@WHOISABHISHEKADHIKARI](https://github.com/WHOISABHISHEKADHIKARI)
- [@ShianMike](https://github.com/ShianMike)
- [@munir-abbasi](https://github.com/munir-abbasi)
- [@Mohammad-Faiz-Cloud-Engineer](https://github.com/Mohammad-Faiz-Cloud-Engineer)
- [@Koushik-Katkam](https://github.com/Koushik-Katkam)
- [@beatra-ai](https://github.com/beatra-ai)
- [@Prince-1652](https://github.com/Prince-1652)
- [@waynehamadi](https://github.com/waynehamadi)
- [@ssumanbiswas](https://github.com/ssumanbiswas)
- [@FrancoStino](https://github.com/FrancoStino)
- [@jhuang-tt](https://github.com/jhuang-tt)
- [@Champbreed](https://github.com/Champbreed)
- [@Dokhacgiakhoa](https://github.com/Dokhacgiakhoa)
- [@sx4im](https://github.com/sx4im)
- [@IanJ332](https://github.com/IanJ332)
- [@maxdml](https://github.com/maxdml)
- [@skyruh](https://github.com/skyruh)
- [@itsmeares](https://github.com/itsmeares)
- [@wwewtech](https://github.com/wwewtech)
- [@chauey](https://github.com/chauey)
- [@ar27111994](https://github.com/ar27111994)
- [@IRONICBo](https://github.com/IRONICBo)
- [@harshmaur](https://github.com/harshmaur)
- [@pierrebrunelle](https://github.com/pierrebrunelle)
- [@suhaibjanjua](https://github.com/suhaibjanjua)
- [@specterslient95-lgtm](https://github.com/specterslient95-lgtm)
- [@Copilot](https://github.com/apps/copilot-swe-agent)
- [@octo-patch](https://github.com/octo-patch)
- [@xiaolai](https://github.com/xiaolai)
- [@jack-reson8](https://github.com/jack-reson8)
- [@happy520ai](https://github.com/happy520ai)
- [@Whxuan0701](https://github.com/Whxuan0701)
- [@GuppyTheCat](https://github.com/GuppyTheCat)
- [@8hrsk](https://github.com/8hrsk)
- [@josselinlbe](https://github.com/josselinlbe)
- [@nickdesi](https://github.com/nickdesi)
- [@alen-hh](https://github.com/alen-hh)
- [@Swpn0neel](https://github.com/Swpn0neel)
- [@talesperito](https://github.com/talesperito)
- [@tejasashinde](https://github.com/tejasashinde)
- [@Wolfe-Jam](https://github.com/Wolfe-Jam)
- [@zealous1](https://github.com/zealous1)
- [@PzocikErwin](https://github.com/PzocikErwin)
- [@owengu-ai](https://github.com/owengu-ai)
- [@ronaldmanlupig30-web](https://github.com/ronaldmanlupig30-web)
- [@xizhuomengcontin](https://github.com/xizhuomengcontin)
- [@zebbern](https://github.com/zebbern)
- [@0xrohitgarg](https://github.com/0xrohitgarg)
- [@CeciliaZ030](https://github.com/CeciliaZ030)
- [@emanoelCarvalho](https://github.com/emanoelCarvalho)
- [@fernandorych](https://github.com/fernandorych)
- [@GeekLuffy](https://github.com/GeekLuffy)
- [@gridpin-reserve](https://github.com/gridpin-reserve)
- [@javierluraschi](https://github.com/javierluraschi)
- [@JiahaoTanXX](https://github.com/JiahaoTanXX)
- [@nikolasdehor](https://github.com/nikolasdehor)
- [@Prajeeth-12](https://github.com/Prajeeth-12)
- [@rbatista191](https://github.com/rbatista191)
- [@SnakeEye-sudo](https://github.com/SnakeEye-sudo)
- [@memurcie](https://github.com/memurcie)
- [@kimtth](https://github.com/kimtth)
- [@jiawood2006](https://github.com/jiawood2006)
- [@fullstackcrew-alpha](https://github.com/fullstackcrew-alpha)
- [@edudeftones-cloud](https://github.com/edudeftones-cloud)
- [@dz3ai](https://github.com/dz3ai)
- [@dhyabi2](https://github.com/dhyabi2)
- [@arathiesh](https://github.com/arathiesh)
- [@alapha888](https://github.com/alapha888)
- [@ununununium](https://github.com/ununununium)
- [@ymxlx](https://github.com/ymxlx)
- [@merc1305](https://github.com/merc1305)
- [@xiehuan123](https://github.com/xiehuan123)
- [@vshulcz](https://github.com/vshulcz)
- [@avivgerz-hue](https://github.com/avivgerz-hue)
- [@tuantqse90](https://github.com/tuantqse90)
- [@Rsmiyani](https://github.com/Rsmiyani)
- [@muratkaragozgil](https://github.com/muratkaragozgil)
- [@kissmyabs32](https://github.com/kissmyabs32)
- [@jackjin1997](https://github.com/jackjin1997)
- [@HuynhNhatKhanh](https://github.com/HuynhNhatKhanh)
- [@f-o-x11](https://github.com/f-o-x11)
- [@hazemezz123](https://github.com/hazemezz123)
- [@sstklen](https://github.com/sstklen)
- [@tellmefrankie](https://github.com/tellmefrankie)
- [@evadsh3ll](https://github.com/evadsh3ll)
- [@takeaseatventure](https://github.com/takeaseatventure)
- [@pushkarsingh32](https://github.com/pushkarsingh32)
- [@paperandbeyond23-gif](https://github.com/paperandbeyond23-gif)
- [@morluto](https://github.com/morluto)
- [@mdagnolops](https://github.com/mdagnolops)
- [@liyin2015](https://github.com/liyin2015)
- [@fernandezbaptiste](https://github.com/fernandezbaptiste)
- [@Ben-Home](https://github.com/Ben-Home)
- [@Antheurus](https://github.com/Antheurus)
- [@berkantay](https://github.com/berkantay)
- [@CosmoBlk](https://github.com/CosmoBlk)
- [@connerkward](https://github.com/connerkward)
- [@287523023qq-hue](https://github.com/287523023qq-hue)
- [@georgeatparallel](https://github.com/georgeatparallel)
- [@Ghost011118](https://github.com/Ghost011118)
- [@Gizzant](https://github.com/Gizzant)
- [@himanshub42](https://github.com/himanshub42)
- [@ivoIturrieta](https://github.com/ivoIturrieta)
- [@JayeHarrill](https://github.com/JayeHarrill)
- [@cruisekkk](https://github.com/cruisekkk)
- [@kench001](https://github.com/kench001)
- [@ozko00](https://github.com/ozko00)
- [@Tiger-Foxx](https://github.com/Tiger-Foxx)
- [@TerminallyLazy](https://github.com/TerminallyLazy)
- [@slavaolesik](https://github.com/slavaolesik)
- [@neutral-Stage](https://github.com/neutral-Stage)
- [@wu736139669](https://github.com/wu736139669)
- [@sahilaghara1911](https://github.com/sahilaghara1911)
- [@Ranjeet2063](https://github.com/Ranjeet2063)
- [@RamonRiosJr](https://github.com/RamonRiosJr)
- [@mosinlshaikh](https://github.com/mosinlshaikh)
- [@AssassinMaeve](https://github.com/AssassinMaeve)
- [@djmahe4](https://github.com/djmahe4)
- [@MetcalfSolutions](https://github.com/MetcalfSolutions)
- [@morsechimwai](https://github.com/morsechimwai)
- [@Musayrlsms](https://github.com/Musayrlsms)
- [@prewsh](https://github.com/prewsh)
- [@prateeks367](https://github.com/prateeks367)
- [@bibbycodes](https://github.com/bibbycodes)
- [@MohammadHijjawi97](https://github.com/MohammadHijjawi97)
- [@bucharitesh](https://github.com/bucharitesh)
- [@Reak-Z](https://github.com/Reak-Z)
- [@sraphaz](https://github.com/sraphaz)
- [@Keviniscool-boy](https://github.com/Keviniscool-boy)
- [@instax-dutta](https://github.com/instax-dutta)
- [@yubing744](https://github.com/yubing744)
- [@Quinnod345](https://github.com/Quinnod345)
- [@PabloASMD](https://github.com/PabloASMD)
- [@ProgramadorBrasil](https://github.com/ProgramadorBrasil)
- [@pravin-python](https://github.com/pravin-python)
- [@pranshuchittora](https://github.com/pranshuchittora)
- [@Pranav-Nexus](https://github.com/Pranav-Nexus)
- [@Pangolin-spg](https://github.com/Pangolin-spg)
- [@seifip](https://github.com/seifip)
- [@phuryn](https://github.com/phuryn)
- [@yabloky](https://github.com/yabloky)
- [@sergebulaev](https://github.com/sergebulaev)
- [@seankwon816](https://github.com/seankwon816)
- [@conspirafi](https://github.com/conspirafi)
- [@SchwartzKamel](https://github.com/SchwartzKamel)
- [@0xsarwagya](https://github.com/0xsarwagya)
- [@sarveshtalele](https://github.com/sarveshtalele)
- [@santifer](https://github.com/santifer)
- [@sanjay3290](https://github.com/sanjay3290)
- [@Imasaikiran](https://github.com/Imasaikiran)
- [@shubhamdevx](https://github.com/shubhamdevx)
- [@rider159159](https://github.com/rider159159)
- [@Rudra-G-23](https://github.com/Rudra-G-23)
- [@ronanguilloux](https://github.com/ronanguilloux)
- [@RomanShprenger](https://github.com/RomanShprenger)
- [@romankurnovskii](https://github.com/romankurnovskii)
- [@roli-lpci](https://github.com/roli-lpci)
- [@therohitdas](https://github.com/therohitdas)
- [@robinsadeghpour](https://github.com/robinsadeghpour)
- [@roberttidball](https://github.com/roberttidball)
- [@rkmasiello](https://github.com/rkmasiello)
- [@halith-smh](https://github.com/halith-smh)
- [@MohamedAbdallah-14](https://github.com/MohamedAbdallah-14)
- [@makeev](https://github.com/makeev)
- [@mikececco](https://github.com/mikececco)
- [@mishanefedov](https://github.com/mishanefedov)
- [@mithgalalfayez](https://github.com/mithgalalfayez)
- [@mertbaskurt](https://github.com/mertbaskurt)
- [@modi2meet](https://github.com/modi2meet)
- [@nazmulislam-lab](https://github.com/nazmulislam-lab)
- [@mksd0398](https://github.com/mksd0398)
- [@Makson179](https://github.com/Makson179)
- [@maxko87](https://github.com/maxko87)
- [@maxbaluev](https://github.com/maxbaluev)
- [@MattDavies](https://github.com/MattDavies)
- [@MatheusCampagnolo](https://github.com/MatheusCampagnolo)
- [@donbagger](https://github.com/donbagger)
- [@Marvin19700118](https://github.com/Marvin19700118)
- [@vanrensbird](https://github.com/vanrensbird)
- [@markqian](https://github.com/markqian)
- [@marina-aronchik](https://github.com/marina-aronchik)
- [@Optim-Agent](https://github.com/Optim-Agent)
- [@onkarbadve](https://github.com/onkarbadve)
- [@omaralbeik](https://github.com/omaralbeik)
- [@OlyaTi](https://github.com/OlyaTi)
- [@olgasafonova](https://github.com/olgasafonova)
- [@ohad6k](https://github.com/ohad6k)
- [@sharmanilay](https://github.com/sharmanilay)
- [@nikolai-vysotskyi](https://github.com/nikolai-vysotskyi)
- [@polnikale](https://github.com/polnikale)
- [@nia-teams-admin](https://github.com/nia-teams-admin)
- [@KhaiTrang1995](https://github.com/KhaiTrang1995)
- [@LocNguyenSGU](https://github.com/LocNguyenSGU)
- [@nedcodes-ok](https://github.com/nedcodes-ok)
- [@Necmttn](https://github.com/Necmttn)
- [@naveenshaji](https://github.com/naveenshaji)
- [@Natchannnn](https://github.com/Natchannnn)
- [@nachoiacovino](https://github.com/nachoiacovino)
- [@Musti7even](https://github.com/Musti7even)
- [@gncmustafa](https://github.com/gncmustafa)
- [@MMEHDI0606](https://github.com/MMEHDI0606)
- [@iftikharg786](https://github.com/iftikharg786)
- [@yangzichao](https://github.com/yangzichao)
- [@huyanxius](https://github.com/huyanxius)
- [@zenlee123](https://github.com/zenlee123)
- [@zeeshangulzar](https://github.com/zeeshangulzar)
- [@Hanyuyuan6](https://github.com/Hanyuyuan6)
- [@ukorvl](https://github.com/ukorvl)
- [@263311487-ux](https://github.com/263311487-ux)
- [@baskduf](https://github.com/baskduf)
- [@yogev-nimble](https://github.com/yogev-nimble)
- [@TheaDust](https://github.com/TheaDust)
- [@yashh1323](https://github.com/yashh1323)
- [@YannisKiefer](https://github.com/YannisKiefer)
- [@Cerdore](https://github.com/Cerdore)
- [@WyattAu](https://github.com/WyattAu)
- [@Wittlesus](https://github.com/Wittlesus)
- [@Siphon880gh](https://github.com/Siphon880gh)
- [@jwcastillo](https://github.com/jwcastillo)
- [@theguysaccount](https://github.com/theguysaccount)
- [@wassim-azi](https://github.com/wassim-azi)
- [@Wakmagpie](https://github.com/Wakmagpie)
- [@wahidzzz](https://github.com/wahidzzz)
- [@bulkmockupsfiller-ai](https://github.com/bulkmockupsfiller-ai)
- [@bosmdavid-gif](https://github.com/bosmdavid-gif)
- [@bin1874](https://github.com/bin1874)
- [@BenZinaDaze](https://github.com/BenZinaDaze)
- [@awss1i](https://github.com/awss1i)
- [@avimak](https://github.com/avimak)
- [@assaylabdesk-sudo](https://github.com/assaylabdesk-sudo)
- [@artem-morgunov](https://github.com/artem-morgunov)
- [@anzy-renlab-ai](https://github.com/anzy-renlab-ai)
- [@antbotlab](https://github.com/antbotlab)
- [@angelon000](https://github.com/angelon000)
- [@amalsam](https://github.com/amalsam)
- [@alfredtech2026](https://github.com/alfredtech2026)
- [@alexrosuleks](https://github.com/alexrosuleks)
- [@alexprivalov](https://github.com/alexprivalov)
- [@alexadams6ix](https://github.com/alexadams6ix)
- [@agentsvc](https://github.com/agentsvc)
- [@adriansurething](https://github.com/adriansurething)
- [@a47968207-hash](https://github.com/a47968207-hash)
- [@ziuus](https://github.com/ziuus)
- [@zillapi](https://github.com/zillapi)
- [@tarunbatta](https://github.com/tarunbatta)
- [@taksrules](https://github.com/taksrules)
- [@tomjwxf](https://github.com/tomjwxf)
- [@SebConejo](https://github.com/SebConejo)
- [@3516027002att-ui](https://github.com/3516027002att-ui)
- [@Suraj1235](https://github.com/Suraj1235)
- [@SuperJMN](https://github.com/SuperJMN)
- [@sudosubin](https://github.com/sudosubin)
- [@stas4000](https://github.com/stas4000)
- [@Enreign](https://github.com/Enreign)
- [@Specstreamai](https://github.com/Specstreamai)
- [@sohamganatra](https://github.com/sohamganatra)
- [@Simon-He95](https://github.com/Simon-He95)
- [@Silverov](https://github.com/Silverov)
- [@siddanta-ar1](https://github.com/siddanta-ar1)
- [@salemalem](https://github.com/salemalem)
- [@shouryamaanjain](https://github.com/shouryamaanjain)
- [@ShaunLinTW](https://github.com/ShaunLinTW)
- [@rainmanjam](https://github.com/rainmanjam)
- [@unitedideas](https://github.com/unitedideas)
- [@googio](https://github.com/googio)
- [@Heyvhuang](https://github.com/Heyvhuang)
- [@Vonfry](https://github.com/Vonfry)
- [@vprudnikoff](https://github.com/vprudnikoff)
- [@Sharrmavishal](https://github.com/Sharrmavishal)
- [@vssinghh](https://github.com/vssinghh)
- [@viktor-ferenczi](https://github.com/viktor-ferenczi)
- [@code-vj](https://github.com/code-vj)
- [@SenSei2121](https://github.com/SenSei2121)
- [@babysor](https://github.com/babysor)
- [@vanshyadav1408](https://github.com/vanshyadav1408)
- [@uriva](https://github.com/uriva)
- [@UrRhb](https://github.com/UrRhb)
- [@UmarSiddiqui](https://github.com/UmarSiddiqui)
- [@truongnmt](https://github.com/truongnmt)
- [@tomoyaf](https://github.com/tomoyaf)
- [@TomGranot](https://github.com/TomGranot)
- [@timwukp](https://github.com/timwukp)
- [@timini](https://github.com/timini)
- [@ThibautMelen](https://github.com/ThibautMelen)
- [@terryspitz](https://github.com/terryspitz)
- [@Onsraa](https://github.com/Onsraa)
- [@dbhurley](https://github.com/dbhurley)
- [@CraftCamp1](https://github.com/CraftCamp1)
- [@Courier-Britva](https://github.com/Courier-Britva)
- [@conorbronsdon](https://github.com/conorbronsdon)
- [@commitshow](https://github.com/commitshow)
- [@Metroxe](https://github.com/Metroxe)
- [@RoundTable02](https://github.com/RoundTable02)
- [@chenyangsu](https://github.com/chenyangsu)
- [@Clagoss](https://github.com/Clagoss)
- [@ChaosRealmsAI](https://github.com/ChaosRealmsAI)
- [@CahidArda](https://github.com/CahidArda)
- [@cj-ant](https://github.com/cj-ant)
- [@cis2042](https://github.com/cis2042)
- [@ranglang](https://github.com/ranglang)
- [@zambodotdev](https://github.com/zambodotdev)
- [@walidboulanouar](https://github.com/walidboulanouar)
- [@NicolasMauro](https://github.com/NicolasMauro)
- [@Bluemacro](https://github.com/Bluemacro)
- [@BlueSkyID666](https://github.com/BlueSkyID666)
- [@best-directories](https://github.com/best-directories)
- [@twoicewoo](https://github.com/twoicewoo)
- [@kevinmmiddleton](https://github.com/kevinmmiddleton)
- [@estevecastells](https://github.com/estevecastells)
- [@aptratcn](https://github.com/aptratcn)
- [@Elkidogz](https://github.com/Elkidogz)
- [@RabbitDesigns22](https://github.com/RabbitDesigns22)
- [@iradoweck](https://github.com/iradoweck)
- [@tomelias10](https://github.com/tomelias10)
- [@eli-alvarado](https://github.com/eli-alvarado)
- [@Nedomas](https://github.com/Nedomas)
- [@dklymentiev](https://github.com/dklymentiev)
- [@dineroenlamesa](https://github.com/dineroenlamesa)
- [@deveweber](https://github.com/deveweber)
- [@Digidai](https://github.com/Digidai)
- [@dbhat93](https://github.com/dbhat93)
- [@derricke](https://github.com/derricke)
- [@decentraliser](https://github.com/decentraliser)
- [@MAIOStudio](https://github.com/MAIOStudio)
- [@drogers0](https://github.com/drogers0)
- [@thecsdoctor](https://github.com/thecsdoctor)
- [@daniel3303](https://github.com/daniel3303)
- [@wd041216-bit](https://github.com/wd041216-bit)
- [@alexmvie](https://github.com/alexmvie)
- [@alexsoyes](https://github.com/alexsoyes)
- [@Pazificateur69](https://github.com/Pazificateur69)
- [@Al-Garadi](https://github.com/Al-Garadi)
- [@akii-technologies](https://github.com/akii-technologies)
- [@aditya-marble](https://github.com/aditya-marble)
- [@adelaidasofia](https://github.com/adelaidasofia)
- [@CyberZenithX](https://github.com/CyberZenithX)
- [@Sayeem3051](https://github.com/Sayeem3051)
- [@abhinaykrupa](https://github.com/abhinaykrupa)
- [@Abdulrahmansoliman](https://github.com/Abdulrahmansoliman)
- [@ASI2030](https://github.com/ASI2030)
- [@HMAKT99](https://github.com/HMAKT99)
- [@TobeMagic](https://github.com/TobeMagic)
- [@watchingyourback1](https://github.com/watchingyourback1)
- [@codegiveness](https://github.com/codegiveness)
- [@ALEKGG1](https://github.com/ALEKGG1)
- [@8144225309](https://github.com/8144225309)
- [@70v-Yoyo](https://github.com/70v-Yoyo)
- [@2slides](https://github.com/2slides)
- [@274326424](https://github.com/274326424)
- [@BenedictKing](https://github.com/BenedictKing)
- [@0xBreadguy](https://github.com/0xBreadguy)
- [@bekservice](https://github.com/bekservice)
- [@dieudonneAwa](https://github.com/dieudonneAwa)
- [@avij1109](https://github.com/avij1109)
- [@wede-wx](https://github.com/wede-wx)
- [@spideyashith](https://github.com/spideyashith)
- [@acbhatt12](https://github.com/acbhatt12)
- [@AshenJyy](https://github.com/AshenJyy)
- [@anup-a](https://github.com/anup-a)
- [@AntonioCardenas](https://github.com/AntonioCardenas)
- [@neurophant](https://github.com/neurophant)
- [@anthony-chaudhary](https://github.com/anthony-chaudhary)
- [@AnthonyFirth](https://github.com/AnthonyFirth)
- [@ankur-arch](https://github.com/ankur-arch)
- [@Anil-matcha](https://github.com/Anil-matcha)
- [@pagefarms](https://github.com/pagefarms)
- [@clubanderson](https://github.com/clubanderson)
- [@Andruia](https://github.com/Andruia)
- [@AlmogBaku](https://github.com/AlmogBaku)
- [@Allen930311](https://github.com/Allen930311)
- [@kennyzheng-builds](https://github.com/kennyzheng-builds)
- [@cirwel](https://github.com/cirwel)
- [@kavinduUdhara](https://github.com/kavinduUdhara)
- [@Karthikeya-Meesala](https://github.com/Karthikeya-Meesala)
- [@keyserfaty](https://github.com/keyserfaty)
- [@kage-art](https://github.com/kage-art)
- [@whatiskadudoing](https://github.com/whatiskadudoing)
- [@818cortex](https://github.com/818cortex)
- [@justin-layerv](https://github.com/justin-layerv)
- [@JunsW](https://github.com/JunsW)
- [@Junaid-PK](https://github.com/Junaid-PK)
- [@JularDepick](https://github.com/JularDepick)
- [@JuampiHernandez](https://github.com/JuampiHernandez)
- [@rafe-walker](https://github.com/rafe-walker)
- [@joselhurtado](https://github.com/joselhurtado)
- [@jonathimer](https://github.com/jonathimer)
- [@Jonohobs](https://github.com/Jonohobs)
- [@johnisanerd](https://github.com/johnisanerd)
- [@jianyangzhai](https://github.com/jianyangzhai)
- [@Jess-yaozu](https://github.com/Jess-yaozu)
- [@Mann-Makhecha](https://github.com/Mann-Makhecha)
- [@ManiShah7](https://github.com/ManiShah7)
- [@browseract-skill](https://github.com/browseract-skill)
- [@MArbeeGit](https://github.com/MArbeeGit)
- [@majorelalexis-stack](https://github.com/majorelalexis-stack)
- [@LydiaTools](https://github.com/LydiaTools)
- [@lumifyai](https://github.com/lumifyai)
- [@Svobikl](https://github.com/Svobikl)
- [@lorocopey-ocs](https://github.com/lorocopey-ocs)
- [@kromahlusenii-ops](https://github.com/kromahlusenii-ops)
- [@LoganOneal](https://github.com/LoganOneal)
- [@liujuanjuan1984](https://github.com/liujuanjuan1984)
- [@Linji-x](https://github.com/Linji-x)
- [@Licto](https://github.com/Licto)
- [@liaujianjie](https://github.com/liaujianjie)
- [@playbookTV](https://github.com/playbookTV)
- [@Krishna-Modi12](https://github.com/Krishna-Modi12)
- [@k-kolomeitsev](https://github.com/k-kolomeitsev)
- [@konradbachowski](https://github.com/konradbachowski)
- [@ljhskyso](https://github.com/ljhskyso)
- [@KKitar](https://github.com/KKitar)
- [@hank-metalbear](https://github.com/hank-metalbear)
- [@HEOJUNFO](https://github.com/HEOJUNFO)
- [@xwmxcz](https://github.com/xwmxcz)
- [@Guilherme-ruy](https://github.com/Guilherme-ruy)
- [@gregkonush](https://github.com/gregkonush)
- [@glukicov](https://github.com/glukicov)
- [@Chkhikvadze](https://github.com/Chkhikvadze)
- [@qingsongcui](https://github.com/qingsongcui)
- [@genefold-ai](https://github.com/genefold-ai)
- [@Gautam8387](https://github.com/Gautam8387)
- [@Sketchjar](https://github.com/Sketchjar)
- [@gabsferreira](https://github.com/gabsferreira)
- [@Nictheboy](https://github.com/Nictheboy)
- [@furkanerday](https://github.com/furkanerday)
- [@Franklyn-R-Silva](https://github.com/Franklyn-R-Silva)
- [@FrancyJGLisboa](https://github.com/FrancyJGLisboa)
- [@framunoz](https://github.com/framunoz)
- [@fkauanGIT](https://github.com/fkauanGIT)
- [@fclairamb](https://github.com/fclairamb)
- [@Evozim](https://github.com/Evozim)
- [@publora-team](https://github.com/publora-team)
- [@Kadajett](https://github.com/Kadajett)
- [@JaskiratAnand](https://github.com/JaskiratAnand)
- [@JanYork](https://github.com/JanYork)
- [@jamescha-earley](https://github.com/jamescha-earley)
- [@jakemarsh](https://github.com/jakemarsh)
- [@JaclynFitzpatrick](https://github.com/JaclynFitzpatrick)
- [@jcaiagent7143-ui](https://github.com/jcaiagent7143-ui)
- [@shrk7x](https://github.com/shrk7x)
- [@ivankoriako](https://github.com/ivankoriako)
- [@borzelo](https://github.com/borzelo)
- [@intellifor](https://github.com/intellifor)
- [@SfImran](https://github.com/SfImran)
- [@ilya-bogin-keenable](https://github.com/ilya-bogin-keenable)
- [@igrlk](https://github.com/igrlk)
- [@rcigor](https://github.com/rcigor)
- [@ianzepp](https://github.com/ianzepp)
- [@ianjennings](https://github.com/ianjennings)
- [@hogan-yuan](https://github.com/hogan-yuan)
- [@htafolla](https://github.com/htafolla)
- [@hvasconcelos](https://github.com/hvasconcelos)
- [@hqhq1025](https://github.com/hqhq1025)

## License

Original code and tooling are licensed under the MIT License. See [LICENSE](LICENSE).

Original documentation and other non-code written content are licensed under [CC BY 4.0](LICENSE-CONTENT), unless a more specific upstream notice says otherwise. See [docs/sources/sources.md](docs/sources/sources.md) for attributions and third-party license details.

---

## Star History

[![sickn33/antigravity-awesome-skills - Star History Chart](https://api.star-history.com/image?repos=sickn33/antigravity-awesome-skills&style=landscape1)](https://star-history.com/sickn33/antigravity-awesome-skills)

[![Star History Chart](https://api.star-history.com/svg?repos=sickn33/antigravity-awesome-skills&type=date&legend=top-left)](https://www.star-history.com/#sickn33/antigravity-awesome-skills&type=date&legend=top-left)

If Antigravity Awesome Skills has been useful, consider ⭐ starring the repo!

<!-- GitHub Topics (for maintainers): claude-code, gemini-cli, codex-cli, antigravity, cursor, github-copilot, opencode, agentic-skills, ai-coding, llm-tools, ai-agents, autonomous-coding, mcp, ai-developer-tools, ai-pair-programming, vibe-coding, skill, skills, SKILL.md, rules.md, CLAUDE.md, GEMINI.md, CURSOR.md -->
