<p align="right">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logos/lab-lockup-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/logos/lab-lockup-light.png" />
    <img src="./assets/logos/lab-lockup-light.png" alt="Another Solution Lab" width="460" />
  </picture>
</p>

<p align="center">
  <code>ANOTHER SOLUTION LAB // OFFICIAL DESIGN SYSTEM V1.0</code>
</p>

<h1 align="center">Another Solution Lab · Brand &amp; UI Design System</h1>

<p align="center">
  <strong>Beyond Default. Turn Sparks into Runnable Solutions.</strong><br />
  <sub>世界不只有一种解法 · Ship Real Closure, Not Toys.</sub>
</p>

<p align="center">
  <a href="https://another-solution-lab.github.io/design-system/"><strong>Interactive Brand Manual ↗</strong></a> ·
  <a href="https://another-solution-lab.github.io/design-system/web-tool-starter.html">Web Tool UI Starter ↗</a> ·
  <a href="https://another-solution-lab.github.io/design-system/social-cards.html">Social Card Studio ↗</a> ·
  <a href="./AGENTS.md">AGENTS.md</a>
</p>

---

![Another Solution Lab Brand & Family Icon Overview](./assets/logos/lab-overview-board.png)

## Why This Design System?

This repository is the **single source of truth** for visual identity, UI tokens, iconography, README layouts, and AI agent guidelines across all repositories, skills, plugins, and web tools under `another-solution-lab`.

- **Aesthetic**: **Swiss Lab Paper × International Klein Blue** — warm paper surface (`#FAFAF8`), crisp `1px` hairlines (`#D4D4D2`), pure International Klein Blue (`#002FA7`), and Electric Ice Cyan spark accents (`#67E8F9`), paired with a semantic Dark Terminal mode (`#0B0F19`).
- **Family Uniform**: Every sub-project shares the same restrained palette and distinguishes itself via a **minimal white geometric glyph on a `#002FA7` squircle + locked top-right `#67E8F9` spark dot**, alongside explicit creator attribution (`ANOTHER SOLUTION LAB // LAB-XX · BY <CREATOR>`).

---

## Core Palette

| Role | Paper Mode (Default) | Dark Terminal Mode | CSS Token | Area / Rule |
| :--- | :---: | :---: | :--- | :--- |
| **Canvas** | `#FAFAF8` | `#0B0F19` | `--lab-paper` | `75%` (with subtle `#F0F0EE` / `#111827`) |
| **Ink & Hairline** | `#0A0A0A` / `#D4D4D2` | `#F8FAFC` / `#1E293B` | `--lab-ink` / `--lab-line` | `15%` (`1px` borders over drop shadows) |
| **Klein Blue** | `#002FA7` | `#002FA7` (text `#7C9BFF`) | `--lab-klein` / `--lab-klein-text` | `8%` (icon base, primary CTA, index code) |
| **Ice Cyan Spark** | `#67E8F9` (text `#0369A1`) | `#67E8F9` | `--lab-cyan` / `--lab-cyan-ink` | `<=2%` (birthmark dot & terminal cursor) |

---

## Quick Start for New Projects

### 1. Use UI Tokens & Reference Starter
- **Plain CSS / HTML**: Drop in [`tokens/lab-tokens.css`](./tokens/lab-tokens.css) (`<html data-theme="dark">` toggles Dark Terminal mode).
- **Tailwind CSS v4 (React / Vite / Next.js)**: Import [`tokens/lab-tokens.css`](./tokens/lab-tokens.css) + [`tokens/tailwind-theme.css`](./tokens/tailwind-theme.css).
- **Cross-platform JSON**: Consume [`tokens/tokens.json`](./tokens/tokens.json).
- **Web Tool Reference UI**: Inspect or copy [`examples/web-tool-starter.html`](./examples/web-tool-starter.html) for a complete Swiss control deck + dark telemetry bay layout.

### 2. Install the AI Agent Skill
```bash
git clone https://github.com/another-solution-lab/design-system.git /tmp/asl-design-system
mkdir -p ~/.agents/skills && cp -R /tmp/asl-design-system/skills/another-solution-lab-brand ~/.agents/skills/
```

Once installed (or by referencing [`AGENTS.md`](./AGENTS.md)), any AI coding assistant can automatically generate matching UIs, icons, and READMEs for future Lab projects.

---

## Downloads

Download the print-ready PDF Brand Book and offline asset archive from [**GitHub Releases (`v1.0.0`)**](https://github.com/another-solution-lab/design-system/releases).

---

<p align="center">
  <sub><strong>世界不只有一种解法 · Beyond Default. Turn Sparks into Runnable Solutions.</strong></sub><br />
  <sub>An open engineering lab backed by <strong>另一种解 (Another Solution)</strong> · Code IP belongs to respective creators.</sub>
</p>
