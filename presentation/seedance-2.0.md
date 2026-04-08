---
marp: true
theme: default
class: invert
paginate: true
size: 16:9
title: Seedance 2.0 — Quad-Modal AI Filmmaking Engine
author: Emily (@iamemily2050)
style: |
  :root {
    --cyan: #00f0ff;
    --purple: #b000ff;
    --pink: #ff006e;
    --yellow: #ffbe0b;
    --bg: #0d1117;
    --fg: #e6edf3;
  }
  section {
    background: linear-gradient(135deg, #0d1117 0%, #161b22 100%);
    color: var(--fg);
    font-family: 'Inter', 'Segoe UI', sans-serif;
    padding: 60px;
  }
  section.title {
    background: radial-gradient(circle at 30% 30%, rgba(0,240,255,0.15), transparent 60%),
                radial-gradient(circle at 70% 70%, rgba(176,0,255,0.15), transparent 60%),
                linear-gradient(135deg, #0d1117 0%, #161b22 100%);
    text-align: center;
    justify-content: center;
  }
  h1 {
    color: var(--cyan);
    font-weight: 800;
    letter-spacing: -0.02em;
    border-bottom: 2px solid var(--purple);
    padding-bottom: 0.3em;
  }
  section.title h1 {
    font-size: 3.2em;
    border: none;
    background: linear-gradient(90deg, var(--cyan), var(--purple), var(--pink));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  h2 { color: var(--pink); font-weight: 700; }
  h3 { color: var(--yellow); }
  strong { color: var(--cyan); }
  code {
    background: #1a1f2a;
    color: var(--cyan);
    padding: 2px 8px;
    border-radius: 4px;
  }
  pre {
    background: #010409 !important;
    border: 1px solid #30363d;
    border-left: 4px solid var(--cyan);
    border-radius: 6px;
  }
  pre code { background: transparent; color: var(--fg); }
  table {
    border-collapse: collapse;
    width: 100%;
    font-size: 0.85em;
  }
  th {
    background: rgba(176,0,255,0.2);
    color: var(--cyan);
    border-bottom: 2px solid var(--purple);
    padding: 10px;
    text-align: left;
  }
  td {
    border-bottom: 1px solid #30363d;
    padding: 8px 10px;
  }
  blockquote {
    border-left: 4px solid var(--pink);
    background: rgba(255,0,110,0.08);
    color: var(--fg);
    padding: 12px 20px;
    font-style: normal;
  }
  ul li::marker { color: var(--cyan); }
  ol li::marker { color: var(--pink); }
  footer { color: #6e7681; }
  section::after {
    color: var(--cyan);
    font-weight: 600;
  }
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
  }
  .badge {
    display: inline-block;
    background: rgba(0,240,255,0.1);
    border: 1px solid var(--cyan);
    color: var(--cyan);
    padding: 4px 12px;
    border-radius: 12px;
    font-size: 0.75em;
    margin: 2px;
  }
footer: 'Seedance 2.0 · v4.0.0 · Emily (@iamemily2050)'
---

<!-- _class: title -->
<!-- _paginate: false -->
<!-- _footer: '' -->

# Seedance 2.0

## Quad-Modal AI Filmmaking Engine

**Text-to-Video · Image-to-Video · Video-to-Video · Reference-to-Video**

<br>

<span class="badge">v4.0.0</span> <span class="badge">22 Skills</span> <span class="badge">5 Languages</span> <span class="badge">10+ Platforms</span> <span class="badge">MIT</span>

<br>

`Emily (@iamemily2050)` · `ByteDance · Dreamina · Jimeng`

---

# `>` What is Seedance 2.0?

A modular **agent skill library** for directing cinematic AI video on ByteDance's Seedance 2.0 model family.

<div class="columns">
<div>

### For AI Filmmakers
Stop writing flat prompts. Get a full **director's toolkit**:
- Camera language
- Motion control
- Lighting design
- Character fidelity
- Audio sync
- VFX integration

</div>
<div>

### For Agent Builders
- **22 independently-loadable sub-skills**
- Root `SKILL.md` is only **75 lines**
- Agents load only the modules they need
- **Zero token waste** — maximum precision
- Compliant with [AgentSkills open standard](https://agentskills.io/)

</div>
</div>

---

# `>` Two Workflows

| Workflow | Best for | Philosophy |
|:---|:---|:---|
| **Max Detail** (Long Form) | Professional production, complex scenes, max creative control | Leave no detail to chance. Specify everything. |
| **Max Performance** (Short Form) | Quick iteration, single clips, high-volume generation | Trust the model. Focus on the emotional core. |

<br>

> **Field note (Feb 2026):** Seedance V2 currently performs significantly better with **short prompts (<2000 chars) written in Chinese**. For best results, use the Max Performance workflow.

---

# `>` Cognitive Architecture — v4.0.0

Three core skills redesigned with **cognitive opcodes** inspired by [agi-in-md](https://github.com/Cranot/agi-in-md).

### 🎭 `seedance-interview` — L8 Construction-First
AI builds a "Safe" draft immediately, then asks the user to **attack** it. The attack reveals the true creative intent — *cinematic friction* — which becomes the prompt's foundation.

### ✍️ `seedance-prompt` — L7 Concealment Check
Scans for **concealment words** ("beautiful", "stunning", "epic") that hide a lack of visual information. Each is deconstructed into measurable, observable detail.

### 🔧 `seedance-troubleshoot` — L11 Conservation Law
When a prompt consistently fails, the AI identifies the fundamental trade-off (e.g., `Detail × Motion = Constant`) and **inverts** the design to find a creative escape route.

---

# `>` Skill Constellation — Core Pipeline

| Skill | | What it does |
|:---|:---:|:---|
| `seedance-interview` / `-short` | 🎭 | Pre-production interview → creative brief |
| `seedance-prompt` / `-short` | ✍️ | Prompt construction & compression |
| `seedance-camera` | 🎥 | Camera movement, framing, anti-drift locks |
| `seedance-motion` | 🏃 | Action choreography, fight physics, extensions |
| `seedance-lighting` | 💡 | Lighting, atmosphere, time-of-day specs |
| `seedance-characters` | 🎭 | Character identity locking, `@Tag` assignment |
| `seedance-style` | 🎨 | Visual style, render-engine tokens, period looks |
| `seedance-vfx` | ✨ | VFX contracts, particles, destruction, energy |

---

# `>` Skill Constellation — Pipeline & Governance

| Skill | | What it does |
|:---|:---:|:---|
| `seedance-audio` | 🔊 | Native audio, lip-sync, `@Audio1` reference |
| `seedance-pipeline` | 🔗 | ComfyUI, API integration, Firebase Studio |
| `seedance-recipes` | 📖 | Genre templates: ads, fights, music videos |
| `seedance-troubleshoot` | 🔧 | QA checklists & emergency fixes |
| `seedance-copyright` | ⚖️ | IP rules, safe substitutions, Feb 2026 data |
| `seedance-antislop` | 🚫 | Removes AI filler language & hollow superlatives |

> **22 sub-skills total** — each independently loadable, each compliant with the AgentSkills open standard.

---

# `>` Multilingual Precision

Five dedicated cinematic vocabulary modules for **native-language prompt engineering**.

| Language | Module | Terms | Tradition |
|:---|:---|---:|:---|
| 🇨🇳 **Chinese** | `vocab-zh` | **400+** | Douyin / CSDN practitioner lineage |
| 🇯🇵 **Japanese** | `vocab-ja` | 280+ | Anime & live-action |
| 🇰🇷 **Korean** | `vocab-ko` | 270+ | K-drama & K-cinema |
| 🇪🇸 **Spanish** | `vocab-es` | 270+ | Castilian + Latin American |
| 🇷🇺 **Russian** | `vocab-ru` | 270+ | Eisenstein / Tarkovsky tradition |

Plus **`seedance-examples-zh`** — 16 battle-tested Chinese prompts across 7 genres (short drama, advertising, animation, product, VFX, cinematography, beat sync).

---

# `>` Platform Matrix — Works Everywhere

<div class="columns">
<div>

- ✅ **Antigravity**
- ✅ **Gemini CLI**
- ✅ **Firebase Studio**
- ✅ **Claude Code**
- ✅ **OpenClaw / ClawHub**

</div>
<div>

- ✅ **GitHub Copilot**
- ✅ **Codex**
- ✅ **Cursor**
- ✅ **Windsurf**
- ✅ **OpenCode**

</div>
</div>

<br>

Each platform has a documented install path, one-liner install command, and `metadata` block declared in all 22 skills.

---

# `>` Quick Install

```bash
# Claude Code / OpenClaw
claude skills install https://github.com/Emily2040/seedance-2.0

# Antigravity
antigravity skills install https://github.com/Emily2040/seedance-2.0

# Gemini CLI
gemini skills install https://github.com/Emily2040/seedance-2.0

# Cursor · Windsurf · Codex · OpenCode
cursor  skills install https://github.com/Emily2040/seedance-2.0
windsurf skills install https://github.com/Emily2040/seedance-2.0
codex   skills install https://github.com/Emily2040/seedance-2.0
opencode skills install https://github.com/Emily2040/seedance-2.0
```

One command. Twenty-two skills. Ten platforms.

---

# `>` Repository Architecture

```text
seedance-2.0/
├── SKILL.md              ← Root entry point (75 lines)
├── README.md             ← Project overview + install matrix
├── CHANGELOG.md          ← v3.0.0 → v4.0.0
├── LICENSE               ← MIT
├── skills/               ← 22 modular sub-skills
│   ├── seedance-interview/      🎭  L8 Construction-First
│   ├── seedance-prompt/         ✍️  L7 Concealment Check
│   ├── seedance-troubleshoot/   🔧  L11 Conservation Law
│   ├── seedance-{camera,motion,lighting,...}/
│   ├── seedance-vocab-{zh,ja,ko,es,ru}/
│   └── seedance-examples-zh/
└── references/           ← 5 reference files
    ├── platform-constraints.md
    ├── json-schema.md
    ├── prompt-examples.md
    ├── storytelling-framework.md
    └── quick-ref.md
```

---

# `>` Feb 2026 Status Report

> ⚠️ **Copyright enforcement actions** have reshaped the Seedance 2.0 landscape.

- 🗓️ **API global release delayed** — planned Feb 24, pushed back
- 🚫 **Real-person face uploads paused** — ByteDance, Feb 15
- 🛡️ **Content filters tightened** — franchise characters, anime IPs, streaming originals
- ⚖️ **Legal pressure from** — Disney, Paramount Skydance, Netflix, MPA, SAG-AFTRA

<br>

### Mitigation
Run **`seedance-copyright`** before every generation. The skill reflects the current post-enforcement state with live Feb 2026 enforcement data and safe substitution tables.

---

# `>` Version History (Highlights)

| Version | Date | Changes |
|:---|:---|:---|
| **4.0.0** | 2026-02-28 | Cognitive Architecture upgrade (L7/L8/L11 opcodes) |
| 3.8.0 | 2026-02-27 | Dual Workflow System (Max Detail + Max Performance) |
| 3.7.0 | 2026-02-26 | Director's Journey interview + storytelling framework |
| 3.6.1 | 2026-02-26 | `vocab-zh` → 400+ terms · `examples-zh` launched |
| 3.6.0 | 2026-02-25 | Full 10-platform cross-compatibility |
| 3.5.0 | 2026-02-25 | OpenClaw / ClawHub compliance pass |
| 3.0.0 | 2026-02-25 | Initial quad-modal release |

Full history in [`CHANGELOG.md`](../CHANGELOG.md).

---

# `>` Compliance & Quality

All 22 skills pass the **[AgentSkills open standard](https://agentskills.io/)** validation:

- ✅ `name` — lowercase, hyphen-separated, no dots or spaces
- ✅ `description` — single-quoted, verb-first, includes **WHEN** trigger phrases
- ✅ `license: MIT` · `user-invocable: true` · `user-invokable: true`
- ✅ `tags:` array + `metadata` with `version`, `updated`, `author`, platform blocks
- ✅ `metadata.parent: seedance-20` on all 22 sub-skills
- ✅ No illegal top-level custom fields

**One standard. Ten platforms. Zero fragmentation.**

---

<!-- _class: title -->
<!-- _paginate: false -->
<!-- _footer: '' -->

# Thank You

## Ready to direct AI cinema?

<br>

**Repository** — `github.com/Emily2040/seedance-2.0`
**Author** — Emily (@iamemily2050)
**License** — MIT © 2026

<br>

<span class="badge">𝕏 @iamemily2050</span> <span class="badge">IG @iamemily2050</span> <span class="badge">GitHub @Emily2040</span>

<br>

*Built with precision — AI artist, filmmaker, and agent skill architect.*
