# 坦克保卫战开发维护工作流（Tank Defense Dev Workflow）

Factorio 场景《坦克保卫战》的开发与维护一体化工作流，可被 AI 反复执行：**需求 → 去重 → 四重校验 → 分类 → 开发（每轮≤3 项）→ 本机 headless 三层验收 → 手动同步上线 → 收尾留痕**，全流程 9 环节闭环，支持断点续跑。

场景本体（Factorio 场景代码）：<https://github.com/itamzxm/car_defense>

## 这是什么

本仓库是「怎么开发/维护坦克保卫战」的**方法论 + 执行引擎**，不是游戏本身。配套场景仓库 [car_defense](https://github.com/itamzxm/car_defense) 才是游戏代码。二者关系：本仓库教 AI 如何干活，场景仓库是干活的对象。

适用对象：
- 运营《坦克保卫战》多人服务器、有玩家反馈需求的服主
- 想在本地自测开发、单人体验的玩家（见适配说明）
- 想学习「用工作流管项目」的 AI 使用者

## 快速开始（3 步）

1. **准备环境**：Factorio 2.1.x + Node.js（`npm install luaparse`）
2. **克隆场景**：`git clone https://github.com/itamzxm/car_defense.git "%APPDATA%\Factorio\scenarios\坦克保卫战"`
3. **把本仓库交给 AI**：把整个文件夹给 AI（或挂为技能），AI 会读取 `FOR_AI_AGENT.md` 引导你完成配置（改 `_shared/paths.md` 里的路径占位符即可，全部路径集中在一个文件）

## 使用方式

直接对 AI 说人话：

| 你说 | AI 做什么 |
|---|---|
| 「坦克保卫战维护/开发」 | 走完整 9 环节工作流 |
| 「加一个新世界/副本/魔法技能/天赋」 | 按落点模式直达开发 |
| 「修坦克保卫战 bug XX」 | 定位根因 → 修复 → 验收 → 指引你同步 |
| 「现在什么进度」 | 汇报断点状态 |

## 仓库结构

```
├── SKILL.md                  # 工作流入口：9 环节、落点速查、测试方法、硬约束
├── FOR_AI_AGENT.md           # ★ 给 AI 的配置与使用说明（AI 读它来教你配置）
├── README.md                 # 本文件
├── requirements.md           # 需求规格
├── current-status.md         # 断点状态（运行中自动维护）
├── decision-log.md           # 决策记录
├── task-log.md               # 任务日志
├── collaboration-board.md    # 协作待办
├── meta-plan.md / 度量表.md   # 元信息
├── 01~06/                    # 六阶段设计契约（设计文档）
└── _shared/                  # paths.md（路径真值源）/ config.md（参数）/ state.md（断点快照）
```

## 需要你具备的

- **必备**：Factorio（用于无头加载验收）、Node.js+luaparse（语法解析）
- **可选**：MCSManager 服务器面板 + 同步脚本、QQ 反馈机器人（没有也能用，见 `FOR_AI_AGENT.md` 第五节适配）

## 重要约定

- **AI 不运行同步脚本**——部署永远由你手动执行（双击 `一键更新.bat` 或拷贝目录），这是刻意的「人肉确认点」
- 每轮最多开发 3 项，BUG 优先；建议类需求永不自动开发
- 中断随时可续：AI 读 `current-status.md` 即可从断点继续

## 来源与许可

本工作流由 [元工作流](https://github.com/itamzxm/) 方法论生成，已在真实生产环境试跑验证（真实 Bug 修复 + 三层验收）。场景代码遵循其上游仓库 [car_defense](https://github.com/itamzxm/car_defense) 的许可。
