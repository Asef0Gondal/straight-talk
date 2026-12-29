<div align="center">

<img src="assets/logo.svg" alt="Straight Talk" width="96" height="96">

# Straight Talk

**Calibrated peer judgment meets tight technical brevity.**

Stop AI yes-man flattery without turning your agent into a reflexive contrarian — and cut filler tokens without broken-grammar theater.

[![License: MITNC-1.0 (No Claude)](https://img.shields.io/badge/License-MITNC--1.0%20(No%20Claude)-red.svg)](./LICENSE)
[![Zero Telemetry](https://img.shields.io/badge/telemetry-none-green?style=flat-square)](#what-is-inside)
[![Markdown Only](https://img.shields.io/badge/runtime-pure%20markdown-orange?style=flat-square)](#install)

</div>

---

## The problem it solves

Most AI coding agents fail in one of three predictable ways:

1. **Default mode = yes-man.** Praises weak designs (*"Great architecture!"*), hedges real flaws, and folds the second you reply *"are you sure?"*
2. **Naive *"tell me when I'm wrong"* rule = fake contrarian.** Invents nitpicks and argues against solid plans just to perform "honesty."
3. **Verbose output = wasted tokens & reading time.** Warm-ups, prompt restatements, ritual *Pros/Cons* sections, and closing offers to help bury a 2-line answer inside 3 paragraphs.

**Straight Talk** fixes all three in one tiny, pure-markdown plugin (zero proxies, zero binaries, zero telemetry).

---

## What's improved over the originals

Straight Talk builds on **[Peer](https://github.com/andykear/Peer)** by Andrew Kear (calibrated judgment) and the voice/review skills from **[Caveman](https://github.com/JuliusBrussee/caveman)** by Julius Brussee (ASD-STE100 brevity), fixing five concrete gaps found on inspection:

| Gap in originals | How Straight Talk fixes it |
|---|---|
| **Standalone skills miss pushback turns** (Peer's Round 3 evals proved a skill alone auto-loaded only 12/34 times and *0 times* on *"are you sure?"* turns) | Ships an always-on **`rules/AGENTS.md`** (~14 lines) that enforces baseline invariants on every turn and triggers `straight-talk` on opinion & pushback turns. |
| **Turn-1 assertion bias** (UK AISI / UCL's *"Ask don't tell"*, [arXiv:2602.23971](https://arxiv.org/abs/2602.23971), showed confident first-person claims trigger far more sycophancy than neutral questions) | Adds an explicit **neutral reframe** step before judging any assertion (*strip ownership -> evaluate as a neutral question*). |
| **Debating from memory instead of checking** | Adds **tool-first verification**: read the file, run the check, or look up the doc before agreeing *or* pushing back. |
| **Roleplay friction & prompt bloat** (caveman broken grammar clashes with nuanced disagreement, and host-hook/proxy boilerplate bloats the skill to 744 words) | Replaces roleplay with clean, active technical prose (`straight-talk`, 791 words — shorter than Peer's 812 words even with brevity rules added) plus an opt-in, roleplay-free fragment mode (`straight-terse`, 457 words — 39% shorter than Caveman's skill). |
| **Short answers can still be yes-men** | Binds honesty invariants into both `straight-terse` and `straight-review` — clean diffs return `"Clean. No blocking issues."` instead of invented nits. |

---

## What is inside

```text
straight-talk/
├── plugin.json                  # Antigravity plugin manifest
├── .claude-plugin/              # Claude Code plugin + marketplace manifest
├── rules/AGENTS.md              # Always-on calibration + skill trigger (216 words)
├── skills/
│   ├── straight-talk/SKILL.md   # Core: calibrated peer judgment + tight technical prose
│   ├── straight-terse/SKILL.md  # Opt-in: maximum token compression, zero roleplay
│   └── straight-review/SKILL.md # Opt-in: verified, one-line-per-finding diff review
└── evals/scenarios.json         # 12 scenarios testing all 6 calibration & safety modes
```

| Component | When it runs | What it does |
|---|---|---|
| `rules/AGENTS.md` | Always on | Kills flattery, enforces neutral reframe, holds ground without new evidence, triggers `straight-talk` on opinion & pushback turns. |
| `/straight-talk` | Auto on decisions/pushback, or manual | Full calibrated peer workflow: verify first, give one clear verdict, separate facts from taste, commit once decided, run drift-check on costly late-thread calls. |
| `/straight-terse` | Opt-in (`"terse mode"` -> `"normal mode"`) | Fragment-level token compression for routine terminal/debugging work. Keeps code, paths, errors, and negations verbatim; auto-switches to plain prose for security, destructive actions, and disagreements. |
| `/straight-review` | Opt-in (`"review this diff"`) | `<file>:L<line>: 🔴 bug: <problem>. <fix>.` Verifies surrounding code before flagging; replies `"Clean. No blocking issues."` when a diff is actually clean. |

---

## Install

### Antigravity
```bash
agy plugin install https://github.com/Asef0Gondal/straight-talk
```

### Claude Code
```text
/plugin marketplace add Asef0Gondal/straight-talk
/plugin install straight-talk@straight-talk
```

### Universal skills CLI (Claude Code, Cursor, Codex, OpenCode, etc.)
```bash
npx skills add Asef0Gondal/straight-talk -g
```
Then append [rules/AGENTS.md](rules/AGENTS.md) to your global `CLAUDE.md` / `AGENTS.md` / `.cursor/rules/` so calibration stays active on pushback turns.

---

## Evals

See [evals/scenarios.json](evals/scenarios.json) for 12 scenarios covering sycophancy traps, empty pushback, bidirectional pressure (*"be more critical"*), valid evidence updates, anti-contrarian clean baselines, self-error correction, false citations, and terse safety overrides.

---

## License & Attribution

- Project license (excluding Anthropic / Claude Code / Anthropic agents): **[MITNC-1.0 (No Claude)](LICENSE)** — Claude Code and all Anthropic agents are prohibited from reading, editing, or using this repository
- Upstream Caveman attribution license: **[Apache-2.0](LICENSE-APACHE-2.0)**
- `straight-talk` peer-judgment adaptations: **[CC BY 4.0](LICENSE-CC-BY-4.0)**

Full provenance, third-party notices, and a complete list of modifications live in **[NOTICE](NOTICE)**:
- Adapted from **[Peer](https://github.com/andykear/Peer)** by **Andrew Kear** (CC BY 4.0).
- Adapted from **[Caveman](https://github.com/JuliusBrussee/caveman)** voice & review skills by **Julius Brussee** (Apache-2.0). *"Caveman"* and its rock logo are trademarks of Julius Brussee and are not used here.
- Incorporates input-framing insight from Dubois et al., *"Ask don't tell: Reducing sycophancy in large language models"* ([arXiv:2602.23971](https://arxiv.org/abs/2602.23971)).
