# Cognitive Router

> A universal **Human-AI Cognitive Decoupling & Routing** Agent Skill.  
> Stop wishful prompting. Ground reality first, then route deterministic inputs through a 7-mode external cognitive loop.

## Why This Exists

Most unproductive AI sessions fail for the same reason: **wishful prompting** — handing an open-ended, ungrounded black box to an LLM and hoping it guesses reality.

High-leverage human-AI collaboration works differently:

1. **Human handles the reality boundary first** — extracting deterministic intermediate artifacts (code, logs, notes, data, concrete observations) from messy reality.
2. **External compute scales the decoupled cognitive loop** — instead of defaulting to generic "summarize / write this", inputs are routed intentionally across **7 distinct cognitive modes**.
3. **Human keeps control, judgment, and bandwidth** — protected by explicit gates against interface tax, cognitive overload, and subtle menu capture.

## Architecture Overview

```text
Raw Reality / Messy Context
        │
        ▼
┌───────────────────────────────────────────┐
│ Step 0: Decoupling Gate                   │
│  1. Grounding Gate (no wishful guessing)  │
│  2. Interface-Tax Gate (worth handing off?)│
│  3. Embodied-Friction Gate (keep craft?)  │
└───────────────────────────────────────────┘
        │  Deterministic Input
        ▼
┌───────────────────────────────────────────┐
│ Step 1: 7-Mode Cognitive Router           │
│  1. External Probe       (World → Signals)│
│  2. Cognitive Amplify    (Many → One)     │
│  3. Adversarial Critique (Thesis ↔ Anti)  │
│  4. Option Expansion     (One → Many)     │
│  5. Attention Throttling (Overload → ≤3)  │
│  6. Crystallization      (Dynamic → Asset)│
│  7. Bounded Execution    (Spec → Loop)    │
└───────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────┐
│ Step 2: Exit Audit                        │
│  • Exoskeleton vs. Wheelchair check       │
│  • Anti-Menu-Capture check                │
└───────────────────────────────────────────┘
```

## Repository Layout

```text
cognitive-router/
├── SKILL.md                    # Core skill instructions (progressive-disclosure entry)
├── references/
│   ├── seven-modes.md          # Detailed playbook & anti-patterns for all 7 modes
│   └── templates.md            # Copy-ready routing, decision-brief & retro templates
├── README.md
└── LICENSE
```

## Installation

### Global Agent Skill (Antigravity / Codex / `.agents` compatible)

Copy this repository into your global skills folder:

```bash
# macOS / Linux
git clone <your-repo-url> ~/.agents/skills/cognitive-router

# Windows (PowerShell)
git clone <your-repo-url> "$env:USERPROFILE\.agents\skills\cognitive-router"
```

### Project-Scoped Skill

Place it under `.agents/skills/cognitive-router/` inside any project repository.

### Tool-Agnostic Usage

Even outside skill-enabled agents, you can paste `SKILL.md` into any AI system prompt or project instructions and invoke it directly.

## Quick Usage

Once installed, trigger it naturally in any new conversation:

- *"走路由：这是我刚整理出来的原始笔记，先帮我判断该走哪两条路径。"*
- *"进引擎，认知跟不上了，帮我走反向节流 + 结果锚定倒推。"*
- *"用 cognitive-router 的视角对抗模式，拆一下我这个方案的盲区。"*
- *"把刚才跑通的方法走经验晶体化，编成一份脱离对话也能用的协议。"*

## License

MIT
