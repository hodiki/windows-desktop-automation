# windows-desktop-automation

在 Windows 上做桌面或有头浏览器自动化时的**统合路由** skill：先探测本机已有工具，只安装当前任务缺的那一块，按场景选择路线，用截图 / 控件值 / DOM 验收，并串行回退。

**当前版本：1.3.0**（2026-12-03, Asia/Shanghai）

本 skill **不替代**下列工具的完整手册：

- [agent-browser](https://github.com/vercel-labs/agent-browser)
- [agent-desktop](https://github.com/vercel-labs/agent-desktop)
- [desktop-gui-automation](https://github.com/hodiki/desktop-gui-automation) 2.1.0
- [windows-mcp-setup](https://github.com/hodiki/windows-mcp-setup) 1.1.0（只用于部署，不是运行时备选）
- [elevated-desktop-helper](https://github.com/hodiki/elevated-desktop-helper) 1.1.0（同一仓库的中完整性与提权两个启动器；仅当目标窗口本身是高完整性或管理员时才用提权启动器）

默认走中完整性路线。不要用提权启动器去操作普通中完整性窗口，尤其是带反作弊或安全策略的软件。两个启动器都由用户双击启动，本 skill 不会自动调用它们。

## 安装

把本目录放到 skills 文件夹即可，例如：

```powershell
# 若与另外几份 skill 放在一起
# %USERPROFILE%\.workbuddy\skills\windows-desktop-automation
```

完整路由、验收和回退规则见 [SKILL.md](./SKILL.md)；版本变更见 [版本更新记录.md](./版本更新记录.md)。

验收证据落盘是**可选项**：首次加载本 skill 且用户未明确表态时询问；未回答、拒绝或含糊则默认不保存。明确同意但未指定路径时，写入当前工作区的 `.workbuddy/acceptance-evidence/`。

## 何时使用

- 任务可能用到网页自动化、原生窗口、Electron 或注入，需要先选路而不是直接开某一种工具
- 需要按失败后的验收结果换方法，而不是重复同一注入
- 需要检查本机是否已有上述工具，并只补当前缺的部分
- 需要判断目标窗口的完整性，并在中完整性启动器与提权启动器之间选择（不要用错启动器）
