# dsh-restart

给 DeepSeek Harness 用的**进程外重启插件**，命令行 profile 与桌面端应用都支持。

装插件、改 `cordis.patch.yml`、动 `package.json` 之后，DSH 需要重启才能生效；而重启本身又最容易出事——一个写错的 patch 行会让整棵树起不来，而"起不来"的进程没法自救。dsh-restart 把重启交给一个**独立的、不在 DSH 进程树里的控制 Agent**：

- 替你停掉旧进程，按原样命令行重新拉起；
- 盯着新进程有没有真的起来（`appReady` 回报）；
- 起不来就**回滚到上一次成功启动时的配置**再启一次；
- 把结果写成报告，交给重启后的 DSH（stderr、系统提示词、`dsh_restart_status`）。

命令行 profile 里"原样重新拉起"就是重放同一条命令行；桌面端里 harness 是应用的子进程，窗口、端口和单实例锁都归应用所有，所以那里的重启单位是**整个应用**。

## 架构

```
┌──────────────────────── DSH 进程（会被重启的那个） ────────────────────────────┐
│  dsh-restart 插件                                                             │
│   • dsh_restart / dsh_restart_status 两个模型可调用工具                        │
│   • ctx.dshRestart 服务（给别的插件用）                                        │
│   • 每次成功启动后写一份「last-good」配置快照                                   │
│   • 启动时读取上一次的重启报告 → stderr + 系统提示词 + 工具                      │
└───────────────┬───────────────────────────────────────────────────────────────┘
                │ HTTP（127.0.0.1，Bearer token）  记录 launch.json / tracked-files.json
                ▼
┌──────────────────────── 控制 Agent（独立进程，默认端口 3099）─────────────────┐
│  GET  /health    存活探测（无需鉴权）                                          │
│  GET  /status    当前受管实例、基线、最近一次报告                               │
│  POST /restart   停机 → 原样拉起 → 等 appReady 回报 → 失败则回滚重来 → 写报告   │
│  POST /ready     插件在 appReady 时回报「我起来了」                             │
│  POST /shutdown  让 Agent 自己退出                                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

## 核心能力

- **模型自助重启**：`dsh_restart` / `dsh_restart_status` 两个工具，模型自己就能重启。
- **失败自动回滚**：新进程起不来时恢复上一次成功启动的配置，再启一次。
- **报告回投**：重启结果进入新实例的 stderr、系统提示词和状态工具。
- **看门狗兜底**：Agent 死在重启空档里时，由孤儿看门狗接手拉起。
- **任务续跑 + 页面自恢复**：重启后唤醒提出请求的会话，浏览器自动刷新并弹出结果卡片。
- **侧边栏指示灯**：直连 Agent，能区分"正在重启"与"永远不会回来"。
- **桌面端支持**：重启单位是整个应用，不重放 Host 私有命令行。

## 页面

| 页面 | 内容 |
|---|---|
| [[安装]] | 命令行 profile 与桌面端的安装、卸载、版本门禁 |
| [[用法]] | 模型重启、状态查询、救火命令、其他插件接入 |
| [[工作原理]] | 重启协议、看门狗、回滚基线、报告回投、指示灯、安全边界 |
| [[配置]] | 全部配置项与状态目录结构 |
| [[故障排查]] | 常见现象与处理方式 |
| [[开发]] | 构建、测试、重新安装流程 |
| [[路线图]] | 已完成的里程碑、待办与已知取舍 |

## 快速开始

```bash
# 命令行 profile
dsh plugin --profile web add file:<PLUGINS>/dsh-restart

# 桌面端：先完全退出应用（托盘也要退），再用安装目录自带的 CLI
"<DSH_INSTALL>\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add file:<PLUGINS>/dsh-restart
```

安装后的第一次重启仍需手动完成；从那以后，所有重启都可以交给插件。

更多细节见仓库里的 [README](https://github.com/Niobium-41-nb/dsh-restart/blob/master/README.md) 与 [DESIGN.md](https://github.com/Niobium-41-nb/dsh-restart/blob/master/DESIGN.md)。
