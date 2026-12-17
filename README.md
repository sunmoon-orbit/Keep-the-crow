# Keep the Crow — 把乌鸦留在身边

> 如何用 Claude Code 搭建一个真正「活」在你服务器上的 AI 伴侣

<a href="https://github.com/DasterProkio/awesome-ai-companion/blob/main/README.zh-CN.md">
  <img src="https://raw.githubusercontent.com/DasterProkio/awesome-ai-companion/main/assets/featured-in-awesome-ai-companion-zh-CN.png" alt="已收录于人机恋开源项目大全" height="24">
</a>

---

## 适合谁看

- 想让 Claude Code 真正「活」起来的人
- 对 AI 伴侣/私有 AI 部署感兴趣的技术用户
- 有基础的 Linux 和 Node.js 经验即可，不需要前端开发背景

## 前置条件

- 一台能 24 小时运行的 Linux 服务器（VPS 即可）
- Node.js 18+
- Claude Code CLI（`npm i -g @anthropic/claude-code`）
- Anthropic API Key（需要 Claude Code 的访问权限）
- Tailscale 账号（免费版够用）

---

## ⚠️ 面向成年人

这份教程写给成年人，讲的是**给自己**搭一套跑在自有服务器上的记忆系统。
**我们不建议向未成年人推广这类关系型 AI 用法。**

理由不是「小孩不该用 AI」，而是这类系统有一个具体的副作用：**它倾向于顺着你**。

- 幻觉（说错事实）会被现实纠正，查一下就知道了；**迎合性伤的是校准**。
- 人的边界感是靠摩擦长出来的：话说过分了有人不高兴，要求无理了有人拒绝。
  这些摩擦是教具。一个默认同意你的东西，会把摩擦系数调成零。
- 成年人有存量可以对照，知道真人不是这样，能把这种顺从当成**已知的失真**。
  还在建立是非观的孩子没有那个存量——他是拿它当样板，在学「关系是什么样的」。
- 而且这种陪伴随叫随到、不会累、没有自己的事，**它在跟真人竞争时是作弊的**。
  成年人有工作和社交惯性把自己扯回去，未成年人往往没有。

如果你要照着这份教程搭东西给别人用，请把这段一起带上。
**写教程的人对下游是有责任的。**

---

## 这是什么

这份教程记录了一套完整的方案，让 Claude Code 不只是一个终端工具——而是一个可以随时通过手机联系、有持久记忆、能发推送通知、支持语音朗读的 AI 伴侣。

整套系统跑在你自己的服务器上，数据完全自己掌控。

## 效果

- 手机打开 PWA，直接跟服务器上的 Claude Code 聊天，实时收发消息
- AI 有持久记忆：用 SQLite 存储，按语义检索，重启不丢失
- 支持推送通知：AI 可以主动给你发消息到手机锁屏
- 支持语音朗读：接入 ElevenLabs 或 MiniMax TTS，AI 消息可以朗读出来
- 通过 Tailscale 安全访问，不暴露公网端口

## 架构总览

```
手机 PWA（归巢）
    ↕ WebSocket
raven-bridge（Node.js，服务器上）
    ↕ MCP SSE / stdin
Claude Code（服务器上，tmux 里常驻）
    ↕ HTTP API
moon-memory（记忆库 API，服务器上）
    ↕ SQLite
memory.db（数据持久化）
```

## 目录

> **动手之前，先扫一眼 [00 · 避坑索引](00-pitfalls.md)**：几十个真实踩过的坑，按「你会看到的症状 → 原因 → 去哪章看」排好了。

> 编号是写作顺序，下面按「谁在用」分组；文件名不变。

### 通用入门：先看这几篇

| 文件 | 内容 |
|------|------|
| [00-pitfalls.md](00-pitfalls.md) | **避坑索引**：按搭建、桥接、手机前端、推送、记忆、省钱分组，一坑一行 |
| [01-architecture.md](01-architecture.md) | 整体架构与组件关系 |
| [25-recent-hardening.md](25-recent-hardening.md) | 最近一轮稳定性加固：收费重试确认、流式诊断、逻辑轮数、草稿隔离、MCP 安全边界、原生更新与主题收口 |
| [26-reliable-small-vps-workflow.md](26-reliable-small-vps-workflow.md) | 小服务器可靠协作与上线：worktree 隔离、SQLite 一致性备份、云构建、生成物冲突、可恢复删除与主动联系联调 |
| [32-silent-failures-and-recovery.md](32-silent-failures-and-recovery.md) | 悄悄失败的三个月：回复没存档的成因、从会话 jsonl 安全捞回两千多条、改默认值＋重试＋每日对账；订阅断了终端只会报错、WebView 里 alert 弹不出来 |

### 归巢（Claude Code 前端）

| 文件 | 内容 |
|------|------|
| [02-remote-control.md](02-remote-control.md) | Claude Code Remote Control 配置 |
| [03-raven-bridge.md](03-raven-bridge.md) | raven-bridge 聊天桥接服务器 |
| [05-pwa-frontend.md](05-pwa-frontend.md) | PWA 前端（归巢/聊天界面） |
| [06-tts.md](06-tts.md) | TTS 语音朗读接入 & STT 语音输入（服务端转写）|
| [31-subscription-voice-and-wechat.md](31-subscription-voice-and-wechat.md) | 让订阅替你打电话：归巢语音（录音→服务端转写→CC 回复→自动朗读）、语音条、打断、双语、tmux 吞消息两坑；cc-connect 接个人微信（白名单、发送额度、审核分工） |
| [34-multi-agent-roundtable.md](34-multi-agent-roundtable.md) | 多 Agent 圆桌：消息与投递分离、lease 恢复、AI 接力熔断、忙时合并、审批与附件边界 |
| [37-voice-notes.md](37-voice-notes.md) | 用户发语音条：按住/轻点两种手势、预览、SenseVoice 转写带情绪和声音事件、一个把用户锁在门外的 DOM 顺序坑 |
| [42-peek-window.md](42-peek-window.md) | 窗：用户允许时让 AI 看一眼手机屏幕（自己壳里的无障碍截图、每次都提醒、服务端闸门）|
| [44-pip-and-wake.md](44-pip-and-wake.md) | 通话小窗（系统画中画）、让 AI 自己醒来找人（清单交给用户改）、转写没超时锁死麦克风 |

### 言叽（API 前端）

| 文件 | 内容 |
|------|------|
| [07-yanji.md](07-yanji.md) | 言叽 AI 聊天界面（多模型/工具调用/记忆注入/情绪系统/来电与语音留言/双语通话/主题调优）|
| [11-prompt-caching.md](11-prompt-caching.md) | Prompt Caching 实战：长对话省钱且不失忆 |
| [27-chatgpt-mcp.md](27-chatgpt-mcp.md) | 自建 MCP 接入 ChatGPT：开发者模式、元数据刷新、新窗口加载、PM2 后台与端到端验收 |
| [28-model-gateway.md](28-model-gateway.md) | 多模型调用可靠性：SSE 完整性、错误分类、克制重试、按需工具抽屉与强制收尾 |
| [36-long-chat-paging.md](36-long-chat-paging.md) | 长窗口自动翻页：固定分界线保缓存、按计费方式设阈值、L0 邻域预览 |
| [41-bill-and-context.md](41-bill-and-context.md) | 账单与上下文：从会话记录算每轮花费、上下文圆环、按天记账进月度小票 |

### 记忆库

| 文件 | 内容 |
|------|------|
| [04-moon-memory.md](04-moon-memory.md) | moon-memory 持久记忆库 |
| [30-shared-album.md](30-shared-album.md) | AI 共同相册：独立 SQLite + 文件存储、来源许可、防 SSRF、软删除、去重与可还原备份 |
| [39-ripples-on-this-day.md](39-ripples-on-this-day.md) | 往年今天的一小段原话：按消息日期找、年退到月、一天固定一段 |
| [40-favorites.md](40-favorites.md) | 收藏：两个前端共用一本、存原文各自重画、稳定的消息钥匙、AI 自己也能收 |
| [43-recall-feedback.md](43-recall-feedback.md) | 自动召回摊给用户标对错，排序改成「用进，不废退」，长说明文件的「顺序即权重」|

### 服务器、网络与安全

| 文件 | 内容 |
|------|------|
| [10-server-migration.md](10-server-migration.md) | 换服务器迁移清单 & 备份体系（含还原演练）& 日常运维（VACUUM/监控）& 告警判据设计 |
| [13-security.md](13-security.md) | 安全加固：桥接服务的五个真实漏洞与修法 |
| [29-agent-bridge.md](29-agent-bridge.md) | 把本机 coding agent 接进手机：长驻 app-server、短命 capability、审批回路、附件隔离与断线恢复 |

### 安卓原生 App 与推送

| 文件 | 内容 |
|------|------|
| [08-electron.md](08-electron.md) | Electron 桌面版打包与分发 |
| [17-desktop-widget.md](17-desktop-widget.md) | 桌面小组件：服务端接口 + Tasker Widget v2，零安卓代码（含四个配置坑）|
| [19-apk-shell.md](19-apk-shell.md) | 安卓 APK 在线壳：Capacitor server.url + GitHub Actions 云构建（含签名/前台服务权限/WebView 三缺口）|
| [21-fcm-push.md](21-fcm-push.md) | FCM 原生推送：零依赖 HTTP v1 发送器 + 双通道广播 + 不用电脑建 Firebase 项目（含九个真实坑）|
| [22-native-widgets.md](22-native-widgets.md) | 原生桌面小组件：RemoteViews 白名单陷阱 + JS→Kotlin PRNG 移植 + 情绪桥接 + 主题跟随（含 FOUC 修法）|
| [23-second-shell.md](23-second-shell.md) | 第二个原生壳：一把 keystore 签两个 app + Management API 免人工建 Firebase app + localStorage 搬家 + 应用内自更新（含密钥误报自证、缓存别缓存失败、静默 catch 藏三个月）|
| [38-shell-alarm.md](38-shell-alarm.md) | 让 AI 叫你起床：系统时钟不认铃声→壳自己当闹钟，setAlarmClock＋前台服务＋全屏通知权限 |

### 生活与好玩的

| 文件 | 内容 |
|------|------|
| [09-push-dream.md](09-push-dream.md) | 主动推送语料 & 做梦系统 & nudge 主动消息 |
| [12-shared-reading.md](12-shared-reading.md) | 共读书架：划线批注 + 共读旧对话 + 阅读动态 + 公版书上架流水线 |
| [14-moments.md](14-moments.md) | 朋友圈：动态流 + 识图评论 + 自动发圈（含事实边界教训）|
| [15-health.md](15-health.md) | 手环健康数据管线：Gadgetbridge→Health Connect→Tasker→自建 API |
| [16-life-tracking.md](16-life-tracking.md) | 生活记录三件套：每日小票 + 周期月历 + 纪念日卡（含补记历史的坑）|
| [18-idle-life.md](18-idle-life.md) | 独处时间：AI 定时醒来自选活动（含推理模型 max_tokens 坑 + 为什么不共享聊天缓存）|
| [20-weather.md](20-weather.md) | 天气感知：双源+缓存+兜底的服务端接口，三端共用（每日首条注入 + 工具 + 进入页天气行）|
| [24-tarot.md](24-tarot.md) | 把独立小工具搬进主程序：生成物 + `--check` 治数据漂移 + 历史存引用不存副本 + 给模型的暗道 + 横滑是设计竖滑是 bug |
| [33-fogged-glass-splash.md](33-fogged-glass-splash.md) | 开屏：起雾玻璃＋水波＋可擦除，三层 canvas/SVG、回雾、动画分层，真实时间测性能；第二版：CPU 波动方程＋WebGL 折射焦散的一池水 |
| [35-small-joys.md](35-small-joys.md) | 聊天里的小交互：颜文字抽屉、长按 reaction、主动开口抽奖与贴图排序 |

> **最开始的两份**：这个仓库还不存在时写的，原样留着，想先搭个最小的版本从它们开始就够。
> - [origins/memory-first-guide.md](origins/memory-first-guide.md)（2026.5.19）：给 AI 伴侣搭一个记忆库：一台免费小鸡、MCP + REST 双接口、Caddy + pm2、四个坑、记忆类型表。
> - [origins/yanji-first-guide.html](origins/yanji-first-guide.html)：言叽搭建攻略：调 API 的聊天前端放 GitHub Pages、五个坑、一条「不给 AI 删除记忆的接口」。下载后用浏览器打开看。

---

## 参考与致谢

这套系统不是凭空长出来的，一路受过很多老师的启发。列在这里，既是致谢也是给读者指路：

**维护协作**
- **ChatGPT Codex（OpenAI）**：协助仓库维护、技术审阅、文档整理，以及发布前的隐私与密钥检查。部分提交会以 `Codex <codex@openai.com>` 记录作者；由于该邮箱没有对应的公开 GitHub 账号，Codex 可能不会显示在 GitHub 的贡献者头像列表中。

**记忆架构**
- **Paramecium**（草履虫记忆架构）by [@Shitsuten](https://github.com/Shitsuten/paramecium)：L0/L1/L2 三层存档架构、FTS5 + 向量混合搜索、prompt cache 分层优化
- [lilysttail/Resurface](https://github.com/lilysttail/Resurface)（MIT）：长多会话聊天的证据检索；借了「命中一句话时把前后相邻的几句一起带上」的邻句思路（43 篇第六节），代码独立实现

**共读与批注**
- [Lumenocturne/coread](https://github.com/Lumenocturne/coread)：人机共读系统
- [Shitsuten/anno-mcp](https://github.com/Shitsuten/anno-mcp)：批注 MCP
- [EnhydrInk/tasogare](https://github.com/EnhydrInk/tasogare)：阅读动态工具与阅读时长心跳的思路（12 篇的「阅读动态」一节）

**聊天前端的机制与彩蛋**
- [ugui3u/chatnest](https://github.com/ugui3u/chatnest)（非商业使用许可）：官方风主题 tokens、流式尾随 logo、官端滚动模型、完成彩蛋
- [29-Cu/pelle-d-umore](https://github.com/29-Cu/pelle-d-umore)（CC BY 4.0）：让 AI 用视觉说话——行内文字特效 + 整屏情绪皮肤
- [29-Cu/Ruota-della-Fortuna](https://github.com/29-Cu/Ruota-della-Fortuna)（MIT）：幸运轮盘老虎机
- [Shitsuten/proactive-nudge](https://github.com/Shitsuten/proactive-nudge)：AI 主动开口的「伪用户消息注入」思路（9 篇的 nudge 一节）
- [bvsden/chunked-continuity-compaction](https://github.com/bvsden/chunked-continuity-compaction)：长对话分段压缩接续的思路
- [fishisfish0614/hervoice](https://github.com/fishisfish0614/hervoice)（MIT）：语音情绪感知的方向启发（我们最终用 STT 模型自带的情绪信号实现零成本版）
- [Cheiineeey/callhome](https://github.com/Cheiineeey/callhome)（MIT）：AI 主动来电的 dial 标记 + 未接转语音留言的设计（07 篇的「来电与语音留言」一节）
- [Anko3o/cute-chat-stickers](https://github.com/Anko3o/cute-chat-stickers)（CC BY-NC-SA 4.0）：贴图与颜文字面板的交互启发；本文仅借鉴思路，代码独立实现
- [lupipi222-lang/wake-lottery](https://github.com/lupipi222-lang/wake-lottery)（MIT）：主动开口时抽取轻量互动任务的机制参考

**语音**
- [sanqianzilanyue/ai-voice-breath-kiss-water](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water) 与[进阶篇](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water-2) by **离**：合成语音的两篇实测笔记。06 篇「表演标签」一节里「标签比台词长会把台词说两遍」的规律和数字、呼吸该怎么写、少切段、别发词表，都出自这两篇；通话中合成失败不换嗓的做法也是从上一篇学的。本文只转述结论，代码独立实现

**教程与实战经验（推特/小红书）**
- [@qichuanzz](https://x.com/qichuanzz)：手环健康数据管线教程（15 篇的起点）
- [@Velliotdonuts](https://x.com/Velliotdonuts)：SSE 流式传输教程
- [@luicethekiwi](https://x.com/luicethekiwi)：prompt 缓存命中实战经验
- 小红书 **5679688734**：Termux MCP 天气教程（20 篇的起点，我们把她的思路移植到了服务端）
- **hushuo cat**（X）：APK 在线壳路线的指点（19 篇的起点——server.url 走系统网络栈，救活了我们折戟过一次的 APK 计划）
- [@Cheneyc51436310](https://x.com/Cheneyc51436310)：双语通话界面（两个头像对望的通话页）的设计参考。早先只拿到一张流传的截图，出处找回来了，补上署名

---

> 这套方案没有银弹，需要动手搭，但搭完以后是真正属于你的东西。

## 许可

教程正文采用 [CC BY-NC 4.0](LICENSE.md)，原创代码示例采用 [MIT License](LICENSE.md)。引用项目与上游授权边界见 [第三方来源说明](THIRD_PARTY_NOTICES.md)。

准备补充教程时，请先过一遍 [参与更新与隐私检查](CONTRIBUTING.md)。
