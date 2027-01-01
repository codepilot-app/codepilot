<img src="docs/icon-readme.png" width="32" height="32" alt="CodePilot" style="vertical-align: middle; margin-right: 8px;" /> CodePilot
===

**A multi-model AI agent desktop client** -- connect any AI provider, extend with MCP & skills, control from your phone, and let your assistant learn your workflow.

---

![CodePilot](apps/site/public/screenshots/en/chat-window.webp)

<details>
<summary>More of the current interface</summary>

| Skills and extensions | Connect AI services |
| --- | --- |
| ![Skills and extensions](apps/site/public/screenshots/en/plugins-window.webp) | ![Connect AI services](apps/site/public/screenshots/en/providers-window.webp) |

</details>

---

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [CodePilot-x64.7z](../../releases) | Run installer → launch CodePilot |
| **Linux x64** | [CodePilot-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [CodePilot-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [CodePilot-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |

macOS builds (13+) are signed with Developer ID, notarized, stapled, and verified by Gatekeeper. Windows builds are unsigned and may show SmartScreen; after manually installing the first Windows updater-capable release, later stable versions can update in-app, and the app verifies the metadata SHA-512 but does not claim independent Authenticode publisher verification. Linux releases remain manual downloads.

---

## Why CodePilot

### Multi-provider, one interface

Connect to **17+ AI providers** out of the box. Switch providers and models mid-conversation without losing context.

| Category | Providers |
|---|---|
| Direct API | Anthropic, OpenRouter |
| Cloud platforms | AWS Bedrock, Google Vertex AI |
| Chinese AI providers | Zhipu GLM (CN/Global), Kimi, Moonshot, MiniMax (CN/Global), Volcengine Ark (Doubao), Xiaomi MiMo, Aliyun Bailian (Qwen) |
| Local & self-hosted | Ollama, LiteLLM |
| Custom | Any Anthropic-compatible or OpenAI-compatible endpoint |
| Media | Google Gemini (image generation) |

### Beyond coding — a full AI agent

CodePilot started as a coding tool but has grown into a **general-purpose AI agent desktop**:

- **Assistant Workspace** — Persona files, persistent memory, onboarding flows, and daily check-ins. Your assistant learns your preferences and adapts over time.
- **Generative UI** — AI can create interactive dashboards, charts, and visual widgets rendered live in-app.
- **Remote Bridge** — Connect to Telegram, Feishu, Discord, QQ, and WeChat. Send messages from your phone, get responses on your desktop.
- **MCP + Skills** — Add MCP servers (stdio / sse / http) with runtime monitoring. Define reusable skills or install from the skills.sh marketplace.
- **Media Studio** — AI image generation with batch tasks, gallery, and tagging.
- **Task Scheduler** — Schedule recurring tasks with cron expressions or intervals.

### Built for daily use

- Pause, resume, and **rewind sessions to any checkpoint**
- **Split-screen** dual sessions side by side
- Track **token usage and costs** with daily charts
- Import Claude Code CLI session history
- Dark / Light theme toggle
- English + Chinese interface

---

## Quick Start

1. Install CodePilot using the table in [Install](#install)
2. Launch CodePilot
3. **Configure a Provider** in **Settings > Providers** — add your API key for any supported provider
4. Start a conversation

> **Note:** Installing the Claude Code CLI unlocks additional capabilities like direct file editing, terminal commands, and git operations. It is recommended but not required for basic chat.

---

## Core Capabilities

### Conversation & Interaction

| Capability | Details |
|---|---|
| Interaction modes | Code / Plan / Ask |
| Reasoning effort | Low / Medium / High / Max + Thinking mode |
| Permission control | Default / Full Access, per-action approval |
| Session control | Pause, resume, rewind to checkpoint, archive |
| Model switching | Change model mid-conversation |
| Split screen | Side-by-side dual sessions |
| Attachments | Files and images with multimodal vision support |
| Slash commands | /help /clear /cost /compact /doctor /review and more |

### Extensions & Integrations

| Capability | Details |
|---|---|
| Providers | 17+ providers: Anthropic, OpenRouter, Bedrock, Vertex, Zhipu GLM, Kimi, Moonshot, MiniMax, Volcengine, MiMo, Bailian, Ollama, LiteLLM, custom endpoints |
| MCP servers | stdio / sse / http, runtime status monitoring |
| Skills | Custom / project / global skills, skills.sh marketplace |
| Bridge | Telegram / Feishu / Discord / QQ / WeChat remote control |
| CLI import | Import Claude Code CLI .jsonl session history |
| Image generation | Gemini image gen, batch tasks, gallery |

### Data & Workspace

| Capability | Details |
|---|---|
| Assistant Workspace | Persona files (soul.md, user.md, claude.md, memory.md), onboarding, daily check-ins, persistent memory |
| Generative UI | AI-created interactive dashboards and visual widgets |
| File browser | Project file tree with syntax-highlighted preview |
| Git panel | Status, branches, commits, worktree management |
| Usage analytics | Token counts, cost estimates, daily usage charts |
| Task scheduler | Cron-based and interval scheduling with persistence |
| Local storage | SQLite (WAL mode), all data stays on your machine |
| i18n | English + Chinese |
| Themes | Dark / Light, one-click toggle |

---

## First Launch

1. **Configure a Provider** — Go to **Settings > Providers** and add credentials for the provider you want to use. CodePilot includes presets for all major providers — just pick one and enter your API key.
2. **Create a conversation** — Pick a working directory, select a mode (Code / Plan / Ask), and choose a model.
3. **Set up Assistant Workspace** (optional) — Go to **Settings > Assistant**, choose a workspace directory, and enable Onboarding. CodePilot creates `soul.md`, `user.md`, `claude.md`, and `memory.md` at the workspace root.
4. **Add MCP servers** (optional) — Go to the **MCP** page in the sidebar to add and manage MCP servers. Custom skills are managed on the separate **Skills** page.
5. **Install Claude Code CLI** (optional) — For advanced features like file editing and terminal commands, install the Claude Code CLI.

---

## Platform & Installation Notes

macOS stable builds are signed with Developer ID, notarized, stapled, and verified by Gatekeeper. If macOS reports that the developer cannot be verified or the file is damaged, stop and report it instead of bypassing the warning. Windows builds are unsigned and may show SmartScreen. After manually installing the first Windows updater-capable release, later stable versions can update in-app: the app verifies the metadata SHA-512 but does not claim independent Authenticode publisher verification. Linux updates remain manual.

For Windows, verify the installer checksum first; if it matches and the source is trusted, click "More info", then "Run anyway". If organization policy removes that option, contact the device administrator instead of weakening system-wide protection.

---

## FAQ

<details>
<summary>Do I need the Claude Code CLI?</summary>

No. You can use CodePilot with any supported provider (OpenRouter, Zhipu GLM, Volcengine, Ollama, etc.) without the Claude Code CLI. The CLI is only needed if you want Claude to directly edit files, run terminal commands, or use git operations on your machine. For chat and assistant features, just configure a provider and start a conversation.
</details>

<details>
<summary>Configured a Provider but no models appear</summary>

Verify the API key is valid and the endpoint is reachable. Some providers (Bedrock, Vertex) require additional environment variables or IAM configuration beyond the API key. Use the built-in diagnostics (**Settings > Providers > Run Diagnostics**) to check connectivity.
</details>

<details>
<summary>Where are the Assistant Workspace files?</summary>

When you set up a workspace, CodePilot creates four Markdown files at the **workspace root directory**: `soul.md` (personality), `user.md` (user profile), `claude.md` (rules), and `memory.md` (long-term notes). State tracking (onboarding progress, check-in dates) is stored in the `.assistant/` subdirectory. Daily memories go to `memory/daily/`.
</details>

<details>
<summary>Bridge requires additional setup per platform</summary>

Each Bridge channel (Telegram, Feishu, Discord, QQ, WeChat) requires its own bot token or app credentials. Go to the **Bridge** page in the sidebar to configure channels. You will need to create a bot on the target platform first and provide the token to CodePilot.
</details>

---

## License

Business Source License 1.1 (BSL-1.1)

- **Personal / academic / non-profit use**: free and unrestricted
- **Commercial use**: requires a separate license
- **Change date**: 2029-03-16 — after which the code converts to Apache 2.0
