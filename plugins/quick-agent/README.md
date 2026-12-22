# 快速启动agent

Winc 插件：在内置终端中一键启动 AI 编程 Agent，支持 Claude Code、Codex 和 pi。

## 功能

- 状态栏右侧图标按钮：打开任意文档后显示（默认 Claude Code，随 `Agent` 设置切换为 Codex / pi）。状态栏被关闭时不显示。
- 快捷键 `Ctrl+Alt+A`：按当前 `Agent` 设置启动对应 Agent，只需一个快捷键。
- 命令面板：`快速启动agent：Claude Code` / `快速启动agent：Codex` / `快速启动agent：pi`，只列出当前设置对应的条目。
- 启动方式：在内置终端中运行对应 CLI，工作目录为当前项目根；没有打开项目时为当前文件所在目录；终端模块关闭时改为后台运行（无交互界面）。
- 按钮带 `icon` 时 Winc 只绘制图标，悬停提示为「快速启动 <Agent>」。

## 依赖

需要自行安装对应 CLI 并在 `PATH` 中可用：

- Claude Code：`claude`
- Codex：`codex`
- pi：`pi`

插件申请启动以上程序的权限：`claude`、`claude.cmd`、`codex`、`codex.cmd`、`pi`、`pi.cmd`。

## 安装

- Winc Registry（收录后）：「设置 › 插件 › 浏览」搜索「快速启动agent」。
- 手动安装：「设置 › 插件 › 添加插件」，选择 Git 地址 `https://github.com/dongge2003/winc-plugin-quick-agent`，或选择本目录（`plugins/quick-agent`）。
- 安装后按提示确认启动上述程序的权限。

## 切换 Agent

在「设置 › 插件 › 已安装」中打开本插件，切到「插件设置」修改 `Agent`（Claude Code / Codex / pi），或在命令面板运行「快速启动agent：打开插件设置」。保存后状态栏按钮、快捷键和命令面板会随设置切换。

## 增加其他 Agent

在 `plugin.json` 中仿照现有的 `claude` / `codex` / `pi` 条目增加同一 id `agent` 的命令变体（用 `when.settings` 互斥）和对应按钮，并把程序名加入 `permissions` 以及设置项的 `options` / `optionLabels`。Windows 上的 npm CLI 需要写 `.cmd` 形式（如 `pi.cmd`），其他系统写不带扩展名的程序名。图标放在 `icons/` 下，使用 16×16 viewBox 的单色 SVG（Winc 按不透明度蒙版用主题色着色）。

## 许可证

MIT，见 `LICENSE`。
