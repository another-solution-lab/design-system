# AGENTS.md — Another Solution Lab UI & Brand Rules

Any AI coding agent generating UI, icons, READMEs, or launch cards for projects under `github.com/another-solution-lab` MUST obey these hard design constraints:

## 1. Visual System (Swiss Lab Paper × International Klein Blue)
- **Default Surface (Paper-First)**: `#FAFAF8` canvas, `#F0F0EE` subtle panels, `#FFFFFF` cards, `#0A0A0A` primary ink, `#252524` body ink, `#525252` muted text, `#D4D4D2` `1px` Swiss hairlines.
- **Dark Mode (`[data-theme="dark"]`)**: `#0B0F19` canvas, `#111827` subtle panels, `#161F33` cards, `#F8FAFC` ink, `#E2E8F0` body, `#94A3B8` muted, `#1E293B` `1px` hairlines.
- **Primary Brand Anchor**: International Klein Blue **`#002FA7`** (hover `#001D6B`; soft tint `#EBF0FC`; dark-mode inline readable link blue `#7C9BFF`).
- **Spark Accent (`<= 2%` visual area)**: Electric Ice Cyan **`#67E8F9`** strictly inside `#002FA7` or `#0B0F19` dark surfaces. On light `#FAFAF8` paper, substitute accessible **`#0369A1`** for text/lines.
- **Functional Telemetry Colors (status/benchmarks only)**: Pass `#0D9488` (dark `#2DD4BF`), Warn `#D97706` (dark `#FBBF24`), Error `#DC2626` (dark `#F87171`).
- **Forbidden**: Purple/pink AI neon gradients, heavy glowing blobs, diffuse drop-shadows, oversized pill layouts, or random per-project theme colors.

## 2. Reusable Tokens & Starters
- Import `tokens/lab-tokens.css` (plain CSS), `tokens/tailwind-theme.css` (Tailwind v4 `@theme`), or `tokens/tokens.json`.
- Mirror layout grammar from `examples/web-tool-starter.html`: `52px` sticky index topbar, `1px` borders, `4px–8px` radii, `JetBrains Mono` with `font-variant-numeric: tabular-nums` for IDs/metrics/code.

## 3. Sub-project Icon Rules (`viewBox="0 0 100 100"`)
Start from `assets/icons/subproject-icon-template.svg`:
1. Base: `<rect width="100" height="100" rx="22" fill="#002FA7"/>` (flat solid, zero gradients/shadows).
2. Birthmark: locked `<circle cx="77" cy="23" r="6.5" fill="#67E8F9"/>` with clear radius `13` around `(77, 23)`.
3. Glyph: centered inside `[18..74, 24..78]`, `#FAFAF8` bold stroke (`7.5–9`), max 3 geometric primitives, `>=4` unit negative-space gaps so `24px` sidebars stay sharp.
4. Maximum 3 colors (`#002FA7`, `#FAFAF8`, `#67E8F9`).

## 4. Attribution, Copy & Slogans
- **Slogans**: `世界不只有一种解法。` / `Beyond Default. Turn Sparks into Runnable Solutions.` / `不做概念玩具 · 把人还给灵感`.
- **Index & Credit**: `ANOTHER SOLUTION LAB // LAB-XX · BY <CREATOR>` (`LAB-01`.. for featured projects, `LAB-EXP` for quick prototypes; Creators: `GARY`, `ETHAN`, `HECTOR`, or `CO-BUILT BY ...`).
- **Footer**: `An open engineering lab backed by 另一种解 (Another Solution) · Code IP belongs to respective creators.`
- **Voice**: Concise hacker pragmatism (1-line problem, 1-line runnable command, verifiable metrics). No hype buzzwords.
