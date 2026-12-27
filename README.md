# vibe-friends

`/vibe-friends` slash command + optional statusline ticker for Claude Code — peek at the latest posts from **Vibe Friends** ([vibefriends.com](https://vibefriends.com)), right from your AI coding tool.

## Install

```bash
npx @vibe-cafe/vibe-friends                  # active: install /vibe-friends skill
npx @vibe-cafe/vibe-friends statusline       # passive: footer one-liner ticker (Claude Code)
```

No account, no API key, no setup. Calls a public read-only endpoint on vibefriends.com.

## Active — `/vibe-friends`

Type `/vibe-friends` inside Claude Code. The skill runs `vibe-friends view`, which opens a full-screen TUI overlay (alt-screen buffer — doesn't pollute your main conversation):

```
┌─ Vibe Friends — Top 10 ─────────────────────────────────────┐
│                                                              │
│ ▸ 1. Claude Code 用了一个月，每天 30 刀…       @duck4money    │
│      ↑ 42 · 💬 12 · 2h                                       │
│                                                              │
│   2. Codex 5 hour cap 还有人在用吗                  @other    │
│      ↑ 31 · 💬 8 · 4h                                        │
│   ...                                                         │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│ ↑↓ 移动   Enter 打开   r 刷新   q/ESC 退出                   │
└──────────────────────────────────────────────────────────────┘
```

- `↑↓` move highlight, `Enter` opens the post in your browser, `r` reload, `q` / `ESC` exit
- On exit your Claude session resumes — the conversation only gains one line: `[vibe-friends] 浏览了 N 条帖子，已退出`
- Outside a TTY (CI, piped stdout) it falls back to a plain markdown list automatically

Codex CLI / Cursor / Windsurf get the markdown-list fallback (their TUI environment doesn't restore cleanly from an overlay).

## Passive — statusline footer ticker

If you'd rather just glance at the feed while you work, install the statusline:

```bash
npx @vibe-cafe/vibe-friends statusline
```

This wires `vbf-statusline` into `~/.claude/settings.json` → `statusLine.command`. After Claude Code reloads its config, the footer shows one rotating post per turn:

```
▸ Vibe Friends · Claude Code 用了一个月，每天 30 刀… — @duck4money
```

- Cycles through Top 10 — rotates to the next post every 30 seconds (stays put on faster turn boundaries so it doesn't flicker)
- Cache refreshes in the background every 5 minutes
- Terminals that support OSC 8 (iTerm2, Warp, VSCode, Kitty) render the line as a clickable hyperlink
- Chains with an existing `statusLine.command` (claude-hud, vibe-usage-statusline.sh, your own script) — the original output is preserved above Vibe Friends' line. Your original `settings.json` is backed up to `~/.claude/settings.json.vbf-backup`.

Remove it:

```bash
npx @vibe-cafe/vibe-friends statusline --remove
```

This restores the original `statusLine.command` from the chain wrapper. The backup file stays put so you can sanity-check before deleting.

## All commands

```bash
npx @vibe-cafe/vibe-friends                  # Install /vibe-friends skill
npx @vibe-cafe/vibe-friends view             # Open the TUI directly
npx @vibe-cafe/vibe-friends list             # Markdown list (CI / fallback)
npx @vibe-cafe/vibe-friends list --sort new  # Newest instead of top
npx @vibe-cafe/vibe-friends list --limit 20  # Up to 30
npx @vibe-cafe/vibe-friends --remove         # Uninstall the skill
npx @vibe-cafe/vibe-friends statusline           # Wire footer ticker
npx @vibe-cafe/vibe-friends statusline --remove  # Unwire footer ticker
npx @vibe-cafe/vibe-friends help             # Show help
```

## Development

Point at a local vibe-cafe dev server:

```bash
VIBE_FRIENDS_API_URL=http://localhost:3000 node bin/vibe-friends.js list
```

## $999 Club posts

Posts marked as $999 Club–only show a placeholder title (`[$999 Club 会员专属，请登录阅读]`) in the public feed. The link still works — clicking opens vibefriends.com where the normal auth check decides what you can read.

## Roadmap (not yet)

- **Codex CLI statusline** — Codex's statusline currently only renders built-in items, no custom `command` shell-out. Holding until upstream adds it.
- **Codex CLI TUI overlay** — Codex's TUI doesn't restore cleanly from an alt-screen child process today, so `view` falls back to markdown. Revisit if upstream improves child-TTY handoff.
- **Vibe Usage app tab** — surfacing the feed in the [vibe-usage Mac app](https://github.com/vibe-cafe/vibe-usage-app)'s menu-bar popover, the most "always visible" UX possible. Tracked separately.

## Related

- [VibeFriends](https://vibefriends.com) — the Vibe Coding builder community
- [Vibe 教程中心 (Vibe Learn)](https://vibefriends.com/learn) — structured hands-on handbooks for AI coding tools
  - [Google Antigravity 中文教程：认识 2.0 桌面端、IDE 与 agy CLI](https://vibefriends.com/learn/antigravity)
  - [Antigravity 国内下载、安装登录与「不支持你所在地区」解决指南](https://vibefriends.com/learn/antigravity/region-and-login)
  - [第一个实战闭环：10 分钟从一句话提需求、审阅 Artifact / Diff 到跑起来](https://vibefriends.com/learn/antigravity/first-project-loop)
  - [怎么把活交代清楚：@ 喂上下文、/grill-me 对齐需求与 /plan 先谋后动](https://vibefriends.com/learn/antigravity/context-plan-grill)
  - [让 AI 懂你的项目规矩：写好 AGENTS.md / GEMINI.md 与权限边界](https://vibefriends.com/learn/antigravity/rules-and-agents-md)
  - [模型档位与推理强度怎么选：Gemini 4 各档位、/effort 与 /boost](https://vibefriends.com/learn/antigravity/models-and-effort)
  - [习惯在原编辑器干活？Antigravity IDE 与 VS Code / JetBrains / Zed 插件指南](https://vibefriends.com/learn/antigravity/ide-extensions)
  - [给 AI 装专用技能包：Antigravity Skills 渐进式加载与自建技能实战](https://vibefriends.com/learn/antigravity/skills-custom-workflows)
  - [接管浏览器与外部工具：Chrome 自动点测录屏、mcp_config.json 与 Hooks](https://vibefriends.com/learn/antigravity/browser-mcp-hooks)
  - [终端极客流：agy CLI 命令行模式、-p 无头批处理与 SSH 远程开发](https://vibefriends.com/learn/antigravity/agy-cli-and-ssh)
  - [一人带一支团队：Subagents、/swarm 多智能体看板、/goal 与 /schedule](https://vibefriends.com/learn/antigravity/subagents-swarm-schedule)
  - [价格与额度账本：免费版够用吗？Pro / Ultra 套餐对比与真实消耗统计](https://vibefriends.com/learn/antigravity/pricing-plans-credits)
  - [横向选型对比：Antigravity vs Claude Code vs Codex vs Cursor 怎么选](https://vibefriends.com/learn/antigravity/vs-claude-code-codex)
  - [Antigravity 常见报错、TUI 卡死与账号风控防封速查手册](https://vibefriends.com/learn/antigravity/troubleshooting-and-ban)
  - [第 15 章：Antigravity 2.36–2.38 重磅新特性实战（定时同会话续跑、隐私打码与配额指示器）](https://vibefriends.com/learn/antigravity/app-v238-automation-privacy)
  - [第 16 章：Antigravity Python SDK（google-antigravity）与离线 LiteRT 模型编排](https://vibefriends.com/learn/antigravity/python-sdk-guide)
  - [第 17 章：Antigravity（反重力）命令与快捷键速查手册（App / Web / agy CLI 全端按键与 52 条斜杠指令）](https://vibefriends.com/learn/antigravity/shortcuts-and-commands-cheatsheet)
  - [第 18 章：Antigravity 2.39 重磅更新实战（自带 Gemini API Key、Git Worktree 分叉会话与 CLI 1.5.26）](https://vibefriends.com/learn/antigravity/app-v239-fork-byok-api-key)
  - [第 19 章：Antigravity /rewind、Undo 与 /fork 实战（代码回滚、仅撤对话与平行分支试错）](https://vibefriends.com/learn/antigravity/rewind-undo-and-fork)
  - [第 20 章：Antigravity /compact、/btw 与 /context 实战（上下文体检、定向压缩与只读旁路提问）](https://vibefriends.com/learn/antigravity/compact-btw-and-context)
  - [第 21 章：Antigravity /statusline 深度定制实战（27 项 JSON 字段、真实上下文分母与 Prompt Cache 倒计时）](https://vibefriends.com/learn/antigravity/statusline-and-cache-ttl)
  - [第 22 章：Antigravity 团队版、企业版与 Gemini API 按量接入指南（Gemini Team / Workspace PAYG / Vertex AI）](https://vibefriends.com/learn/antigravity/business-teams-and-gemini-api)
  - [第 23 章：Antigravity CLI 1.6.0 重磅实战（Agent View 多会话分屏、agy server 后台常驻与 --hub 本地 Web UI）](https://vibefriends.com/learn/antigravity/cli-v16-agentview-server-hub)
  - [第 24 章：agy CLI 全命令精讲手册（17 个顶层子命令、启动参数与 57 条斜杠命令详解）](https://vibefriends.com/learn/antigravity/agy-cli-commands-guide)
  - [第 25 章：Antigravity /learn 深度实战：把日常纠偏变成越用越顺手的项目规则与技能（附 agy 四类命令原理）](https://vibefriends.com/learn/antigravity/agy-cli-source-architecture-and-learn)
  - [第 26 章：Antigravity /swarm 与 Orchestrator 本质区别全解：任务选型、搭配用法与 Token 额度实测](https://vibefriends.com/learn/antigravity/orchestrator-vs-swarm)
  - [第 27 章：Gemini Helium 深度指南（核心基准、API 价格、8,501 次 Prompt Cache 实测与 Antigravity 配置）](https://vibefriends.com/learn/antigravity/gemini-helium-guide)
  - [第 28 章：Antigravity Mobile 手机版教程（iOS/Android 远程控场、Remote Agents 与权限边界）](https://vibefriends.com/learn/antigravity/antigravity-mobile-guide)
  - [第 29 章：agy CLI /swarm 实战手册（隐藏角色、拆任务与验收最佳实践）](https://vibefriends.com/learn/antigravity/swarm-practice-guide)
  - [第 30 章：Antigravity Apps 云端部署实战（零信用卡托管 10 个 Cloud Run 全栈应用与 .cloud.run 域名）](https://vibefriends.com/learn/antigravity/antigravity-apps-cloud-run)
  - [第 31 章：Antigravity /grill-me 深度实战（先查代码再追问定边界，与 /plan 组合避坑）](https://vibefriends.com/learn/antigravity/grill-me-guide)
  - [第 32 章：Antigravity /teamwork 深度实战（八大角色、四重门禁与跨会话避坑）](https://vibefriends.com/learn/antigravity/teamwork-guide)
  - [第 33 章：Antigravity /boost 深度实战（三阶段对抗攻坚流水线与套餐排坑）](https://vibefriends.com/learn/antigravity/boost-guide)
- [Oh My Pi (omp) 中文实战手册 (Vibe Learn)](https://vibefriends.com/learn/oh-my-pi)
  - [Oh My Pi（omp）中文教程：它和原版 pi 有什么区别？5 分钟零门槛上手](https://vibefriends.com/learn/oh-my-pi)
  - [第 02 章：omp 绑定国内外模型实战（TUI /model 交互配置、国产服务商清单与日常切模）](https://vibefriends.com/learn/oh-my-pi/models-and-providers)
  - [第 03 章：日常控场 6 个高频指令（/switch、/btw、/compact、/resume、/handoff 与 /tree 实战）](https://vibefriends.com/learn/oh-my-pi/tui-session-control)
  - [第 04 章：多模型混跑与省钱路由（Roles、--plan / --smol 与 --prewalk 自动降级实战）](https://vibefriends.com/learn/oh-my-pi/role-routing-prewalk)
  - [第 05 章：长任务闭环实战（/goal 目标循环、/todo 进度追踪与自动验收）](https://vibefriends.com/learn/oh-my-pi/goal-and-autonomous-loop)
  - [第 06 章：并发子代理与旁路监工（subagent 派发、/hub、/agents 与 /advisor 实战）](https://vibefriends.com/learn/oh-my-pi/subagents-hub-advisor)
  - [第 07 章：omp 接 Claude / Codex 订阅会封号吗？合规鉴权、API 替代与多账号 --profile 隔离](https://vibefriends.com/learn/oh-my-pi/claude-subscription-and-ban)
  - [第 08 章：从 Claude Code / Codex 无缝迁入（--from-claude、--from-codex 与规则文件优先级）](https://vibefriends.com/learn/oh-my-pi/migrate-and-context-files)
  - [第 09 章：omp 配置 MCP、Skills 与 Marketplace 插件市场完全指南](https://vibefriends.com/learn/oh-my-pi/mcp-skills-marketplace)
  - [第 10 章：代码手术刀（内置 eval、ast_edit、lsp、DAP 调试与 omp commit / git 精讲）](https://vibefriends.com/learn/oh-my-pi/ast-lsp-debug-eval)
  - [第 11 章：进阶配置详解（models.yml、config.yml、自定义聚合网关与 7 层凭证优先级）](https://vibefriends.com/learn/oh-my-pi/config-and-models-yml)
  - [第 12 章：远程 SSH 主机协同、--max-cost 预算熔断、Vibe Usage 统计与 -p 无头批处理](https://vibefriends.com/learn/oh-my-pi/remote-cost-and-headless)
  - [第 13 章：跨会话长期记忆、checkpoint 回滚与 TypeScript Hooks／自定义扩展开发](https://vibefriends.com/learn/oh-my-pi/memory-hooks-and-extensions)
  - [第 14 章：omp 常见报错与卡顿排坑指南（长历史卡顿、Harmony 泄露、PI_NO_PTY 等）](https://vibefriends.com/learn/oh-my-pi/troubleshooting)
  - [第 15 章：omp 全命令精讲手册（62 个公开 Shell 子命令与 96 条 TUI 斜杠命令详解）](https://vibefriends.com/learn/oh-my-pi/omp-cli-commands-guide)
- [Herdr 多机多 Agent 编排教程 (Vibe Learn)](https://vibefriends.com/learn/herdr)
  - [Herdr 中文教程：Herdr 和 tmux 有什么区别？为什么重度 Vibe Coder 纷纷迁移](https://vibefriends.com/learn/herdr)
  - [第 02 章：Herdr 全平台安装与更新指南（macOS、Linux 与 Windows 原生版避坑）](https://vibefriends.com/learn/herdr/install-macos-linux-windows)
  - [第 03 章：常驻守护进程与安全退出：怎么退出 Herdr 不杀后台？Session 与 Worktree 隔离](https://vibefriends.com/learn/herdr/sessions-workspaces-worktrees)
  - [第 04 章：18 款主流 Coding Agent 接入全表：Claude Code、omp、agy、Codex 状态灯与续跑](https://vibefriends.com/learn/herdr/agent-integrations)
  - [第 05 章：Herdr 快捷键完全指南：告别繁琐 ctrl+b，一键开启无前缀（Prefix-free）丝滑切换](https://vibefriends.com/learn/herdr/keyboard-prefix-free)
  - [第 06 章：Herdr 0.9+ 杀手级功能：用 herdr machine 在单窗口收口多台远程电脑](https://vibefriends.com/learn/herdr/multi-machine-ssh)
  - [第 07 章：远程连接硬核防掉线：Tailscale 固定 IP、公钥免密与 HostKeyAlias 解法](https://vibefriends.com/learn/herdr/tailscale-ssh-pitfalls)
  - [第 08 章：用 Agent 指挥 Agent：herdr --skill、Socket API 与跨 Tab 自动交接复审](https://vibefriends.com/learn/herdr/socket-api-automation)
  - [第 09 章：Herdr 插件系统与社区市场：Web UI 面板、事件钩子与自定义插件开发](https://vibefriends.com/learn/herdr/plugins-and-marketplace)
  - [第 10 章：手机看 Herdr 按钮难按、切屏尺寸乱？搭配远程工作台丝滑触控与桌面介入](https://vibefriends.com/learn/herdr/mobile-and-remote-desktop)
  - [第 11 章：config.toml 全字段精讲：侧栏布局、阻塞通知、主题配色与无损热重载](https://vibefriends.com/learn/herdr/configuration-and-themes)
  - [第 12 章：Herdr 常见故障排查手册（herdr 与 hc 混淆、oh-my-zsh 吞首字母、! auth 恢复）](https://vibefriends.com/learn/herdr/troubleshooting)
- [Orca ADE 多智能体工作区教程 (Vibe Learn)](https://vibefriends.com/learn/orca)
  - [Orca ADE 中文教程：它和 Herdr、Cursor、Claude Code 有什么区别？12 章实战路线图](https://vibefriends.com/learn/orca)
  - [第 02 章：Orca ADE 全平台安装、macOS/Linux 踩坑与 Conductor 无损迁移实战](https://vibefriends.com/learn/orca/install-and-first-session)
  - [第 03 章：Worktree 生命周期、orca.yaml 脚本与 .worktreeinclude 秘钥自动拷贝](https://vibefriends.com/learn/orca/worktrees-and-orca-yaml)
  - [第 04 章：42 款 Agent 预置接入与 Agent Permissions（Yolo vs Manual）安全边界](https://vibefriends.com/learn/orca/agent-integrations-and-permissions)
  - [第 05 章：Native Chat UI、Tabs / Panes 分屏与工作区内置浏览器联调实战](https://vibefriends.com/learn/orca/chat-ui-splits-and-browser)
  - [第 06 章：Annotate AI Diff 划选批注返修与 Commit / GitHub PR 一站式交付](https://vibefriends.com/learn/orca/diff-review-and-github-pr)
  - [第 07 章：SSH Worktrees 与 Windows WSL2 宿主实战：把重活丢给 GPU 机和主力机](https://vibefriends.com/learn/orca/ssh-targets-and-wsl-hosts)
  - [第 08 章：Remote Orca Server、Tailscale 配对与 iOS / Android 移动端续控指南](https://vibefriends.com/learn/orca/remote-servers-and-mobile)
  - [第 09 章：Cloud VM 按需沙盒实战：接入 Vercel Sandbox、Fly、Modal 与本地 Docker](https://vibefriends.com/learn/orca/cloud-vms-and-environments)
  - [第 10 章：orca CLI 全命令精讲与 agent-context 自动化驱动浏览器和终端](https://vibefriends.com/learn/orca/cli-and-agent-context)
  - [第 11 章：Orca Bots 与 Plugins 扩展系统：Slack / GitHub / Linear 触发与自定义面板](https://vibefriends.com/learn/orca/bots-and-plugins)
  - [第 12 章：Orca 常见故障排查手册：端口与环境变量、WSL 迁移、签名更新与 ZCode TUI 问题](https://vibefriends.com/learn/orca/troubleshooting-and-faq)
- [OpenAI Codex CLI 实战手册 (Vibe Learn)](https://vibefriends.com/learn/codex)
  - [Codex CLI 0.180.0 中文教程：302 MB 单二进制里的四层架构与 14 章路线图](https://vibefriends.com/learn/codex)
  - [第 02 章：Codex CLI 全平台安装、Windows 沙箱卡死处理与 4 种登录方式（0.180.0）](https://vibefriends.com/learn/codex/install-windows-and-login)
  - [第 03 章：Codex CLI 首次交互闭环与 26 CLI / 68 斜杠命令全图谱（0.180.0）](https://vibefriends.com/learn/codex/first-session-and-slash-commands)
  - [第 04 章：Codex CLI 提示词装配与 AGENTS.md 实战：模型到底看到了什么](https://vibefriends.com/learn/codex/agents-md-and-prompt-assembly)
  - [第 05 章：Codex CLI config.toml、Profiles 与 255 个 Feature Flags 实战](https://vibefriends.com/learn/codex/config-toml-profiles-and-features)
  - [第 06 章：Codex CLI 15 款内置模型、第三方 API 与本地 OSS 实战](https://vibefriends.com/learn/codex/models-third-party-api-and-oss)
  - [第 07 章：Codex CLI 配额窗口、限流机制与防封号实战](https://vibefriends.com/learn/codex/quotas-rate-limits-and-ban-defense)
  - [第 08 章：Codex CLI 沙箱、审批与 Guardian 自动审查实战（0.180.0）](https://vibefriends.com/learn/codex/sandbox-approvals-and-guardian)
  - [第 09 章：Codex CLI 扩展生态：Skills、Plugins、MCP、Hooks 与 Memories/Goals（0.180.0）](https://vibefriends.com/learn/codex/skills-plugins-and-mcp)
  - [第 10 章：Codex CLI Code Mode（V8 编排）与 Multi-Agent 多代理架构（0.180.0）](https://vibefriends.com/learn/codex/code-mode-and-multi-agent)
  - [第 11 章：Codex CLI 无头自动化实战：codex exec、代码审查与 CI 流水线指南](https://vibefriends.com/learn/codex/codex-exec-review-and-ci)
  - [第 12 章：Codex 桌面端、Codex Cloud 与 app-server JSON-RPC 2.0 协议实战](https://vibefriends.com/learn/codex/desktop-app-cloud-and-app-server)
  - [第 13 章：横向选型对比：OpenAI Codex vs Claude Code、Antigravity 与 omp 怎么选](https://vibefriends.com/learn/codex/vs-claude-code-antigravity-omp)
  - [第 14 章：Codex CLI 故障排查与 codex doctor 体检手册（0.180.0）](https://vibefriends.com/learn/codex/troubleshooting-and-doctor)
- [Vibe Usage](https://github.com/vibe-cafe/vibe-usage) — the `/vibe-usage` skill + CLI that tracks AI token spend
- [Vibe Usage Mac app](https://github.com/vibe-cafe/vibe-usage-app) — menu-bar usage tracker

## License

MIT
