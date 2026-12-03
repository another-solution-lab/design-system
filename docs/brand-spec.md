# 另一种解 Lab（ANOTHER SOLUTION LAB）品牌调性与 UI 设计系统规范

> **版本编号**：Official Design System V1.0  
> **适用范围**：`another-solution-lab` 旗下全部开源仓库、Agent 插件与 Skills、CLI、Web/桌面实验工具、文档站点及社媒首发物料  
> **在线手册**：[https://another-solution-lab.github.io/design-system/](https://another-solution-lab.github.io/design-system/)

---

## 一、 品牌定位与美学母体（Brand Identity & Aesthetic）

### 1.1 实验室定位与开放边界
* **核心定位**：**「另一种解」独立开放工程实验室**——一个扁平、去职级化的极客共创空间，与任何闭源商业交付项目保持清晰边界。
* **存在哲学**：面对工作与工程中的低效重复，常规世界习惯靠堆叠人力填坑，或用浮华的概念玩具制造噪音。「另一种解 Lab」聚焦真实的工程与日常痛点，把灵感火花（Spark）锻造成可运行、可验真、可复用的开源工具与智能体系统——**不做概念玩具，把人还给灵感**。
* **创作者产权友好**：本组织公开项目的原创代码与设计归原作者及对应共创者所有，参与贡献无需签署 CLA。

### 1.2 美学母体：瑞士实验手稿 × 国际克莱因蓝（Swiss Lab Paper × Klein Blue）
* **设计基因**：融合 **瑞士国际主义网格（Swiss International Style）**、**精密仪器秩序感** 与 **伊夫·克莱因纯粹单色张力（`#002FA7`）**。
* **视觉态度**：坚决摒弃同质化的“深黑底 + 紫粉霓虹渐变 + 悬浮发光球”套路；默认采用通透耐读的 **Paper-First（实验暖白纸底 `#FAFAF8`）**，同时为 CLI、IDE 插件与深夜开发场景提供 1:1 语义映射的 **Dark Terminal Mode（极客暗黑 `#0B0F19`）**。

---

## 二、 品牌语言识别与署名规范（Verbal Identity & Attribution）

### 2.1 官方口号体系
* **中文主口号**：**世界不只有一种解法。**
* **英文主口号**：**`Beyond Default. Turn Sparks into Runnable Solutions.`**
* **核心信条副标**：**`不做概念玩具 · 把人还给灵感`**

### 2.2 官方命名与双锚点署名机制
* **中英主称**：`另一种解 Lab`（大标题可用 `另一种解 LAB`），中文与 `Lab` 间强制留 1 个半角空格；英文全称 `Another Solution Lab`。
* **精选编号 + 显式作者署名**：
  * **正式收录项目**：按入驻序列授号 `LAB-01`、`LAB-02`、`LAB-03`……（如 `LAB-01 · Ambition Prompts`）；
  * **轻量原型与随手实验**：统一标 **`LAB-EXP`**，不占用主序列号；
  * **创作者署名**：在顶栏、README 眉标与首发海报并列呈现个人/共创署名（例如 `ANOTHER SOLUTION LAB // LAB-01 · BY GARY`、`CO-BUILT BY GARY & ETHAN`、`BY HECTOR`）。
* **页脚固定声明**：
  > `An open engineering lab backed by 另一种解 (Another Solution) · Code IP belongs to respective creators.`

### 2.3 沟通语态准则（Tone of Voice）
* **DO（提倡）**：1 句话直指具体痛点 + 1 行可复制运行的安装命令 + 实测对比数据与已知边界说明。
* **DON'T（禁区）**：严禁“王炸、颠覆、史诗级、吊打、赋能、100% 零幻觉”等浮夸营销词与尴尬的角色扮演话术。

---

## 三、 色调系统与明暗双模规范（Color System）

### 3.1 强家族制服制与黄金面积配比
所有 Lab 子项目**默认 100% 统一穿同一套「实验暖白 + 碳黑网格 + 克莱因蓝 + 电光冰青」家族制服**，靠专属几何图标与 `LAB-XX` 编号建立单品辨识度。

> **Paper-First 黄金比例**：`75%` 实验暖白纸底 + `15%` 碳黑墨与 `1px` 秩序细线 + `8%` 国际克莱因蓝 + `≤2%` 电光冰青火花信标

### 3.2 亮色主模式（Paper-First Default）

| 角色 | 官方色名 | CSS Token | Hex | RGB | 标准用途与无障碍边界 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **主底板** | 实验暖白 `Lab Paper` | `--lab-paper` | `#FAFAF8` | `250, 250, 248` | 页面全局背景、海报底板 |
| **次级底** | 标本浅灰 `Specimen Grey` | `--lab-paper-2` | `#F0F0EE` | `240, 240, 238` | 表头底衬、参数筛选槽、指标卡片底 |
| **高光面** | 洁净纯白 `Pure Surface` | `--lab-surface` | `#FFFFFF` | `255, 255, 255` | Bento 项目卡片、表单面板 |
| **标题墨** | 碳墨纯黑 `Carbon Ink` | `--lab-ink` | `#0A0A0A` | `10, 10, 10` | 一级标题、关键数值、次按钮硬框（对比度 `19.1:1`） |
| **正文墨** | 石墨深灰 `Graphite Body` | `--lab-text` | `#252524` | `37, 37, 36` | 长文正文阅读 |
| **注释灰** | 刻度中灰 `Scale Muted` | `--lab-muted` | `#525252` | `82, 82, 82` | 副标、时间戳与辅助说明（`7.5:1` AAA） |
| **网格线** | 秩序细线灰 `Swiss Hairline` | `--lab-line` | `#D4D4D2` | `212, 212, 210` | 全局 `1px` 分割线与背景微网格（`36%` 不透明度） |
| **主品牌色** | 国际克莱因蓝 `Klein Blue` | `--lab-klein` | `#002FA7` | `0, 47, 167` | **灵魂主色**：图标方章底、主 CTA 按钮、选中框与编号 |
| **按压蓝** | 深海克莱因 `Deep Klein` | `--lab-klein-deep` | `#001D6B` | `0, 29, 107` | 主按钮 Hover / Active 态 |
| **浅蓝衬** | 克莱因雾蓝 `Klein Tint` | `--lab-klein-soft` | `#EBF0FC` | `235, 240, 252` | 标签胶囊底衬（边框 `#C7D6F7`） |
| **火花星** | 电光冰青 `Ice Cyan Spark` | `--lab-cyan` | `#67E8F9` | `103, 232, 249` | **严控 ≤2%**：仅用于 `#002FA7` 蓝底或 `#0B0F19` 暗底内的胎记星与光标 |
| **浅底映射** | 光学深青墨 `Optical Cyan` | `--lab-cyan-ink` | `#0369A1` | `3, 105, 161` | 浅色纸底替代冰青色的 WCAG AA 无障碍文字色（`5.9:1`） |

### 3.3 极客暗黑终端模式（`[data-theme="dark"]`）
* 背景 `--lab-paper: #0B0F19` ｜ 次级槽 `--lab-paper-2: #111827` ｜ 卡片 `--lab-surface: #161F33` ｜ 细线 `--lab-line: #1E293B`
* 标题 `--lab-ink: #F8FAFC` ｜ 正文 `--lab-text: #E2E8F0` ｜ 注释 `--lab-muted: #94A3B8`
* 实心按钮与图标方章底座保持正统 `#002FA7`；**暗底上的蓝色行内文字与链接**自动提亮为 `--lab-klein-text: #7C9BFF`（对比度 `>7.2:1`），冰青火花保持 `#67E8F9`。

### 3.4 语义功能色（仅限评测日志与状态反馈）
* **PASS / 在线**：松石青绿 `#0D9488`（暗底 `#2DD4BF`）
* **WARN / 阈值**：仪器琥珀 `#D97706`（暗底 `#FBBF24`）
* **ERR / 阻断**：校准赤红 `#DC2626`（暗底 `#F87171`）

---

## 四、 标志与子项目家族图标铁律（Logo & Iconography）

### 4.1 母标「斜轨双星（Tilted Gravity Orbit · Lab Klein Edition）」
* **`-30°` 单半椭圆承托弧（`#FAFAF8`）**：象征工程化自治运转轨道；
* **偏心核心质量球（`#FAFAF8`）**：象征真实问题与可验证工程底座；
* **右上电光冰青信标星（`#67E8F9`）**：象征人类破局灵感火花（Spark）。

### 4.2 子项目单品图标 5 条生成铁律（基于 `assets/icons/subproject-icon-template.svg`）
1. **统一蓝章底座**：`viewBox="0 0 100 100"`，底层 `<rect width="100" height="100" rx="22" fill="#002FA7"/>`，零渐变、零阴影、零外发光。
2. **锁定家族胎记星**：右上固定 `<circle cx="77" cy="23" r="6.5" fill="#67E8F9"/>`，圆心周围 `13` 单位半径禁区禁止主图形侵入。
3. **中心粗线几何隐喻**：主符号落在 `[x: 18..74, y: 24..78]`，用 `#FAFAF8` 粗线条（线宽 `7.5~9`）表达该工具单一核心动作，部件总数 `≤ 3`。
4. **负空间防粘连**：交叉或断开处保留 `≥ 4` 单位净空，缩至 `24×24 px` 侧边栏与 `16×16 px` Favicon 依然锐利清晰。
5. **三色封顶**：图标内部严禁出现 `#002FA7`、`#FAFAF8`、`#67E8F9` 以外的第四色。

---

## 五、 排版、瑞士网格与 UI 工程接入（Typography & UI Kit）

* **字体栈**：
  * 标题正文：`'Inter', 'Noto Sans SC', 'PingFang SC', 'Hiragino Sans GB', system-ui, sans-serif`
  * 编号/命令/数值：`'JetBrains Mono', 'SF Mono', ui-monospace, 'Menlo', monospace`，强制启用 `font-variant-numeric: tabular-nums`。
* **框线与圆角**：以 `1px solid var(--lab-line)` 实线分割替代弥散阴影；大容器与按钮克制使用 `4px ~ 8px` 微圆角。
* **多技术栈直连文件**：
  * 原生 CSS：`tokens/lab-tokens.css`
  * Tailwind CSS v4：`tokens/tailwind-theme.css`
  * 跨端 JSON Token：`tokens/tokens.json`
  * 单页 Web 工具参考样板：`examples/web-tool-starter.html`
  * AI Agent 自动遵循技能：`skills/another-solution-lab-brand/SKILL.md` 与根目录 `AGENTS.md`
