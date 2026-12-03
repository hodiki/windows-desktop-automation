---
name: windows-desktop-automation
description: 在 Windows 上自动操作桌面、原生应用、Electron 或有头浏览器时使用：探测并按需安装所需工具，按场景选择路线，验收结果，并串行回退。默认走中完整性路线；需要工具进程 Job 之外的中完整性常驻会话时，使用 elevated-desktop-helper 的中完整性启动器。仅当目标窗口本身是高完整性或管理员时，才使用其提权启动器。不要用提权启动器去打普通窗口。
---

# windows-desktop-automation

**当前版本：1.3.0**（2026-12-03, Asia/Shanghai）

这是一份**路由与验收** skill，用来在 Windows 上完成桌面或有头浏览器自动化。它不替代下列工具的完整手册；细节、脚本参数和部署步骤请打开对应文档。

| 组件 | 角色 | 来源 |
|---|---|---|
| [agent-browser](https://github.com/vercel-labs/agent-browser) | 纯网页自动化（首选最快路径） | vercel-labs，按需安装 |
| [agent-desktop](https://github.com/vercel-labs/agent-desktop) | 原生窗口；文本写入优先 `set-value` | vercel-labs，按需安装 |
| [desktop-gui-automation](https://github.com/hodiki/desktop-gui-automation) 2.1.0 | 三层操作：CDP / UIA / 视觉+注入 | 本机 skill 或 GitHub |
| [windows-mcp-setup](https://github.com/hodiki/windows-mcp-setup) 1.1.0 | **只负责** Windows-MCP 的安装、权限、接线、验证、回滚 | 本机 skill 或 GitHub |
| [elevated-desktop-helper](https://github.com/hodiki/elevated-desktop-helper) 1.1.0 | 同一仓库的两个启动器：中完整性启动器用于 Job 外常驻会话、前台锁、不得提权的普通窗口（会话稳定性，不是新的权限能力）；提权启动器仅当目标窗口本身是高完整性或管理员时使用。不要用提权启动器去打普通中完整性窗口 | 本机 skill 或 GitHub |

`windows-mcp-setup` **不是**运行时备选方案。桌面已经装好并接通 Windows-MCP 之后，运行时用的是它的 HTTP 工具（窗口清单、快照、缩放等），而不是再走一遍 setup skill。

`elevated-desktop-helper` 的两个启动器都由用户自行安装并双击启动；本 skill 不会在后台自动调用它们，工具也不得 `Start-Process` 拉起它们。同一时刻只运行其中一个启动器。

---

## 1. 硬性规则

1. **同一时刻只允许一个桌面控制器**操作这台电脑。切换前，先停掉或交出上一个（不要并行跑 agent-desktop、Windows-MCP、注入脚本、第二个 CDP 会话，或同时运行 `elevated-desktop-helper` 的两个启动器）。
2. **工具或脚本返回成功，不等于界面已经改掉。** `Click` / `Type` / `Shortcut` / headed `type` / `typed N chars` / `clicked` / `pasted` 都只说明事件已发出。必须以截图、控件值或 DOM 值为准。
3. **`diag_inject.py` 的 `INJECTION_OK` 只证明鼠标光标能被移动**，不能证明键盘 `type` / `paste` 会写进目标。自检通过后仍可能只落下部分字符，或中文完全没进去。
4. **验收失败后换方法，不要用同一注入手段空转重试。**
5. **按需安装只补当前任务缺的那一块**，不要一次装齐所有工具。本地已有的路径优先于从 GitHub 再克隆一份。
6. **首次特权安装要先告知再执行**：安装或升级 Node、授予辅助功能 / 辅助使用权限、注册计划任务、重启正在使用的个人应用以打开调试端口。不要静默做这些事。
7. **不要给用户没要求的宿主写 `mcp.json`。** 尤其不要擅自改 `~/.cursor/mcp.json`。未要求接线时，用 `windows-mcp-setup` 里的 `assets/mcp-call.js` 直接调用 `http://127.0.0.1:8000/mcp`（无尾斜杠）。
8. **不要编辑用户已有文档。** Win11 记事本直接启动常会恢复旧标签；需要试验窗口时，用「文件 → 新建窗口」。
9. **按窗口标题切换前先核对完整标题。** 模糊匹配到多个窗口时必须拒绝选择，不得点进用户原来的窗口。
10. **给已经在运行的个人 Electron 或浏览器配置文件加调试端口，必须先得到明确同意并准备好重启。** 默认只用带独立 `--user-data-dir` 的一次性 Chrome / Edge。
11. 使用 `paste` 后必须恢复剪贴板。环境配置和安装试错不要算进操作耗时。
12. **完整性路由（默认走中完整性，不要从工具进程拉起助手）：**
    1. 默认使用中完整性路线：现有的本 skill / `desktop-gui-automation` 路径；需要在工具进程 Job Object 之外保持常驻会话、锁定前台，或目标明确不能提权时，再由用户启动 `elevated-desktop-helper` 的中完整性启动器（`MediumDesktopHelper.exe`）。
    2. 仅当目标窗口本身是高完整性或管理员时，才使用提权启动器（`ElevatedDesktopHelper.exe`）。不要用普通 UIA、中完整性发送输入或注入去驱动这些窗口（UIPI 会丢弃输入）。由用户双击启动并批准一次 UAC，工具只通过 `send.ps1 -Target elevated` 发送白名单指令。助手不在就停手，不要从工具进程提权。
    3. 不要用提权启动器去操作普通中完整性窗口。带反作弊或安全策略的软件，可能拦截来自高完整性来源的全部合成输入，反而导致自动化失效。
    4. 若软件不分来源完整性、一概拦截合成输入，两个启动器都无效。这不是权限问题，不要靠更换完整性级别来绕过。
    5. 中完整性启动器补的是会话稳定性，不是新的权限能力。它仍然无法驱动高完整性 / 管理员窗口（UIPI）。

**控制器交接核验（规则 1 的落地）：** 切换控制器前逐项确认，全部完成才算"已交出"：

1. 关闭 agent-browser 会话（`agent-browser --session <name> close`），不要再留常驻 daemon。
2. 关闭一次性 CDP 浏览器（启动它的长驻 shell 也要停掉，否则子进程会被重新拉起）。
3. 停掉注入脚本、后台任务与等待中的 shell。若正在使用某一启动器，先按 `elevated-desktop-helper` 发送对应的 `stop`（`-Target elevated` 或 `-Target medium`）或请用户关闭助手窗口，再启动另一个。
4. 用 `list-windows` / 窗口标题确认没有残留的测试窗口；若有用户原有窗口，不要动它。
5. 再启动下一个控制器，并重新做一次只读探测。

---

## 2. 探测（先本地，再决定是否安装）

在 Windows 上按当前任务需要探测，缺什么再装什么。

**先核对版本。** 本 skill 的路由依赖 `cdp.py fill`、`uia.py value/set-value`、`mcp-call.js` 等具体命令；版本不一致时先警告用户，不要照抄本文命令：

- `agent-browser --version`（本机参考：0.45.0）
- `agent-desktop version`（CLI envelope 内 `data.version` 为底层版本；本机参考：CLI 2.6 / 底层 1.3.1）
- `desktop-gui-automation/SKILL.md` frontmatter 的 `version:`（本机参考：2.1.0）
- `windows-mcp-setup/SKILL.md` 标注的版本（本机参考：1.1.0）
- `elevated-desktop-helper/SKILL.md` 标注的版本（参考：1.1.0）

**agent-desktop**

- 命令：`agent-desktop`（常见路径：`%AppData%\npm\agent-desktop.ps1`）
- 能跑通版本或帮助即视为已安装。还要确认辅助功能权限是否已授予；未授予时先告知用户，再请其在系统设置里打开。

**agent-browser**

- 命令：`agent-browser`。先看当前 PATH，再看 npm 全局路径（`%AppData%\npm\`），以及宿主自带的 Node 目录（常见：`%USERPROFILE%\.workbuddy\binaries\node\versions\*\agent-browser`）。本机参考 0.45.0 即位于 WorkBuddy 自带 Node，不一定在 npm 全局。
- 只在任务是网页自动化时探测和安装。不要因为 PATH 里暂时没有命令，就直接再装一份。

**desktop-gui-automation**

- 常见 skill 根目录：`%USERPROFILE%\.workbuddy\skills\desktop-gui-automation`
- 也检查其他已配置的 skills 目录里是否已有同名文件夹（含 `SKILL.md` 与 `scripts/`）
- 首次使用该目录时运行 `python scripts/setup_env.py`，记下输出的 `PYEXE=`，之后一律用该解释器调用 `scripts/`
- 需要注入层时，先跑 `diag_inject.py`；它只测鼠标，并且自检后应把光标移回原处

**Windows-MCP（运行时）与 windows-mcp-setup（部署）**

- 运行时探测：`http://127.0.0.1:8000/mcp` 是否可列出工具（不要请求 `/mcp/`，带尾斜杠会 307）
- 计划任务名一般为 `windows-mcp-server`
- 部署配方在 `windows-mcp-setup`；常见路径：`%USERPROFILE%\.workbuddy\skills\windows-mcp-setup`
- 官方文档有三处不准，以 `windows-mcp-setup` 的 SKILL.md 为准：端点是 `/mcp`；工具名是 `PowerShell` / `App` 等约 20 个，没有 `Launch-Tool`；`config.toml` 的 `[tools]` 只有 `exclude`

**elevated-desktop-helper（按需，用户启动；1.1.0 含两个启动器）**

- 不要把「助手未在运行」当成要安装或由工具拉起的信号。先读 `elevated-desktop-helper`，再请用户双击对应启动器。
- 提权：`%LOCALAPPDATA%\elevated-desktop-helper\status.json`，`product` 应为 `elevated-desktop-helper`，`integrity` 为 `High`，`isAdmin` 为真。启动器是 `ElevatedDesktopHelper.exe`，需要用户批准一次 UAC。发送指令用 `send.ps1 -Target elevated`。
- 中完整性：`%LOCALAPPDATA%\elevated-desktop-helper\medium\status.json`，`product` 应为 `elevated-desktop-helper-medium`，`integrity` 为 `Medium`，`isAdmin` 为假。启动器是 `MediumDesktopHelper.exe`，一般无 UAC。发送指令用 `send.ps1 -Target medium`。
- 读取 `status.json` 时若偶发找不到文件，应短暂重试。`send.ps1` 默认 `-Target auto`，但两个启动器都就绪时应视为错误。助手不在或未就绪就停手。

探测结果记下来：已安装 / 未安装 / 已安装但当前任务不需要。不要因为「以后可能用到」而预装。

---

## 3. 按需安装

只安装当前任务的首选路线（以及你已经决定要准备的第一条回退）所缺的组件。

**agent-desktop / agent-browser（来自 vercel-labs）**

- 需要 Node.js 时，先告知再安装。npm 11 可能跳过生命周期脚本，安装 agent-desktop 时使用：`npm install -g --allow-scripts=agent-desktop agent-desktop`
- 安装后检查辅助功能权限；headed 操作在无权限或 headless 策略下会被拒绝
- 仓库：[agent-desktop](https://github.com/vercel-labs/agent-desktop)、[agent-browser](https://github.com/vercel-labs/agent-browser)

**desktop-gui-automation 2.1.0**

```powershell
git clone https://github.com/hodiki/desktop-gui-automation.git
# 可放到 %USERPROFILE%\.workbuddy\skills\desktop-gui-automation
python scripts/setup_env.py
```

完整用法见该仓库 `SKILL.md`。不要把坐标写死的个人脚本放进这个目录的公开副本。

**windows-mcp-setup 1.1.0**

```powershell
git clone https://github.com/hodiki/windows-mcp-setup.git
# 可放到 %USERPROFILE%\.workbuddy\skills\windows-mcp-setup
```

然后**完整执行** `windows-mcp-setup` 的 SKILL.md（官方安装器装 `uv`、冒烟、注册计划任务、把策略写进 `%USERPROFILE%\.windows-mcp\config.toml`、只给明确要求的宿主接线、做三步验证）。注册计划任务前先告知。

**elevated-desktop-helper 1.1.0**

安装到用户目录下的固定路径，例如 `%USERPROFILE%\elevated-desktop-helper`，由用户按目标双击对应启动器。完整步骤见该 skill。仓库：https://github.com/hodiki/elevated-desktop-helper 。不要从工具进程里启动任一启动器，也不要做成登录静默自启。

---

## 4. 场景路由

先判断任务类型，再选首选路线。下表中的快慢结论来自 2026-12-01 的对照实验（纯网页 T1–T4 中位数：agent-browser 快于 desktop-gui-automation + Windows-MCP，再快于 agent-desktop；后者的无障碍快照可大到数万字符，不要为简单网页任务先拉全树）。

| 任务 | 首选 | 不要一上来就用 |
|---|---|---|
| 纯网页、无真实登录 / 2FA、一次性会话 | **agent-browser** | agent-desktop 全量快照；视觉注入 |
| 真实登录、2FA、要沿用有头个人资料、Electron、受控（React 等）输入框 | **desktop-gui-automation 的 CDP**：独立 `--user-data-dir` + 调试端口；写入用 `cdp.py fill`（派发 `beforeinput` + `input` + `change`）。`launch --url` 必须在端口就绪后真正打开目标页 | 只调 Windows-MCP 的 `Type`；只相信 headed `type` 的成功返回 |
| 原生 Win32 文本写入（记事本等支持 ValuePattern 的控件） | **agent-desktop `set-value`**，再读回控件值 | headed `type` 可能报成功而字段仍是空的 |
| 窗口清单、界面快照、缩放、枚举 | **已部署的 Windows-MCP 工具** | 把 `windows-mcp-setup` 当操作手册再走一遍；用 `Type`/`Click` 当写入手段 |
| 游戏、自绘、没有可用控件树或 DOM | **desktop-gui-automation 视觉 + `gtool.py`**，且仅当本次任务已得到 `INJECTION_OK` | 跳过自检；把 `INJECTION_OK` 当成键盘可用 |
| 普通中完整性窗口，且需要工具 Job 之外的常驻会话 / 前台锁 | **elevated-desktop-helper 的中完整性启动器**（由用户先启动 `MediumDesktopHelper.exe`，一般无 UAC；`send.ps1 -Target medium`） | 用提权启动器去打这些窗口；从工具进程里拉起助手 |
| 目标是高完整性或管理员窗口 | **elevated-desktop-helper 的提权启动器**（由用户先启动 `ElevatedDesktopHelper.exe` 并批准 UAC；`send.ps1 -Target elevated`） | 用 agent-desktop / UIA / 注入或中完整性启动器直接操作这些窗口；用提权启动器去打普通窗口 |

Electron 的 UIA 树经常不完整，不要只靠 UIA 填 Electron 输入框。能开调试端口时优先 CDP `fill`。

**完整性与反作弊：** 对普通窗口不要「先提权再试」。带反作弊或安全策略的软件，可能拦截来自高完整性来源的全部合成输入。若软件不分来源、一概拦截合成输入，两个启动器都无效，应停下来告知，而不是继续换完整性级别。

**agent-desktop 在 Windows 的导航边界：** headless 模式下 `focus` 会返回 `POLICY_DENIED`（SetFocus 会抢前台窗口），地址栏 `set-value` + `press return` 不能可靠提交。优先从已经打开的窗口/页面用 a11y 树点击链接进入目标；若必须直接打开指定 URL，可让一次性 CDP 先打开起始页作为**环境准备（不计入操作耗时）**，再由 agent-desktop 接管后续交互。不要反复重试地址栏导航。

**令牌预算：** agent-desktop 的完整 a11y 快照在 Windows Chrome 上可达 4.7 万–13.3 万字符/次，是 agent-browser / CDP 文本路线的数十倍。简单网页任务禁止先拉全树；用 `find` 定向查询，或只在需要标签-控件对应关系时做一次快照。

**记事本试验窗口：新建与关闭（规则 8 的落地）：** Win11 记事本直接启动常会恢复旧标签。不要编辑用户已有文档，也不要用 `close-app --force` 清理单个窗口（会误杀用户标签）。可复用配方：

1. `agent-desktop launch notepad.exe --activate`（若恢复了旧标签，继续第 2 步）。
2. `find --app notepad --role menuitem --name 文件 --first` → `click` 该 ref。
3. `find --app notepad --role menuitem --name 新建窗口 --first` → `click`，用 `list-windows` 确认出现新的无标题窗口（标题常见为「无标题 - Notepad」或「无标题 - 记事本」）。
4. 写入后读回控件值验收；测试结束只关这个窗口：`find --window-id <新窗口id> --role button --name 关闭 --first` → `click`，若弹出保存对话框则 `find --role button --name 不保存 --first` → `click`。
5. 最后 `list-windows` 确认只剩用户原有窗口。

---

## 5. 串行回退

只在**验收失败**后换下一条，而不是在工具返回成功、界面却没变时用同一方法再打一遍。换路线前，先释放当前控制器。

**纯网页**

1. agent-browser
2. desktop-gui-automation CDP `fill`（一次性浏览器配置目录）
3. 不要退回「再 type / paste 一次」。若目标其实是登录后的真实站点或个人资料，改走第 4 节的 CDP / 有头资料路径

**原生文本写入**

1. agent-desktop `set-value`，读回值
2. `uia.py set-value`（ValuePattern），同样读回；多标题时拒绝选择
3. 若发现目标其实是网页或 Electron 视图：改走 CDP `fill`
4. 最后才是注入层，且必须先 `diag_inject.py`。自检通过但 `type`/`paste` 仍未写入，立即停掉注入，不要重试

**Windows-MCP 的 Type / Click / Shortcut 验收失败**

- 不要再对同一目标重复 Type / Click
- 文本改走 `set-value` 或 CDP `fill`；点击改走 UIA 或已验证的 CDP 元素操作

**注入层验收失败**

- 视为该会话键盘注入不可用，改走 `set-value` 或 CDP
- 不可把「再跑一次自检」当成修复

**普通窗口在工具 Job 内不稳定，或明确不能提权**

- 不要改走提权启动器
- 打开 `elevated-desktop-helper`，请用户启动中完整性启动器，再用 `send.ps1 -Target medium` 验收
- 若目标其实是高完整性窗口，才改用提权启动器和 `send.ps1 -Target elevated`

没有可用回退、或下一步会碰到第 1 节的特权 / 同意要求时，停下来告知，不要继续盲点。合成输入被目标软件一律拦截时，同样停下来告知。

---

## 6. 验收清单

每次写入或点击之后都要验收，通过才算完成。

- **网页 / Electron：** 读 DOM 值；`cdp.py fill` 应回报 `ok`、`value`，以及 `beforeinput` / `input` / `change` 是否触发。需要时再截图（注意窗口遮挡）。
- **原生控件：** 读 ValuePattern 或控件文本，并与预期比较；不要只看工具 JSON。
- **视觉操作：** 操作前后截图对比。鼠标自检成功不能代替这一步。
- **窗口切换：** 截图或标题确认当前前景窗口就是目标，且不是用户原来的会话。
- **桌面助手：** `type` / `click` 之后读目标内容或独立查询前台窗口；`sendinput` 的成功返回不得单独作为完成依据。

**验收证据落盘（可选）：** "首次使用"指本对话中首次加载本 skill 且尚无用户关于证据落盘的明确答复。此时询问用户："是否需要将每次验收证据（DOM 值 / 控件值 / 截图路径 + 时间戳）保存到本地文件？" 只有**明确同意**才保存：用户指定了路径就写入该路径；同意但未指定路径时，写入当前工作区的 `.workbuddy/acceptance-evidence/`，文件名 `YYYY-MM-DD_HHMM_<任务>.md`（工作区不可用时先询问，不擅自写个人目录）。用户**未回答、拒绝或回答含糊**时一律**默认不保存**，仅在对话中汇报验收结果。不要因为"以后可能要复盘"就擅自落盘，尤其不要把包含聊天记录、邮件或私人文件名的截图写进共享目录。

失败即进入第 5 节，不把「成功」日志当作完成报告。

---

## 7. 这不是运行时调度器

本 skill 是给执行者看的路由说明：探测、安装、选路、验收、回退。它不会在后台自动「调用」其他 skill，也不会自动启动 `elevated-desktop-helper` 的任一启动器。执行时按本节打开对应手册并使用其命令与脚本。遇到普通窗口需要常驻中完整性会话，或遇到高完整性 / 管理员窗口时，打开 `elevated-desktop-helper` 并按其探测和验收步骤执行。

---

## 变更记录

- **1.3.0**（2026-12-03, Asia/Shanghai）：增加完整性路由与反作弊提示。默认走中完整性路线。`elevated-desktop-helper` 升至 1.1.0，同一 skill / 仓库提供中完整性与提权两个启动器：前者用于会话稳定性，后者仅当目标窗口本身是高完整性或管理员时使用。不要用提权启动器去打普通中完整性窗口。若软件不分来源完整性一概拦截合成输入，两个启动器都无效。本 skill 仍只做路由与验收，不会自动调用或拉起任何启动器。配套仓库见 [elevated-desktop-helper](https://github.com/hodiki/elevated-desktop-helper)。
- **1.2.0**（2026-12-03, Asia/Shanghai）：增加对 `elevated-desktop-helper` 的按需调用说明：操作高完整性或管理员窗口时加载该 skill，不要用普通 UIA 或中完整性发送输入直接驱动这些窗口。本 skill 仍只做路由与验收，不把那份助手的正文合并进来。配套仓库见 [elevated-desktop-helper](https://github.com/hodiki/elevated-desktop-helper)。
- **1.1.0**（2026-12-01 18:45, Asia/Shanghai）：依据本机试跑与 54 轮对照实验补充落地细节：显式版本探测、agent-desktop 在 Windows 的导航边界与令牌预算、控制器交接核验清单、记事本新建窗口/不保存关闭配方；验收证据落盘改为**首次询问、默认不保存**的可选项。详见 `版本更新记录.md`。
- **1.0.0**（2026-12-01 18:14, Asia/Shanghai）：依据 2026-11-30 / 2026-12-01 对照实验，以及已发布的 [windows-mcp-setup 1.1.0](https://github.com/hodiki/windows-mcp-setup) 与 [desktop-gui-automation 2.1.0](https://github.com/hodiki/desktop-gui-automation) 编写。结构采用「统合路由 + 按需安装 + 串行回退」，不把四份工具正文合并进本文件。
