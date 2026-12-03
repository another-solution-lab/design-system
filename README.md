<p align="right">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logos/lab-lockup-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/logos/lab-lockup-light.png" />
    <img src="./assets/logos/lab-lockup-light.png" alt="另一种解 Lab · Another Solution Lab" width="460" />
  </picture>
</p>

<p align="center">
  <code>ANOTHER SOLUTION LAB // OFFICIAL DESIGN SYSTEM V1.0</code>
</p>

<h1 align="center">另一种解 Lab · 官方品牌与 UI 设计系统</h1>

<p align="center">
  <strong>世界不只有一种解法。</strong><br />
  <sub>Beyond Default. Turn Sparks into Runnable Solutions.</sub><br />
  <sub>不做概念玩具 · 把人还给灵感</sub>
</p>

<p align="center">
  <a href="https://another-solution-lab.github.io/design-system/"><strong>在线交互式视觉手册 ↗</strong></a> ·
  <a href="https://another-solution-lab.github.io/design-system/web-tool-starter.html">Web 工具 UI 参考样板 ↗</a> ·
  <a href="https://another-solution-lab.github.io/design-system/social-cards.html">社媒首发卡出图台 ↗</a> ·
  <a href="./docs/brand-spec.md">完整规范文档</a>
</p>

---

![另一种解 Lab 官方 Logo 与家族图标总览板](./assets/logos/lab-overview-board.png)

## 为什么建立这套统一设计系统？

`another-solution-lab` 旗下持续孵化开源工具、Agent Skills、插件与实验性 Web 应用。为告别“每开一个新项目随机换一套黑紫 AI 渐变皮肤”的割裂感，本仓库作为**组织级唯一视觉与 UI 基准源（Single Source of Truth）**，统一所有后续项目的色彩、图标、排版、UI 组件、GitHub 门面与首发视觉。

- **美学母体**：**瑞士实验手稿风（Paper-First 双模）**——暖白纸底 `#FAFAF8` + `1px` 秩序框线 `#D4D4D2` + 国际克莱因蓝 `#002FA7` + 电光冰青 `#67E8F9`，内置 1:1 映射的极客暗黑终端模式 `#0B0F19`。
- **强家族制服制**：所有子项目默认统一色板，通过「**蓝章底座 + 暖白粗线几何隐喻 + 右上固定冰青胎记星**」与 **`LAB-XX · BY <CREATOR>`** 双锚点建立清晰单品辨识度。

---

## 核心色板速查

| 色彩角色 | Paper 亮色默认 | Dark 暗黑终端 | CSS Token | 占比与规范 |
| :--- | :---: | :---: | :--- | :--- |
| **画布主底** | `#FAFAF8` | `#0B0F19` | `--lab-paper` | `75%`（含次级灰 `#F0F0EE` / `#111827`） |
| **墨水与网格** | `#0A0A0A` / `#D4D4D2` | `#F8FAFC` / `#1E293B` | `--lab-ink` / `--lab-line` | `15%`（`1px` 实线分割替代弥散阴影） |
| **核心克莱因蓝** | `#002FA7` | `#002FA7`（文字 `#7C9BFF`） | `--lab-klein` / `--lab-klein-text` | `8%`（图标方章、主按钮、高亮编号） |
| **电光冰青火花** | `#67E8F9`（白底字 `#0369A1`） | `#67E8F9` | `--lab-cyan` / `--lab-cyan-ink` | `≤2%`（蓝/暗底右上胎记星与终端光标） |

---

## 快速接入新项目（Web / Tailwind / AI Agent）

### 1. 直接引入 UI Tokens
- **原生 CSS / HTML**：拷贝 [`tokens/lab-tokens.css`](./tokens/lab-tokens.css) 即可获得亮暗双模 CSS 变量与基础原子类（`<html data-theme="dark">` 一键切换暗黑）。
- **Tailwind CSS v4（React / Vite / Next.js）**：同时引入 [`tokens/lab-tokens.css`](./tokens/lab-tokens.css) 与 [`tokens/tailwind-theme.css`](./tokens/tailwind-theme.css)。
- **跨端项目（SwiftUI / Flutter / 脚本）**：读取标准 JSON [`tokens/tokens.json`](./tokens/tokens.json)。
- **单页 Web 工具 UI 参考骨架**：直接参照或拷贝 [`examples/web-tool-starter.html`](./examples/web-tool-starter.html)（含顶栏编号署名、亮暗切换、控制台、终端日志与评测表）。

### 2. 给你的 AI Coding Agent 装上 Lab 品牌技能
仓库已内置标准 Agent Skill（[`skills/another-solution-lab-brand/`](./skills/another-solution-lab-brand/SKILL.md)）与根目录 [`AGENTS.md`](./AGENTS.md)：

```bash
git clone https://github.com/another-solution-lab/design-system.git /tmp/asl-design-system
mkdir -p ~/.agents/skills && cp -R /tmp/asl-design-system/skills/another-solution-lab-brand ~/.agents/skills/
```

安装后，在任何新项目中只需对 AI 说一句 **“按另一种解 Lab 规范做 UI / 生成图标 / 写 README（编号 LAB-XX，作者 <Name>）”** 即可自动对齐。

---

## 仓库目录导览

```text
design-system/
├── AGENTS.md                         # AI 编程助手硬约束指令速查页
├── tokens/
│   ├── lab-tokens.css                # 亮暗双模原生 CSS Variables + 原子类
│   ├── tailwind-theme.css            # Tailwind CSS v4 @theme 映射适配器
│   └── tokens.json                   # 跨端 W3C 风格 Design Tokens JSON
├── assets/
│   ├── logos/                        # 官方母标 7 种规格 (.svg/.png) + 总览板
│   └── icons/                        # 子项目蓝章图标模板 + LAB-01~03 示范图标
├── examples/
│   └── web-tool-starter.html         # 单页瑞士风格极客 Web 工具参考样板
├── templates/
│   └── github-readme-template.md     # 子项目标准 GitHub README 骨架
├── docs/
│   ├── index.html                    # GitHub Pages 在线交互式视觉手册
│   ├── brand-spec.md                 # 完整品牌调性与设计规范文档
│   └── social-cards.html             # 小红书 3:4 & GitHub 16:9 可编辑首发卡
└── skills/
    └── another-solution-lab-brand/   # 可直接安装的开源 AI Agent Skill
```

> 完整印刷级 PDF 手册与离线视觉资产压缩包请前往右侧 [**Releases (`v1.0.0`)**](https://github.com/another-solution-lab/design-system/releases) 下载。

---

<p align="center">
  <sub><strong>世界不只有一种解法 · Beyond Default. Turn Sparks into Runnable Solutions.</strong></sub><br />
  <sub>An open engineering lab backed by <strong>另一种解 (Another Solution)</strong> · Code IP belongs to respective creators.</sub>
</p>
