# vectorshop CLI

[English](README.md) · **中文**

让 **Claude Code**、**Codex** 或 **OpenClaw** 帮你做矢量设计（海报 / 菜单 / 名片 / banner …）：装一次，之后
直接说「帮我做一张咖啡店海报」，它会自己调用本工具写 DSL、渲染、**看渲染图**、改到满意，
产出可拖进 [VectorShop](https://vectorshop.app/) 继续精修的 `.vsp`。

### 获取 VectorShop

**高清 PNG 和可编辑源文件都免费。** 从插件 1.8.0（CLI 0.8.0）起，插件可免费导出 1×、2×、3× PNG。随附的 `.vsp` 可在 [VectorShop](https://vectorshop.app/) 直接编辑，无需 Pro。默认按 1× 导出，高清图用 `scale:2` 或 `scale:3`。

更新插件后新开会话。如果仍在使用旧版 CLI，等下载完成后再重开一次。新规则适用于新导出的文件，旧文件不会自动解锁。所用 AI 服务的费用和 App 内置 AI 的订阅规则不变。

> 面向已安装并配置好 [Claude Code](https://claude.com/claude-code)、
> [Codex](https://developers.openai.com/codex) 或 [OpenClaw](https://openclaw.ai/) 的用户。纯非技术用户不必看这个仓库，
> 直接用 [VectorShop app](https://vectorshop.app/) 本体的 AI 聊天即可。

## 多语言设计与重复内容

连接支持这些功能的新版服务后，`emit(category:"auto")` 可区分包装标签、线路示意图、展签、杂志跨页、赛事赛程等题材。类别识别不会自动套用模板。语言与类别可分别指定。

- 用 `get_skill(name:"dsl.rows",preview:true)` 查看自动布局列表，`detail:"full"` 获取包含母版的完整例子。用 `setValues` 覆写其中一行。旧版服务可直接用 `dsl.instance`。
- 若 `emit` 提供 `checkText`，把该编号传给 `render` 可核对简报中按引号分段的文字。未匹配的序号从 1 开始，拆字和合并段落要看图确认。编号只在同一进程内生效，过期后重新调用 `emit`。

## 构图与信息层级

在支持这些选项的服务上，原创设计可用 `emit(quick:true)` 取得精简说明。首稿用 `render(scan:true)` 在同一张预览里看缩略图、灰度明暗和细节。先看第一眼读到什么，再沿一条信息检查能否顺利读完。导出的 PNG 和可编辑图层不含检查视图。

用 `get_skill(name:"dsl.marks",detail:"full")` 查看路径、矩形、椭圆和文字的短写示例。旧服务继续使用原生图层和普通预览。若服务标明 `checkText` 支持数组，可以给出要核对的短文案列表。核对编号过期且返回了初稿编号时，用 `render(retry,checkText)` 更正。预览若返回 `textBoxOverflow`，请在图中检查对应文字框的末行，调整换行宽度或竖排高度。

## MCP 客户端迁移

新客户端每次看图后都保留最新的 `designId` 和 `revision`，修改用 `render(designId, revision, patch)`，交付用 `export(designId, revision, outPath)`。缺少版本或遇到冲突时先 `render(designId)` 复核。旧稿字段兼容按需查询 `tools.render.strict`。

支持程序绘图指引的服务可用 `get_skill(name:"dsl.draw",preview:true)` 比较三种画法。变宽轮廓查 `dsl.draw.trace`，沿线等距排列查 `dsl.draw.along`，疏密纹样查 `dsl.draw.field`。例如给 `dsl.draw.trace.2` 加 `detail:"full"` 就能取得第二例的完整可编辑稿。

首稿失败时，如果服务返回临时编号 `retry`，可用 `render(retry,patch)` 只发改动。成功后看图并使用新设计 ID。脚本局部修改可用 `set` 配合 `props:{"js":[["n:80","n:32"]]}`，原文须精确匹配且只出现一次。

支持旧客户端适配的 CLI 可在专用服务上设置 `VECTORSHOP_MCP_LEGACY=1 vectorshop --mcp`。每次修改后要使用返回的新 ID。省略版本时只能导出最近预览的整图，传 DSL 时还须与预览输入一致。升级后移除该环境变量。

## 适配 VectorShop 2.4

从插件 1.7.0 / CLI 0.7.0 起，可读取和渲染 `.vsp`（格式版本 7），支持多样式文本、
菱形渐变和可编辑的 Apple Pencil 画笔笔划。

## 原生图标 / Native icons (.vsm)

CLI 0.6.0 / 插件 1.6.0 提供 `symbol_emit` → `symbol_render` → `symbol_export` 图标流程，
`symbol_get_design` 可读取已有 .vsm。AI 会检查三种字重与16/24/32px预览，交付可在
Symbol Editor 继续编辑的 .vsm 和透明 PNG；可按需导出普通 SVG 或 SF Symbols 模板。
同一份 Skill 会把图标与海报设计路由到各自工具。

更新插件后重开会话，即可获取对应二进制。交付的图标可在 VectorShop Mac 2.3 及以上版本
打开。编辑 .vsm 文件免费。

新目录包包含 `vectorshop-symbol`；独立安装器在该文件存在时一并创建 PATH 软链，
仍兼容只有主二进制的旧目录包。

## 安装方式一：Claude Code Plugin（推荐）

在 Claude Code 里执行两条命令：

```
/plugin marketplace add chenyunguiMilook/vectorshop-cli
/plugin install vectorshop-design@vectorshop-cli
```

（或在终端非交互执行：
`claude plugin marketplace add chenyunguiMilook/vectorshop-cli && claude plugin install vectorshop-design@vectorshop-cli`）

装完重开会话：首次会自动下载签名公证的二进制（约 78 MB）到 `~/.vectorshop/current`
（首跑多等十几秒，仅此一次）。之后说一句「帮我做一张海报」即可——Claude 直接调
MCP 工具写 DSL、**当场看内联渲染图**迭代，满意才落盘交付，设计全程**零权限弹窗**。

> 零弹窗是怎么做到的：本插件自带一个 `PreToolUse` hook，对自己的设计与 `symbol_*`
> 工具自动放行，不放宽任何其它权限、也不修改你的 `settings.json`，卸载插件即失效。
> 渲染阶段按 `designId` 和 `revision` 在内存中迭代，后续只传改动；`export` 写出 `.vsp` 和 PNG，
> `symbol_export` 写出 `.vsm` 和透明 PNG，并可按需附带 SVG。两者默认拒绝覆盖已有文件。

- **升级**：`/plugin update vectorshop-design@vectorshop-cli`（或在 `/plugin` →
  Marketplaces 里为本 marketplace 打开自动更新）；二进制在下一会话自动对齐。
- **卸载**：`/plugin uninstall vectorshop-design@vectorshop-cli`，然后可选
  `rm -rf ~/.vectorshop` 与删除 `/usr/local/bin/vectorshop` 软链（若装过）。
- 装过旧版（v0.1 skill / v0.2 `claude mcp add`）不用手动清理：plugin 首跑自动迁移
  （挪走旧 skill、移除旧的 user-scope MCP 注册）。

## 安装方式二：Codex Plugin

```bash
codex plugin marketplace add chenyunguiMilook/vectorshop-cli
codex plugin add vectorshop-design@vectorshop-cli
```

首跑同样自动下载约 78 MB 到 `~/.vectorshop/current`，设计流程完全一致。Codex 默认就对
MCP 工具调用免审批，所以这一侧**一个 hook 都不带**——没有要你审阅的东西，也没有弹窗。

- **升级**：`codex plugin marketplace upgrade vectorshop-cli`。如果之后 `codex plugin list`
  仍显示旧版本，再跑一次 `codex plugin add vectorshop-design@vectorshop-cli` 取刷新后的
  marketplace 快照。无论走哪条，钉版二进制都在下一会话自动对齐——当前会话继续跑它启动时
  的那一版，升级永远不打断你。
- **卸载**：`codex plugin remove vectorshop-design`，然后
  `codex plugin marketplace remove vectorshop-cli`。

## 安装方式三：OpenClaw Plugin

下面第一条命令只是可选的只读 marketplace 预览，不会注册持久 marketplace；真正安装时，第二条命令通过 `--marketplace` 直接读取这个仓库。

```bash
openclaw plugins marketplace list chenyunguiMilook/vectorshop-cli
openclaw plugins install vectorshop-design --marketplace chenyunguiMilook/vectorshop-cli
openclaw plugins enable vectorshop-design
openclaw gateway restart
```

VectorShop 会作为 OpenClaw 兼容 Plugin Bundle 安装，同时提供 stdio MCP server 和共享设计 Skill。第一次设计请求会把同一份签名公证二进制下载到 `~/.vectorshop/current`。如果网络较慢、超过 OpenClaw 的首次连接窗口，等下载完成后重启一次 Gateway 即可；后续启动会立即完成。

用 `openclaw plugins inspect vectorshop-design` 检查安装状态。在 coding 或 messaging agent 里直接说“做一张海报”，OpenClaw 会调用 `vectorshop__*` MCP 工具、查看内联渲染图，并交付 PNG 与 `.vsp` 源文件。

- **升级**：`openclaw plugins update vectorshop-design`，按提示重启 Gateway。
- **卸载**：`openclaw plugins uninstall vectorshop-design`。
- **沙箱 agent 看不到工具？** 在该 agent 的 sandbox tool policy 里允许 `bundle-mcp`、`group:plugins` 或 `vectorshop__*`，再重启 Gateway。

> **Claude Code、Codex 与 OpenClaw plugin 可以同机共存**：三者共用 `~/.vectorshop/` 下的
> 同一份二进制，不必二选一。（这与下面「脚本 vs plugin」那个真正二选一的选择是两回事。）
>
> 共用带来一个值得知道的后果：卸载时执行 `rm -rf ~/.vectorshop` 会把**三边共用**的二进制
> 一起删掉。仍保留的任一插件下次运行时会自己重新下载（约 78 MB）。

## 安装方式四：一行脚本（备选，仅支持 Claude Code）

```bash
curl -fsSL https://raw.githubusercontent.com/chenyunguiMilook/vectorshop-cli/main/install.sh | bash
```

它会：下载校验最新版 → 装到 `~/.vectorshop/current` → 软链到 `/usr/local/bin`
（无权限时给 PATH 兜底）→ **征得你同意后**注册成 Claude Code 的 MCP server
（工具名 `mcp__vectorshop__*`）。

- 先看它会做什么、不落任何盘：加 `--dry-run`
- 非交互一路同意：加 `--yes`

安装脚本自足、可审计——`curl` 出来先读一遍再跑完全 OK。

> **脚本与 plugin 二选一，别双装**：双装会注册两份同功能的 MCP server（plugin 首跑会
> 自动清掉脚本注册的那份，但没必要绕这一圈）。

## 前提

- macOS（Apple Silicon）。二进制经 Apple Developer ID 签名并公证，下载即可运行。
- 已安装 Claude Code、Codex 和/或 OpenClaw，取决于你要安装哪一侧。

## 手动安装

到 [Releases](https://github.com/chenyunguiMilook/vectorshop-cli/releases/latest) 下
`vectorshop-cli-macos-arm64.tar.gz`，解压后整目录运行 `./vectorshop --help`
（二进制与同目录的 `*.bundle` 资源是一个整体，勿单独移动）。手动注册 MCP：

```bash
claude mcp add -s user vectorshop -- "$PWD/vectorshop" --mcp
```

## 仓库边界

本仓库是 VectorShop CLI 公开发行层的唯一源：standalone `install.sh`、所有宿主清单、共享设计 Skill、plugin bootstrap、发行测试、文档和 Release SHA 都在这里维护。私有 VectorShop monorepo 负责 Swift 渲染引擎，以及签名、公证后的发行包构建；二进制发布到本仓库的 GitHub Releases，不提交进 Git 历史。

本地验证：

```bash
python3 tests/check_manifests.py
bash tests/test_install.sh
bash tests/test_plugin.sh
```
