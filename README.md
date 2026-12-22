# 🌸 Gemini 星星猫娘 · Antigravity 界面内嵌桌宠插件

> 专为 **Google Antigravity** 量身打造的高帧率、高互动、具备真实任务与额度感知的界面内嵌桌宠挂件！  
> 拥有 10 款 60fps 细腻动作、双缓冲 0 黑屏/0 重影切帧引擎、原生 React Fiber 额度看板、后台多任务切入感知与 QQ 弹弹果冻拖拽物理。

---

## ✨ 核心特性

- 🐾 **真正界面内嵌 (In-App Overlay)**：
  - 像 IDE 原生组件一样常驻在 Antigravity 窗口右下角，随窗口自适应贴合，不遮挡桌面其他窗口；
  - 具备 **QQ 弹弹果冻拖拽** 与 **视口防出界碰撞**，支持鼠标滚轮在 40% ~ 250% 范围内无级平滑缩放并记忆保存。
- 🎬 **10 款原版 60fps 透明 WebM 细腻动作**：
  - **5 大核心姿态**：
    - 🌸 **待机 (idle)**：自然呼吸与灵动眨眼；
    - 💻 **敲码 (coding)**：全息键盘双爪交替敲击、字符飞溅与桌面微震；
    - 💭 **思考 (thinking)**：托腮沉思构思方案；
    - 🎉 **庆祝 (celebrate)**：全身欢跃跳起、庆祝大功告成；
    - ⚠️ **预警 (warning)**：满头冷汗抱头警示，引导输入 `/compact` 压缩上下文。
  - **5 大待机随机彩蛋**（待机空闲时每隔 15~30 秒自动随机播放，或通过右键菜单直接体验）：
    - 👋 **挥手 (wave)**：热情打招呼；
    - ⭐ **崇拜 (starry)**：眼里满是小星星；
    - ✨ **开心 (cheerful)**：开怀笑逐颜开；
    - 😳 **害羞 (shy)**：脸红躲避视线；
    - ❓ **困惑 (confused)**：歪头猫猫挠头。
- ⚡ **双缓冲内存无缝切换引擎 (Zero Glitch Engine)**：
  - 本地透明 WebM 视频在首次挂载时自动预加载至内存 Blob URL 缓存池；
  - 双视频图层原子级单帧交替缓冲，首帧解码仅需 **1~3ms**，**彻底消灭黑屏闪烁与双角色重影**！
- 📊 **原生 React Fiber 全模型额度与用量分析中心**：
  - 自动识别当前会话模型（Gemini 3.8 Flash / Gemini 4 Hydrogen / Gemini 4 Argon / Claude & GPT），实时展示 5 小时与周配额及重置倒计时，并支持 HUD 顶部一键切换/总览全部模型额度池；
  - 支持按当前所在对话框路由精确切换上下文占用、实时显示 **本对话累计 Token 总量** 与真实 `tok/s` 生成速率；
  - 内置 **用量统计弹窗（活动概览热力图 + 按模型用量详情）**，本地自动归档每日、每周、每月各模型输入/缓存/输出明细。
- 🚀 **后台任务感知与一键穿梭**：
  - 自动感知后台所有正在运行的 Agent 任务；
  - 右键呼出菜单可直接查看任务进度，点击任意任务卡片**一键跳转切入该任务对话**！
- 🔄 **自动检测新版本与一键配置更新**：
  - 启动时自动静默对比 GitHub 仓库最新 Release 与 Commit，有新功能发布时猫娘自动冒泡提示；
  - 右键菜单提供专属「🚀 版本状态」卡片与「🔄 检查更新」，点击「⚡ 立即一键配置更新」全自动增量拉取最新代码并热重载生效，零命令门槛！
- 💬 **50+ 句傲娇精选台词与点击互动**：
  - 轻触或连戳猫娘触发果冻回弹动效与傲娇趣味台词。

---

## ⚡ 一句话极速安装 (推荐)

在您电脑上的 **Google Antigravity** 任意对话窗口中，直接对 Agent 发送下面这一句话：

```text
帮我安装这个 Antigravity 插件：https://github.com/Deborah3243565/antigravity-catgirl-pet
```

> **为什么能一句话安装？**  
> Antigravity 的 AI Agent 会自动执行 `git clone` 将本仓库克隆到全局插件目录 `~/.gemini/config/plugins/antigravity-catgirl-pet`。克隆完成后，Antigravity 会自动识别 `plugin.json`、`hooks.json` 与 `skills`，开箱即用！

---

## 🛠️ 手动安装 (Terminal)

如果您更喜欢通过终端命令行手动安装：

### 1. 克隆至 Antigravity 全局插件目录

**Windows (PowerShell)**：
```powershell
git clone https://github.com/Deborah3243565/antigravity-catgirl-pet.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-catgirl-pet"
```

**macOS / Linux**：
```bash
git clone https://github.com/Deborah3243565/antigravity-catgirl-pet.git ~/.gemini/config/plugins/antigravity-catgirl-pet
```

### 2. 生效与运行

1. 打开或重启 **Antigravity**；
2. 当会话开启时，`hooks.json` 会通过 `SessionStart` 生命周期钩子自动挂载桌宠；
3. 如需在当前界面立即挂载，可在终端运行：
   ```bash
   node "$env:USERPROFILE\.gemini\config\plugins\antigravity-catgirl-pet\scripts\inject_pet.js"
   ```

---

## 🔧 新版 Antigravity 适配（更新后桌宠不显示一键修复）

> **为什么新版 / 自动更新后桌宠不显示？**  
> 新版 Antigravity 默认不再自动开启 CDP 调试端口（且自动更新重启时会以 `--updated` 拉起，不会携带调试参数），导致 `DevToolsActivePort` 文件缺失、注入脚本无法连接界面。

任选以下**任意一种方式**即可 10 秒恢复：

### 方式 A：双击一键修复脚本（Windows 推荐）
1. 打开插件目录（`~/.gemini/config/plugins/antigravity-catgirl-pet/`）或本仓库根目录；
2. 双击运行 **`fix_cdp.bat`**（会自动为桌面、开始菜单、任务栏的 `Antigravity` 快捷方式补全 `--remote-debugging-port=0`）；
3. **完全退出** Antigravity 后从快捷方式重新打开即可。

### 方式 B：让 Antigravity AI 一句话帮你修
直接在 Antigravity 对话框发送：
```text
帮我检查桌面和开始菜单的 Antigravity 快捷方式，自动添加 --remote-debugging-port=0 启动参数以适配星星猫娘桌宠
```

### 方式 C：手动添加启动参数（跨平台）
- **Windows**：右键 Antigravity 快捷方式 →「属性」→ 在「目标(T)」末尾空格后追加 `--remote-debugging-port=0`，完全退出后从快捷方式重启。
- **macOS**：终端执行：
  ```bash
  open -a Antigravity --args --remote-debugging-port=0
  ```
- **Linux**：启动命令末尾加上 `--remote-debugging-port=0`。

---

## 🎮 操作指南

| 交互方式 | 触发效果 |
| :--- | :--- |
| **鼠标左键拖拽** | 1:1 精确跟踪光标，带视口边界防飞出碰撞保护与释放果冻回弹 |
| **鼠标滚轮** | 40% ~ 250% 自由无级缩放大小，并自动记忆保存配置 |
| **鼠标左键单击** | 触发猫娘眨眼跳跃并弹出傲娇对话气泡 |
| **双击角色 / 点击肚皮胶囊** | 展开 / 收起高科技 Token 消耗与官方额度 HUD 看板 |
| **鼠标右键点击** | 呼出紧凑控制面板（智能侧边弹出避让，绝不遮挡桌宠立绘全图）：<br>• 查看后台运行任务并一键跳转会话<br>• 核心动作姿态即时切换<br>• 5 大待机彩蛋直接试看体验<br>• 缩放比例滑块与预设档位（70%、100%、130%、160%）<br>• 🚀 GitHub 远程版本自动检测与一键配置更新<br>• 置顶开关、一键归位右下角 |

---

## 📁 项目目录结构

```text
antigravity-catgirl-pet/
├── assets/                  # 静态切片、插件图标与 18 款 60fps WebM 动作视频
│   ├── gemini/              # 原版透明 60fps WebM 动作资源库
│   │   ├── idle/            # 待机视频 motion.webm
│   │   ├── jump/            # 庆祝跳跃 motion.webm
│   │   ├── reviewing/       # 思考 motion.webm
│   │   ├── emotion-frightened/ # 预警流汗 motion.webm
│   │   ├── wave/            # 挥手彩蛋 motion.webm
│   │   └── ...              # 崇拜、开心、害羞、困惑等全部动作
│   └── logo.png             # 插件高清展示图标
├── scripts/
│   ├── inject_pet.js        # 核心挂载器：双缓冲切帧引擎、拖拽物理、HUD看板、智能避让菜单与CDP注入
│   ├── notify.py            # 状态通知脚本：供 Hook 或 CLI 调用触发姿态切换
│   └── update_pet.js        # 自动更新引擎：GitHub 远程 Release/Commit 检测与一键全自动升级
├── sidecars/
│   └── pet-widget/          # 辅助侧边栏与本地本地资产轻量服务
│       ├── index.html       # 独立侧边栏 Web 界面
│       ├── server.py        # 资产静态服务、任务感知、配置持久化与更新 API
│       └── sidecar.json     # Sidecar 配置文件
├── skills/
│   └── catgirl-pet/         # Antigravity 官方技能包定义
│       └── SKILL.md         # 技能说明与操作指导
├── hooks.json               # 会话生命周期联动钩子配置
├── plugin.json              # Antigravity 插件清单配置
└── README.md                # 项目文档
```

---

## 🔖 版本更新记录 (Changelog)

### v1.2.9 (Current)
- 📊 **直连官方 `Context Window` 与全模型分层展示**：新增 `readHostContextWindowFromFiber` 直接读取 Antigravity 官方 `[data-testid="context-usage-indicator"]` 指示器实时数据（覆盖 `Gemini Neon / Helium / Hydrogen / Carbon`、`Orchestrator`、`Claude 5.5`、`Nano Banana 3` 等全部模型）；悬浮 HUD 升级为双段进度条与「指令与工具 / 对话内容 / 剩余可用」明细，底部胶囊 Tooltip 同步显示分项数值，并兼容 `/compact` 后待同步状态防二次误触发；
- ⚡ **单次请求与极小数据量生成速率修复**：[server.py](sidecars/pet-widget/server.py) 新增 `_load_conv_tps` 直接从对话 SQLite `steps.metadata` protobuf 读取精准起止耗时与 `output_tokens`（仅 1 次请求也可显示真实 `tok/s`），兜底时间戳估算同步修复，并修复前端无速率时误拼 `-- tok/s` 的问题；
- 🧹 **新版模型名识别与后缀清洗**：放宽 `server.py` 的 `_MODEL_TAIL_RE` 以兼容去掉版本号的新模型名，补充 `Helium`（`512K`）/ `Nano Banana`（`128K`）识别，并清洗宿主按钮 `aria-label` 中新增的 `. Applies to /btw and messages sent after this turn` 冗余提示。

### v1.2.8
- 🛡️ **周额度耗尽与 5h 额度联动修复**：在 [`fetchAllHostQuotasFromFiber`](scripts/inject_pet.js) 中识别 Antigravity 官方 `bucket.disabled` 与同组 `weekly <= 0%` 状态，当周额度耗尽时同步将 `5h` 额度标记为受限，避免全模型额度弹窗、悬浮 HUD 及底部胶囊误显示绿色 `100%`（改为红色 `0% (受周额度限制)` / `周 0%` / `周额度耗尽`）；
- 🎨 **全模型额度弹窗浅色主题适配**：将 `renderQuotasTab` 中写死的深色字色（`#e2e8f0` / `#94a3b8`）与进度环轨道色改为主题 CSS 变量（`var(--cg-text)` / `var(--cg-text-muted)` / `var(--cg-track-bg)`），修复浅色主题下配额标签几乎不可读的问题。

### v1.2.7
- 📏 **按模型动态适配 512K 上下文上限**：依据 Antigravity 运行时模型检查点配额，新增 [`_get_model_context_limit`](sidecars/pet-widget/server.py) 与 `resolveModelContextLimit`，为 **Gemini 4 全系**（`Hydrogen` / `Neon` / `Argon` / `Carbon` / `Orchestrator`）自动匹配 **`512K tok`（`512,000`）** 上下文上限与百分比计算，其余模型按各自上限（`256K` / `128K` / `80K` / `64K`）自适应；
- ⚡ **切换模型即时重算与限额展示**：前端将输入框实时选中的模型传入 `/api/stats?model=...`，悬浮 HUD 与底部胶囊 Tooltip 动态显示 `当前用量 / 模型上限`（如 `153.7K / 512K tok`），切换模型后无需等待下一轮回复即可即时刷新百分比与自动压缩基准。

### v1.2.6
- 🗜️ **自动 `/compact` 精准触发与 Lexical 编辑器适配**：改用 `editor.dispatchCommand`（`CONTROLLED_TEXT_INSERTION_COMMAND` / `SELECT_ALL_COMMAND` / `REMOVE_TEXT_COMMAND` / `KEY_ENTER_COMMAND`）原生驱动 Antigravity 的 Lexical 输入框，并修正斜杠命令弹窗 `firstElementChild` 点击与提交逻辑（避免 `mousedown` 触发失焦关闭菜单），确保 `/compact` 稳定选中并发送；
- 🔁 **压缩完成感知、热重载隔离与任务自动续接修复**：将全局中止标志重构为单次挂载独立的 `AbortController` 信号（修复热重载后自动压缩被旧清理函数永久阻断的问题），并改为基于当前对话 `Cancel` 按钮状态判断 `/compact` 执行完成、按会话隔离冷却计时，不受其他会话或后台终端任务干扰；
- 📊 **`CHECKPOINT` 后即时上下文刷新**：修复 [server.py](sidecars/pet-widget/server.py) 仅解析 `PLANNER_RESPONSE` 导致 `/compact` 完成后上下文占用率与 Token 数滞留高位的 Bug，识别 `CHECKPOINT`（`status: "DONE"`）并即时刷新压缩后的上下文水位，防止误判与重复压缩。

### v1.2.5
- 🔄 **后台静默自动更新**：新增「自动更新（后台静默）」开关（默认开启，支持右键菜单切换并持久化保存），启动 `4.5s` 后及每 30 分钟自动检测 GitHub 新版本并静默拉取配置与热重载；同步修复菜单初始版本号硬编码问题，改为动态读取 `plugin.json`。
- 🗜️ **自动 `/compact` 压缩与任务自动续接**：新增「自动压缩 ≥ [80] %」开关与行内自定义阈值输入框（范围 `50%`–`95%`，默认 `80%`、默认开启），支持在 Agent 运行期间安全触发 `/compact` 压缩（不覆盖未发送输入、带 `180s` 冷却防抖），并在压缩完成后自动发送「继续刚才未完成的任务」恢复执行。

### v1.2.4
- 💬 **防气泡闪烁与状态清理优化**：修复 Agent 运行期间切换模型提示气泡反复闪烁的问题（增加 `4s` 冷却防抖与模型名回退保持），并在重注入及销毁清理时无条件断开 `MutationObserver` 防止旧监听残留。
- 🔄 **检查更新绕过 CDN 缓存与版本对比增强**：检查更新时先获取最新 Commit SHA 再精准拉取 `plugin.json`，结合 Release/Tag 最高语义版本比对以彻底解决旧版本号误报问题，并在更新卡片展示新提交标签。

### v1.2.3
- 🎨 **全组件跟随 Antigravity 主题配色**：自动读取宿主 `--color-background`、`--color-sidebar`、`--card` 与文字色，胶囊、悬浮仪表盘、右键菜单、对话气泡及统计弹窗实时跟随 Antigravity 深色/浅色等主题切换，不再固定死色；
- 📐 **底部胶囊排版与模型名称清洗**：加宽底部状态胶囊至 `136px` 并修复模型标签省略号布局，避免 `tok` 溢出与模型名左右截断，同时自动剔除运行态 `Model: ... cannot be changed` 冗余提示与 `Medium/Low/Minimal` 后缀。

### v1.2.2
- 🔄 **官方实时额度强刷同步**：修复 `retrieveUserQuotaSummary` `forceRefresh` 传参错误导致的额度缓存滞后问题，展开面板、打开弹窗及后台每 20 秒自动与官方服务端强刷对齐；
- 🎯 **当前模型与配额池精准识别**：隔离桌宠自身 HUD DOM，补全 `Gemini 4 Neon`、`Carbon`、`Orchestrator` 等新型号识别，解决使用 Gemini 模型时误切至 `Claude and GPT models` 配额池的问题；
- 📊 **用量统计弹窗防卡死**：为本地 `/api/analytics` 与宿主配额拉取增加超时兜底与渐进式独立渲染，彻底解决弹窗一直卡在「正在读取本地对话统计与实时额度...」的问题；
- 🛠️ **新版 Antigravity 一键适配（含 `c68be7a`）**：新增 `fix_cdp.bat` 与 `scripts/fix_cdp.ps1` 自动补全快捷方式 `--remote-debugging-port=0`，并优化缺端口时的错误引导提示。

### v1.2.1
- 🎨 **界面克制精修（Unslop 优化）**：统一中性色阶、阴影层级与排版呼吸感，收敛多余高饱和装饰，点击反馈改为克制微压效果（无弹跳干扰）；
- ⚡ **真 60fps 高清精灵图渲染引擎**：基于 `WebCodecs + WebGL2 + Worker + IndexedDB` 离线烘焙与缓存，彻底消除双 VP9 软解卡顿，并按桌宠缩放倍率动态匹配物理像素保持高清锐利，修复切动作黑屏与静态图重叠；
- 🧭 **四角视口自适应与面板互斥**：Token 仪表盘支持四角智能避让展开不被窗口边界裁切，打开仪表盘与右键菜单保持严格互斥不重叠；
- 🌐 **内置浏览器防重复挂载**：仅注入 Antigravity 主工作区窗口，排除内置浏览器打开的外部网页避免出现双桌宠；
- ⏱️ **生成速率统计去尖峰优化**：过滤 `dt < 2s` 整秒取整与异常瞬时尖峰，改用中位数估算真实稳健的 `tok/s`。

### v1.2.0
- ⌨️ **全息敲码动作与指尖键帽联动**：为敲码态构建 3D 透视全息悬浮键盘与高亮按键反馈，伴随代码粒子流，敲击手感更自然；
- 🖥️ **高倍缩放 HUD 适配**：为仪表盘加入反缩放补偿，在 130%+ 桌宠缩放比例下 HUD 依然保持紧凑清晰不膨胀；
- 🎯 **分对话上下文精准切换 & 真实指标审计**：依据当前对话路由（`/c/<id>`）独立隔离上下文水位，修复跨天增量统计与真实 `tok/s` 生成速率；
- 🧮 **本对话累计 Token 总量**：HUD「📊 Token 消耗」面板与悬停胶囊新增当前对话框从开始至今的完整累计 Token 总量与请求次数显示；
- 📈 **全新用量统计与全模型额度中心**：HUD 内置「📈 用量详情 & 全额度」入口与顶部快速额度池切换条，支持 **活动热力图（日/周）**、**按模型用量柱状图与明细表**，以及 **全部模型额度一屏总览**。

### v1.1.0
- 🌟 **持久缩放与配置记忆**：支持多路径磁盘持久化，重新打开 Antigravity 始终精准还原所设大小（默认推荐 130% 放大比例）；
- 🚀 **GitHub 自动更新与一键配置**：启动静默检查远程新版本与提交，右键菜单支持一键拉取最新代码并热重载生效，零命令行门槛；
- 📐 **控制菜单紧凑化与智能侧边弹出避让**：右键面板采用高科技紧凑排版，自动弹出在桌宠侧边（左/右侧保留 12px 呼吸间隙），**绝不遮挡桌宠立绘全图**，图片细节与面板选项清晰可见。

### v1.0.0
- 🎉 首次正式开源发布：支持 10 款 60fps 透明 WebM 细腻动作、双缓冲无黑屏切帧引擎、原生配额看板与 QQ 弹弹果冻拖拽物理。

---

## 📋 环境要求

- **操作系统**：Windows 10/11、macOS 或 Linux
- **Antigravity**：已安装并运行 Google Antigravity
- **运行环境**：
  - Node.js 18+（用于 CDP 注入）
  - Python 3.8+（自带标准库即可，无需额外 pip 安装）

---

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 开源。欢迎提交 Issue 与 Pull Request！
