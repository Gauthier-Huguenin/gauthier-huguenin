<h1 align="center">Gauthier Huguenin</h1>

<p align="center">
  <strong>Founder of <a href="https://kirako.ai">Kirako</a> · AI agents, automation and training for businesses.</strong>
</p>

<p align="center">
  At Kirako, we build agents that work inside a company's existing tools. We also help teams learn to use AI and audit where it can actually help.
</p>

<p align="center">
  <a href="https://kirako.ai"><img src="https://img.shields.io/badge/Kirako-kirako.ai-000000?style=for-the-badge" alt="Kirako website"></a>
</p>

## Building now

| Project | What it proves | Status |
| --- | --- | --- |
| **[Kirako](https://kirako.ai)** | Custom AI agents and automation, AI training and on-site audits for businesses | Active |
| **[Skills IA for French lawyers](https://github.com/Gauthier-Huguenin/skills-avocats-fr)** | An open-source pack of 8 interoperable skills for traceable, human-reviewed legal casework across Claude, ChatGPT, Hermes and OpenClaw | Released and open source |
| **[ScreenPolish](https://getscreenpolish.com)** | A privacy-first SaaS for producing polished screenshots directly in the browser | Live |
| **[omp-mistral-subscription](https://github.com/Gauthier-Huguenin/omp-mistral-subscription)** | An OMP extension to use a Mistral Vibe subscription (browser sign-in, plan-quota billing, Mistral and GLM models) in a third-party coding agent | Open source |

## Selected public work

- **[Production AI agent blueprints](https://github.com/Gauthier-Huguenin/production-ai-agent-blueprints)**: executable reference implementations for signed ingress, durable jobs, idempotency, retries, leases and dead-lettering.
- **[Canvas Memory Guard](https://github.com/Gauthier-Huguenin/canvas-memory-guard)**: dependency-free TypeScript preflight checks that reject unsafe browser canvas allocations before they happen.
- **[n8n + Plaud AI meeting notes](https://github.com/Gauthier-Huguenin/n8n-plaud-ai-meeting-notes)**: Plaud recordings collected through the official MCP server, classified by one LLM call, then filed and logged by deterministic n8n nodes, with storage adapters (Google Drive, OneDrive, Dropbox) and CRM adapters (Attio, HubSpot, Pipedrive, Twenty).
- **[n8n + Pennylane invoicing](https://github.com/Gauthier-Huguenin/n8n-pennylane-auto-invoicing)**: three documented workflows for invoice creation, payment tracking and overdue reminders.
- **[impots-tax](https://github.com/Gauthier-Huguenin/impots-tax)** (archived): sourced French tax data, bilingual rendering, Docker deployment and an n8n-to-GitHub reporting pipeline. Open source under MIT, free for anyone to fork and reuse.
- **[GPT-5.6 frontend comparison](https://github.com/Gauthier-Huguenin/haribo-gpt-5.6-comparison)**: one prompt, three independent Codex sessions, unedited outputs and reproducible artifact measurements.
- **[+33 Chrome extension](https://github.com/Gauthier-Huguenin/PLUS33-App)**: a published utility for normalizing French telephone numbers locally.
- **[AppleTV Wake for Android TV](https://github.com/Gauthier-Huguenin/appletv-wake-android-tv)**: an Android TV app that turns the TV on when the Apple TV wakes (Apple's Companion protocol, ported from pyatv) and switches to a second HDMI device on a double press of mute. Built in an afternoon for a TCL set whose remote broke.


## Selected writing

- **[Where to start with AI in a company](https://kirako.ai/en/blog/first-ai-project-smb)**: five first-project families, what must stay human, and how to pick a first useful project before buying another tool.
- **[AI agent in production: where should companies put human approval?](https://kirako.ai/en/blog/ai-agent-production-human-approval-sme)**: action levels, risk gates, n8n review steps, logs and safe rollout rules in practice.
- **[10 AI agents for multiple e-commerce sites](https://kirako.ai/en/blog/ten-ai-agents-for-multiple-ecommerce-sites)**: a field report on agent roles, Discord threads, MCP, model routing and guardrails across several stores.
- **[A day testing Mistral AI](https://kirako.ai/en/blog/mistral-ai-business-one-day-field-test)**: observed results, limitations and costs of Mistral Vibe, GLM 5.3, Shieldstral, OCR 4.1 and Medium 3.5 for business AI decisions.

## Open-source contributions

### Merged

- [enescingoz/awesome-n8n-templates #163](https://github.com/enescingoz/awesome-n8n-templates/pull/163): contributed a ready-to-import, credential-free Pennylane webhook invoicing workflow.

### Under review

- [Gathin23/cleanyourtv #1683](https://github.com/Gathin23/cleanyourtv/pull/1683): list AppleTV Wake for Android TV in the community showcase.
- [can1357/oh-my-pi #13875](https://github.com/can1357/oh-my-pi/pull/13875): add the Mistral Vibe browser sign-in login to the built-in `mistral` provider, so subscriptions bill on the plan quota instead of API credits.
- [NousResearch/hermes-agent #70104](https://github.com/NousResearch/hermes-agent/pull/70104): update Grok Build model selection and permission configuration guidance.
- [romainsimon/paperasse #63](https://github.com/romainsimon/paperasse/pull/63): add a tested, read-only Pennylane Company API v2 transaction fetcher.
- [runcat-dev/RunnerGallery #53](https://github.com/runcat-dev/RunnerGallery/pull/53): contribute an original monochrome pug runner and packaged assets for RunCat Neo.
- [hardikpandya/stop-slop #52](https://github.com/hardikpandya/stop-slop/pull/52): add Hermes and bilingual writing support.
- [cfdude/mcp-namecheap #11](https://github.com/cfdude/mcp-namecheap/pull/11): repair the published npm executable and refresh setup documentation.
- [yusufipk/imagen-openrouter #3](https://github.com/yusufipk/imagen-openrouter/pull/3): add current image models and provider mappings.
- [0xSero/ascii-art #1](https://github.com/0xSero/ascii-art/pull/1): add a `requirements.txt` so the skill's Python dependencies install from one file.
- [0xSero/ascii-art #2](https://github.com/0xSero/ascii-art/pull/2): validate scene JSON in `build_scene.py` up front, naming the missing keys instead of a raw `KeyError`.
- [0xSero/ascii-art #3](https://github.com/0xSero/ascii-art/pull/3): accept SVG input in `photo_dots.py`, rasterizing headlessly via the playwright build the skill already depends on.
- [NousResearch/hermes-official-plugins #294](https://github.com/NousResearch/hermes-official-plugins/pull/294): fix the Claude subscription provider failing every turn when an `ANTHROPIC_API_KEY` is set for the API-key route — the conflicting keys are stripped from the child env instead (repro live on a hosted Hermes instance, closes #157).

Items under review are not presented as accepted until the maintainers merge them.

## What I work on

- Autonomous agents connected to business tools
- n8n workflows and API integrations
- Agent deployment, observability and operations
- Production deployments with Docker, Coolify and AWS
- AI audits, roadmaps and practical team training

## Working stack

`Hermes Agent` · `OpenClaw` · `n8n` · `TypeScript` · `Python` · `PostgreSQL` · `Docker` · `Coolify` · `AWS`

## Contact

Exploring an AI agent, automation or training project? Start with **[kirako.ai](https://kirako.ai)**.
