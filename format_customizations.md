---
trigger: model_decision
description: "建立、修改或重構 Antigravity 自定義組件 (Rules/Skills/Agents/Hooks/Plugins) 時觸發：Customization standards for placement, priority, triggers, YAML/JSON schemas, separation of concerns, and language conventions."
---

# Antigravity Customization Architecture & Format Standards

Defines file placement, override precedence, responsibility boundaries, and YAML Frontmatter rules for all 5 Antigravity customization types (Rules, Skills, Agents, Hooks, Plugins).

---

### 1. Two-Tier Directory Hierarchy (Workspace Overrides Global)

All customizations follow **Workspace-local overrides Global** with **pre-installed progressive disclosure (zero cold start)**:

| Component | Global Path (Shared Base) | Workspace Path (Project Override) |
| :--- | :--- | :--- |
| **Rules** | `~/.gemini/config/rules/*.md`<br>`~/.gemini/config/rules/AGENTS.md` | `.agents/rules/*.md`<br>`.agents/rules/AGENTS.md` (or `<root>/AGENTS.md`) |
| **Skills** | `~/.gemini/config/skills/<name>/SKILL.md` | `.agents/skills/<name>/SKILL.md` (or `.agents/skills.json`) |
| **Agents** | `~/.gemini/config/agents/<name>/agent.md` | `.agents/agents/<name>/agent.md` |
| **Hooks** | `~/.gemini/config/hooks.json` | `.agents/hooks.json` |
| **Plugins** | `~/.gemini/config/plugins/<name>/plugin.json` | `.agents/plugins/<name>/plugin.json` (or `.agents/plugins.json`) |

```text
├── Global (~/.gemini/config/)
│   ├── rules/{AGENTS.md, <rule-name>.md}
│   ├── skills/<name>/SKILL.md
│   ├── agents/<name>/agent.md
│   ├── hooks.json
│   └── plugins/<name>/plugin.json
└── Workspace (<project_root>/.agents/)
    ├── rules/{AGENTS.md, <rule-name>.md}
    ├── skills/<name>/SKILL.md
    ├── agents/<name>/agent.md
    ├── hooks.json
    └── plugins/<name>/plugin.json
```

---

### 2. Dual-Track Rule Parsing & YAML/JSON Specs

#### A. `AGENTS.md` vs `rules/<name>.md`
Per Go core `parseRuleInfo` (applies to global, workspace, and plugin `rules/`):
1. **Privileged Always-On Rules (`rules/AGENTS.md` or `GEMINI.md`)**:
   - Skips `SplitMarkdownFrontmatter`; hardcoded as `trigger: always_on`.
   - Plain Markdown body ONLY (**no** YAML Frontmatter required/parsed).
2. **Standard Rules (`rules/<name>.md`)**:
   - Parses `customizations.RuleFrontmatter` (`trigger`, `description`, `glob`/`globs`) via `categorizeRule`.
   - **MUST** declare `trigger:` in `{always_on, model_decision, glob, manual}`. **NEVER** use `always_on: true` (throws `Invalid rule trigger: 0` and silently drops the rule).
   - Exception: `rules/README.md` without frontmatter is skipped as documentation.

#### B. Four Legal `trigger` Values
1. **`always_on`**: Always loaded (counts toward the 20,000-token rule budget; file MUST stay `<= 24,000` bytes).
2. **`model_decision`**: Injects 1-line summary; full body loaded semantically on demand. **MUST include `description:`**.
3. **`glob`**: Auto-loaded when reading/editing matching paths. **MUST include `globs:` or `glob:`** (e.g., `"**/*.{ts,tsx}, **/frontend/**"`).
4. **`manual`**: Never auto-injected; loaded only on explicit user/workflow reference.

#### C. Skills (`skills/<name>/SKILL.md`)
Frontmatter MUST include `name` (matching directory name) and bilingual `description` with action verbs, CLI script names, and file-extension triggers. Resolve scripts workspace-first, global-fallback (see `path_resolution_and_migration_standards.md`):
```bash
SCRIPT_PATH="$([ -f .agents/skills/<name>/scripts/<script>.py ] && echo .agents/skills/<name>/scripts/<script>.py || echo ~/.gemini/config/skills/<name>/scripts/<script>.py)"
python3 "$SCRIPT_PATH" ...
```

#### D. Subagent Definitions (`agents/<name>/agent.md`)
Per `customizations.AgentFrontmatter`: `enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools` are `define_subagent` JSON args ONLY and are **silently ignored in YAML**. Static `agent.md` MUST declare `tools` and `inheritMcp` explicitly (body MUST start with `# H1`):
```yaml
---
name: <agent-name>
description: "Bilingual role & trigger summary"
model: pro           # pro | flash | flash_lite | inherit
subagent: true       # auto-injects send_message when true
mainAgent: false     # hide leaf workers from /agents UI when false
inheritMcp: false
tools:               # omitting defaults to read-only set; NEVER list both view_file and read_file
  - read_file
  - write_file
  - edit_file        # omit for pure advisors (architect / redteam)
  - run_command
  - manage_task
  # Leaf specialists MUST NOT include define_subagent / invoke_subagent / manage_subagents
---
```
*(Note: Pure advisors such as `architect` / `redteam` MUST restrict writes to `.agents/logs/` and `.agents/scratchpad/`.)*

#### E. Official Plugins (`plugins/<name>/plugin.json`)
Bundle domain `skills/`, `agents/`, `rules/`, `hooks.json`, and `mcp_config.json` strictly under standard Antigravity plugin layout (never invent custom `blueprints/` directories). `rules/AGENTS.md` inside a plugin is always-on; other `rules/*.md` follow Section 2.A/B.

---

### 3. Five-in-One Separation of Concerns
1. **Rule (`What` / Policy & SOP)**: Global policies, hardware/quality gates, `model_decision` routers, and workspace `.agents/rules/AGENTS.md` project stage gates. Pure policy—no volatile Python implementations.
2. **Skill (`How` / Atomic Toolkit)**: Self-contained Python/Bash scripts, SDKs, CLIs, and unit tests. Zero hardcoded external paths or project-specific files in tests.
3. **Agent (`Who` / Leaf Specialist)**: Persona, tone, write-path whitelist, and out-of-band log contract.
4. **Hook (`When` / Lifecycle Guardrail)**: Deterministic `SessionStart`, `PreToolUse`, `Stop` automation in `hooks.json`.
5. **Plugin (`Where` / Namespaced Bundle)**: Official distributable bundle container.

---

### 4. Zero Feature Loss Mandate
- **Pre-verified extraction**: Never strip algorithms or operational details from a Rule until they exist in a Skill with 100% passing unit tests.
- **Human-in-the-loop gate**: Present a clear before/after change list and obtain explicit user approval before deleting, slimming, or restructuring global components.

---

### 5. Language Authoring Standard (English Body + Bilingual Triggers)

When creating or refactoring customization components, follow this split-language convention (aligned with `prompt_engineering_standards.md`):

| Component | Trigger / Metadata (`description`) | Body Language | Exceptions |
| :--- | :--- | :--- | :--- |
| **`always_on` Rules** | N/A | **Concise English** (lowest token overhead) | Concrete Chinese lexical examples if needed |
| **Domain Rules (`rules/*.md`)** | **Bilingual (TC + EN)** keywords | **Concise English** | Taiwanese Mandarin style/glossary examples |
| **Skills (`skills/*/SKILL.md`)** | **Bilingual (TC + EN)** action keywords | **Concise English** (CLI, APIs, workflows) | Chinese domain terms when matching local files |
| **Agents (`agents/*/agent.md`)** | **Bilingual (TC + EN)** role summary | **Concise English** (boundaries, output schema) | Chinese persona/tone samples for CN output |
| **Human Records (`handovers/`, `README.md`)** | N/A | **Traditional Chinese** (or user's preferred language) | — |
