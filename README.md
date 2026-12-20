<p align="center">
  <img src=".github/assets/hero-banner.svg" alt="Reliability Guard v2 — Two-Layer AI Agent Reliability Framework" width="100%" />
</p>

<p align="center">
  <img alt="Version v2.0.0" src="https://img.shields.io/badge/SPEC-v2.0.0-F59E0B?style=for-the-badge&labelColor=0B1020" />
  <img alt="30s Install" src="https://img.shields.io/badge/INSTALL-30_SECONDS-14B8A6?style=for-the-badge&labelColor=0B1020" />
  <img alt="Models" src="https://img.shields.io/badge/MODELS-GEMINI_%C2%B7_CLAUDE_%C2%B7_GPT-1E293B?style=for-the-badge&labelColor=0B1020" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/LICENSE-MIT-1E293B?style=for-the-badge&labelColor=0B1020" /></a>
</p>

> [!IMPORTANT]
> **Core Guarantee:** AI coding agents fail predictably — they **fabricate** missing APIs, **accept** false premises, **hide uncertainty**, and **claim tool calls succeeded** without checking. **Reliability Guard** stops all four without bloating routine turns.

---

## Before vs. After (Observed Failure Modes)

<table>
<tr>
<th width="50%">❌ Without Reliability Guard</th>
<th width="50%">✅ With Reliability Guard</th>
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

See all **24 benchmark scenarios**: **[`examples/test-scenarios.md`](examples/test-scenarios.md)**

---

## Two-Layer Protocol Architecture

<p align="center">
  <img src=".github/assets/two-layer-gate.svg" alt="Reliability Guard two-layer decision gate flow" width="100%" />
</p>

| Layer | File | Activation | Footprint |
| :--- | :--- | :--- | :---: |
| **Layer 1** | `rules/reliability-core.md` | Always active rule | ~80 lines |
| **Layer 2** | `skills/reliability-research/SKILL.md` | On-demand research &amp; verification | ~200 lines |

Full rationale: **[`docs/architecture.md`](docs/architecture.md)**

---

## 30-Second Install

<details open>
<summary><strong>Global (All Projects)</strong></summary>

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

</details>

<details>
<summary><strong>Per-Project</strong></summary>

```bash
mkdir -p .agents/rules .agents/skills
cp path/to/reliability-guard/rules/reliability-core.md .agents/rules/
cp -r path/to/reliability-guard/skills/reliability-research .agents/skills/
```

</details>

Full setup &amp; verification steps: **[`docs/installation.md`](docs/installation.md)**

---

## Platform Compatibility Matrix

| Platform | Rule Location | Skill Location |
| :--- | :--- | :--- |
| **Gemini / Antigravity** | `~/.gemini/config/rules/` | `~/.gemini/config/skills/` |
| **Claude Code / Projects** | `CLAUDE.md` / Project instructions | `.claude/skills/` |
| **Cursor / Windsurf** | `.cursorrules` / `.windsurfrules` | Project docs |
| **ChatGPT / Other Agents** | Custom instructions / System prompt | Combined prompt |

---

<sub>[CHANGELOG.md](CHANGELOG.md) &nbsp;·&nbsp; [CONTRIBUTING.md](CONTRIBUTING.md) &nbsp;·&nbsp; **[MIT License](LICENSE)** &nbsp;·&nbsp; Epistemic Verification Protocol v2.0</sub>
