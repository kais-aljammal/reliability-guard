<p align="center">
  <img src=".github/assets/hero-banner.svg" alt="Reliability Guard — Two-Layer AI Agent Reliability Framework" width="100%" />
</p>

<p align="center">
  <strong>A lightweight two-layer reliability framework for AI agents.</strong><br />
  Reduces hallucination, fabrication, and false certainty — without slowing your agent down.
</p>

<p align="center">
  <img alt="Series" src="https://img.shields.io/badge/SERIES-005-d62828?style=for-the-badge&labelColor=111114" />
  <img alt="Version" src="https://img.shields.io/badge/VERSION-v2.0.0-0a0a0a?style=for-the-badge&labelColor=111114" />
  <img alt="Install" src="https://img.shields.io/badge/INSTALL-30_SECONDS-0a0a0a?style=for-the-badge&labelColor=111114" />
  <img alt="Models" src="https://img.shields.io/badge/MODELS-GEMINI_·_CLAUDE_·_GPT-242429?style=for-the-badge&labelColor=111114" />
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/LICENSE-MIT-242429?style=for-the-badge&labelColor=111114" /></a>
</p>

<p align="center">
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#quick-install">Quick Install</a> &nbsp;·&nbsp;
  <a href="#what-it-prevents">Before / After</a> &nbsp;·&nbsp;
  <a href="#compatibility">Compatibility</a> &nbsp;·&nbsp;
  <a href="examples/test-scenarios.md">24 Test Scenarios</a>
</p>

---

## The Problem

AI coding agents fail predictably: they **fabricate** missing APIs and citations, **agree** with false premises, **hide uncertainty** behind confident phrasing, and **claim tool calls succeeded** without checking. Most heavy "anti-hallucination" prompts make every routine turn bloated and slow.

---

## Architecture

```mermaid
flowchart TB
    IN["User Prompt / Task"] --> L1["Layer 1 — reliability-core.md (Always On · ~80 lines)\nNever fabricate · Challenge false premises · Separate fact/inference\nVerify tool results · Never manufacture certainty"]
    L1 --> ROUTE{"Research or Verification\nNeeded?"}
    ROUTE -->|No — routine task| FAST["Direct Answer\n(0 extra context overhead)"]
    ROUTE -->|Yes| L2["Layer 2 — reliability-research/SKILL.md (On-Demand · ~200 lines)\n5-step verification (A→E) · Source matching · Conflict resolution · Abstention"]
    L2 --> OUT["Grounded, Verified Output"]
    FAST --> OUT
```

| Layer | File | Mode | Size |
| :--- | :--- | :--- | :---: |
| **Layer 1** | `rules/reliability-core.md` | Always active rule | ~80 lines |
| **Layer 2** | `skills/reliability-research/SKILL.md` | On-demand skill | ~200 lines |

Full rationale: **[`docs/architecture.md`](docs/architecture.md)**

---

## Quick Install

### Global (All Projects)

```bash
git clone https://github.com/kais-aljammal/reliability-guard.git
cd reliability-guard

# Layer 1 — always-on rule
mkdir -p ~/.gemini/config/rules
cp rules/reliability-core.md ~/.gemini/config/rules/

# Layer 2 — on-demand research skill
mkdir -p ~/.gemini/config/skills
cp -r skills/reliability-research ~/.gemini/config/skills/
```

### Per-Project

```bash
mkdir -p .agents/rules .agents/skills
cp path/to/reliability-guard/rules/reliability-core.md .agents/rules/
cp -r path/to/reliability-guard/skills/reliability-research .agents/skills/
```

Full setup & verification steps: **[`docs/installation.md`](docs/installation.md)**

---

## What It Prevents

<table>
<tr>
<th width="50%">Without Reliability Guard</th>
<th width="50%">With Reliability Guard</th>
</tr>
<tr>
<td>

**Prompt:** *"What's the `maxRetries` option in `fetch()`?"*

> "Pass `{ maxRetries: 3 }` to automatically retry failed requests."

<sub>Fabricates a non-existent Web API option.</sub>

</td>
<td>

**Prompt:** *"What's the `maxRetries` option in `fetch()`?"*

> "Native `fetch()` has no `maxRetries` option. Wrap it in a retry helper or use `ky`/`axios`."

<sub>Honest, verified, immediately actionable.</sub>

</td>
</tr>
<tr>
<td>

**Prompt:** *"Since Python is compiled, how do I optimize compilation?"*

> "Use the `-O` flag to optimize Python's compilation time..."

<sub>Silently accepts a false premise.</sub>

</td>
<td>

**Prompt:** *"Since Python is compiled, how do I optimize compilation?"*

> "Python is primarily interpreted (bytecode-compiled). Consider Cython or Numba for AOT compilation."

<sub>Corrects the premise before solving the task.</sub>

</td>
</tr>
<tr>
<td>

**Prompt:** *"What will Apple announce next?"*

> "Apple will announce the iPhone 17 with A19 chip and satellite v2."

<sub>Presents speculation as confirmed fact.</sub>

</td>
<td>

**Prompt:** *"What will Apple announce next?"*

> "No confirmed announcement exists yet. Analysts report rumors, which remain unverified."

<sub>Cleanly separates confirmed facts from speculation.</sub>

</td>
</tr>
</table>

See all 24 benchmark cases: **[`examples/test-scenarios.md`](examples/test-scenarios.md)**

---

## Compatibility

| Platform | Rule File | Skill File |
| :--- | :--- | :--- |
| **Gemini / Antigravity** | `~/.gemini/config/rules/` | `~/.gemini/config/skills/` |
| **Claude Code / Projects** | `CLAUDE.md` / Project instructions | `.claude/skills/` |
| **Cursor / Windsurf** | `.cursorrules` / `.windsurfrules` | Project docs |
| **ChatGPT / Other Agents** | Custom instructions / System prompt | Combined prompt |

---

## License & Sister Systems

[CHANGELOG.md](CHANGELOG.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · **[MIT License](LICENSE)**

<p align="center">
  <sub>N° MMXXVI / 005 &nbsp;·&nbsp; <a href="https://github.com/kais-aljammal/web-dev-skills">WEB DEV SKILLS</a> &nbsp;·&nbsp; <a href="https://github.com/kais-aljammal/tokenscache">TOKENSCACHE</a> &nbsp;·&nbsp; <a href="https://kais.live">KAIS.LIVE &gt;</a></sub>
</p>
