# MB AL AI Toolkit (Light)

Copilot Chat prompts, instructions, skills, and agents for AL development in Business Central — packaged as a VS Code extension.

> **Note:** This is a demonstration toolkit — published to share the concept of distributing AI customizations as a VS Code extension, and to showcase practical AL/BC prompt engineering. Use the included files as starting points and adapt to your team's workflow.

## What It Does

Install the extension → prompts, instructions, skill, and agent are immediately available in VS Code Copilot Chat. No configuration needed.

| Type | Files | How It Works |
|---|---|---|
| **Prompts** | 4 prompt files | Available as `/` slash commands in Copilot Chat |
| **Instructions** | 2 instruction files | Auto-applied when context matches (AL files, general) |
| **Skill** | 1 agent skill (demo) | Available as `/al-sortrecordref` in chat |
| **Agent** | 1 custom agent (demo) | Available in the agent picker dropdown |

## Included Files

### Prompts (`/` slash commands)

| Command | Description | Model |
|---|---|---|
| `/al-docs-code` | Generate business-focused documentation for AL code | Claude Haiku 4.5 |
| `/al-review-code` | Review AL code for quality, security, performance | Claude Sonnet 4.6 |
| `/al-refactor-code` | Review and refactor AL code | Claude Sonnet 4.6 |
| `/al-unit-tests` | Generate unit tests for AL procedures | Claude Sonnet 4.6 |

### Instructions (auto-applied)

| File | Scope | Content |
|---|---|---|
| `al-best-practices` | `*.al` files | AL code style, naming, 5 performance rules, error handling patterns, quality checklist |
| `general` | All files | PTE context, YAGNI/KISS/DRY principles, code organization |

### Skill (demo)

| Skill | Description |
|---|---|
| `al-sortrecordref` | Expert guidance on sorting records dynamically using RecordRef in Business Central — SortRecordRef, SetView, ascending/descending, best practices |

### Agent (demo)

| Agent | Description |
|---|---|
| `al-fast` | Speed-optimized autonomous AL development agent — rapid execution, parallel tool usage, AL build cycle integration |

## Requirements

- **VS Code** 1.109.0 or later
- **GitHub Copilot** extension
- **GitHub Copilot Chat** extension

## Installation

Download the latest `.vsix` file from [GitHub Releases](https://github.com/mbaic/mb-al-ai-toolkit/releases).

**Option A — Command line:**
```bash
code --install-extension mb-al-ai-toolkit-0.1.0.vsix
```

**Option B — VS Code UI:**
1. Open VS Code
2. `Ctrl+Shift+P` → **Extensions: Install from VSIX...**
3. Select the downloaded `.vsix` file
4. Reload when prompted

That's it. Prompts, instructions, skill, and agent are immediately available.

## Usage

**Prompts:** Type `/` in Copilot Chat to see available slash commands. Select a prompt and provide your AL code or file path.

**Instructions:** Automatic. When you work with `.al` files, the AL best practices instructions are included in Copilot's context. General instructions apply to all files.

**Skill:** Type `/al-sortrecordref` in chat, or let the agent invoke it automatically when your question involves RecordRef sorting.

**Agent:** Select `al-fast` from the agent picker dropdown in the Chat view for speed-optimized AL development.

**Verify installation:** Right-click in the Chat view → **Diagnostics** to see all loaded prompts, instructions, skills, and agents.

## Why a VS Code Extension?

VS Code 1.109+ supports distributing Copilot Chat customizations natively via extension contribution points (`chatPromptFiles`, `chatInstructions`, `chatSkills`, `chatAgents`). This means:

- **One install** — no manual file copying to `.github/` folders
- **Portable** — works across machines and projects
- **Easy updates** — download new `.vsix`, reinstall

This extension contains **zero TypeScript code**. It is purely declarative — just `package.json` + markdown files. The simplest approach that works.

## Related Repositories

| Repository | Description |
|---|---|
| [al-vsc-copilot-prompts](https://github.com/mbaic/al-vsc-copilot-prompts) | Standalone prompt files (same content, for manual installation) |
| [al-pte-vsc-instructions](https://github.com/mbaic/al-pte-vsc-instructions) | Standalone instruction files (same content, for manual installation) |

## License

MIT License

Copyright (c) 2026 Milos Baic

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
