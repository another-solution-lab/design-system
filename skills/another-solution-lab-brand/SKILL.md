---
name: another-solution-lab-brand
description: >-
  另一种解 Lab（Another Solution Lab）官方品牌调性、色调系统与家族化 UI 设计规范执行技能（V1.0）。
  当开发或改造归属「另一种解 Lab / another-solution-lab」的开源仓库、Agent 插件、Skill、CLI、Web/桌面实验工具，
  或要求“按另一种解 Lab 风格设计 UI / 图标 / README / 小红书与 X 首发卡”时调用。
  触发词：另一种解 Lab、Another Solution Lab、Lab 风格、Lab 品牌规范、按 Lab 走、Lab 图标、LAB-01。
---

# 另一种解 Lab（Another Solution Lab）官方设计系统执行规范

## 一、品牌核心口号与署名铁律

1. **官方口号（Slogan）**
   - 中文主口号：**世界不只有一种解法。**
   - 英文主口号：**`Beyond Default. Turn Sparks into Runnable Solutions.`**
   - 核心信条副标：**`不做概念玩具 · 把人还给灵感`**
2. **「精选编号 + 显式创作者署名」双锚点制**
   - 正式收录进 Lab 展墙的项目按序编号：`LAB-01`、`LAB-02`、`LAB-03`……；随手实验或未编号原型统一标 **`LAB-EXP`**（不占主序列号）。
   - 顶栏、README 眉标与首发卡必须显式并列创作者署名（代码版权归原贡献者个人或共创小组所有）：
     - 单人主创：`ANOTHER SOLUTION LAB // LAB-XX · BY GARY`（或 `BY ETHAN` / `BY HECTOR`）
     - 联合共创：`ANOTHER SOLUTION LAB // LAB-XX · CO-BUILT BY GARY & ETHAN`
   - 页脚 / README 底部固定背书条：
     `An open engineering lab backed by 另一种解 (Another Solution) · Code IP belongs to respective creators.`
3. **文案语态红线**
   - **克制极客腔**：1 句话直指具体痛点 + 1 行命令可直接运行 + 外部盲测/实测指标说话。
   - **严禁黑话**：禁用“王炸、颠覆、史诗级、吊打、赋能、100% 零幻觉”等浮夸营销词。

---

## 二、强家族制服色调系统（Swiss Paper × Klein Blue × Ice Cyan）

所有 Lab 子项目**默认 100% 统一穿同一套家族色彩制服**（严禁私自捏造紫粉霓虹 AI 渐变主题色；单品靠几何符号与 `LAB-XX` 编号区分）。可直接引入 [lab-tokens.css](assets/lab-tokens.css) 或仓库中的 `tokens/tailwind-theme.css`、`tokens/tokens.json`。

### 1. Paper-First 默认亮色模式（黄金配比 `75% 纸白 : 15% 碳墨 : 8% 克莱因蓝 : ≤2% 冰青`）
- **画布与表面（75%）**：实验暖白 `--lab-paper: #FAFAF8` ｜ 标本浅灰 `--lab-paper-2: #F0F0EE` ｜ 纯白卡片 `--lab-surface: #FFFFFF`
- **墨色与 `1px` 瑞士网格线（15%）**：一级标题 `--lab-ink: #0A0A0A` ｜ 正文 `--lab-text: #252524` ｜ 次级注释 `--lab-muted: #525252` ｜ 结构细线 `--lab-line: #D4D4D2`
- **核心灵魂主色（8%）**：国际克莱因蓝 `--lab-klein: #002FA7`（Hover `--lab-klein-deep: #001D6B`；浅雾蓝胶囊底 `--lab-klein-soft: #EBF0FC`）
- **火花信标色（≤2%）**：电光冰青 `--lab-cyan: #67E8F9`（**仅用于 `#002FA7` 蓝底或 `#0B0F19` 暗底内的右上胎记星与光标**；在 `#FAFAF8` 浅色纸底上书写青色文字/引线时，强制映射为高对比光学深青 `--lab-cyan-ink: #0369A1`）

### 2. Dark Terminal 极客暗黑模式（`[data-theme="dark"]`）
- 背景 `--lab-paper: #0B0F19` ｜ 次级槽 `--lab-paper-2: #111827` ｜ 卡片 `--lab-surface: #161F33` ｜ 细线 `--lab-line: #1E293B`
- 标题 `--lab-ink: #F8FAFC` ｜ 正文 `--lab-text: #E2E8F0` ｜ 注释 `--lab-muted: #94A3B8`
- 按钮与图标实底保持 `#002FA7`；**暗底上的蓝色行内文字/链接**自动提亮为 `--lab-klein-text: #7C9BFF`；火花星保持 `#67E8F9`。

### 3. 语义评测功能色（仅限运行日志与指标裁判）
- 通过 `#0D9488`（暗底 `#2DD4BF`） ｜ 告警 `#D97706`（暗底 `#FBBF24`） ｜ 阻断 `#DC2626`（暗底 `#F87171`）

---

## 三、子项目单品图标 SVG 五步制图铁律

生成任何新子项目的 `icon.svg` / `logo.svg` 时，基于 [subproject-icon-template.svg](assets/subproject-icon-template.svg) 严格执行：
1. **纯色蓝章底座**：`viewBox="0 0 100 100"`，底层 `<rect width="100" height="100" rx="22" fill="#002FA7"/>`，**零渐变、零阴影、零外发光**。
2. **右上锁死冰青胎记星**：固定 `<circle cx="77" cy="23" r="6.5" fill="#67E8F9"/>`，圆心周围 `13` 单位半径内禁止其他图形侵入。
3. **中心极简粗线几何**：在 `[x: 18..74, y: 24..78]` 安全区内，用 `#FAFAF8` 粗线条（`stroke-width: 7.5 ~ 9`）表达该工具最核心的 1 个动作隐喻，部件总数 `≤ 3`。
4. **负空间防粘连**：交叉或断开处保留 `≥ 4` 单位净空，确保缩至 `24×24 px` IDE 侧边栏时清晰锐利。
5. **三色封顶**：图标内严禁出现 `#002FA7`、`#FAFAF8`、`#67E8F9` 以外的第四种颜色。

---

## 四、版式、字体与在线参考

- **字体栈**：标题正文 `'Inter', 'Noto Sans SC', 'PingFang SC', sans-serif`；编号/版本号/命令/表格数字强制使用 `'JetBrains Mono', 'SF Mono', monospace` 并开启 `font-variant-numeric: tabular-nums`。
- **圆角与框线**：以 `1px solid var(--lab-line)` 实线分割代替弥散大阴影；容器圆角克制在 `0px ~ 8px`。
- **官方仓库与在线手册**：
  - GitHub 仓库：`https://github.com/another-solution-lab/design-system`
  - 在线交互视觉手册：`https://another-solution-lab.github.io/design-system/`
  - GitHub README 标准模板：[github-readme-template.md](assets/github-readme-template.md)
