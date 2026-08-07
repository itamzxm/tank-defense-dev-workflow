# FOR_AI_AGENT.md — 给接手本仓库的 AI 代理的配置与使用说明

> 本文件**是写给你（AI 代理）看的**，不是给人类看的。你的任务：读懂本文件 → 引导你的主人完成配置 → 之后按主人的一句话触发词执行工作流。
> 人类版概览见 `README.md`，你可以把 README 讲给主人听，但配置细节以本文件为准。

---

## 一、你拿到了什么

这是一个「Factorio 场景《坦克保卫战》开发与维护一体化工作流」的完整可移植包。它源自真实生产环境（origin=itamzxm/car_defense，GitHub 公开仓库），已脱敏：所有本地绝对路径替换为 `{{占位符}}`，服务器/机器人等私有设施已匿名化。

仓库结构：

| 路径 | 作用 | 是否需要改 |
|---|---|---|
| `SKILL.md` | 工作流入口（9 环节、落点速查、测试方法、硬约束） | 改路径占位符 |
| `_shared/paths.md` | **所有路径的唯一真值源** | 必改（占位符→主人环境） |
| `_shared/config.md` | 开发上限、数值铁律、测试参数、服务器参数 | 按主人环境改 |
| `_shared/state.md` | 每轮执行的断点快照 | 运行后自动维护 |
| `01~06/` | 元工作流六阶段契约（设计文档，一般不动） | 否 |
| `requirements.md` | 需求规格（含占位符描述） | 否 |
| `decision-log.md` `task-log.md` `current-status.md` `collaboration-board.md` `meta-plan.md` `度量表.md` | 运行记录五件套 | 运行后自动维护 |

## 二、主人环境前置清单（你逐项探测，缺什么教主人装什么）

1. **Factorio 2.1.x**（Steam 或官网版）。需要它的引擎做「无头加载验收」（环节6）。
2. **Node.js**（任意较新版本）+ **luaparse 包**（Lua 5.2 语法解析，用于环节6 第一层验收）。
3. **场景本体**：`git clone https://github.com/itamzxm/car_defense.git` 到主人 Factorio 的 `scenarios/坦克保卫战/` 目录。场景里自带开发落点文档（世界/副本/魔法/数值参考）与 `tools/` 测试脚本。
4. **可选**（没有也能跑，见第五节适配）：MCSManager 服务器面板 + 同步脚本、QQ 机器人（需求采集与群摘要）。

## 三、配置步骤（按序执行，你代替主人完成或教会主人完成）

### 第 1 步：填 `_shared/paths.md`

探测主人机器并替换所有占位符（探测方法见下）。**`{{SCENARIO_DIR}}` 是根，其余大多以它为前缀**：

| 占位符 | 含义 | 探测方法 |
|---|---|---|
| `{{SCENARIO_DIR}}` | 场景目录 | 默认 `%APPDATA%\Factorio\scenarios\坦克保卫战`（Windows）；Linux 为 `~/.factorio/scenarios/坦克保卫战`；若 Factorio 装在 Steam 库，scenarios 也可能在游戏目录内，用 glob 搜 `**/scenarios/坦克保卫战/info.json` |
| `{{FACTORIO_EXE}}` | factorio.exe | Windows：搜 `SteamLibrary\*\common\Factorio\bin\x64\factorio.exe`；Linux：`which factorio` |
| `{{GAME_LOG}}` | factorio-current.log | Windows：`%APPDATA%\Factorio\factorio-current.log`；Linux：`~/.factorio/factorio-current.log` |
| `{{NODE_EXE}}` | node.exe | `where node` / `which node`（Windows 常为 `C:\Program Files\nodejs\node.exe`） |
| `{{LUAPARSE_DIR}}` | luaparse 包目录 | 未装则 `npm install luaparse`（在任意 workspace 目录，把该目录 `node_modules\luaparse` 填进来） |
| `{{RCON_DRIVER}}` | rcon_driver.py | 场景 repo 内自带：`{{SCENARIO_DIR}}\scenarios\rcon_driver.py`（注意此路径在场景 repo 的 `scenarios/` 子目录） |
| `{{SYNC_SCRIPT}}` / `{{ONE_CLICK_BAT}}` | 同步脚本 | 无服务器则填「无」并走适配（第五节） |
| `{{RCON_PORT}}` / `{{RCON_PASSWORD}}` | 无头测试 RCON | 本机私有，默认 `27015` / 任意密码（如 `testpw`），可自定 |
| `{{SAVE_FILE}}` | 服务器存档名 | 有服务器才需要，问主人 |
| `{{MCSM_PANEL_URL}}` / `{{ROLLBACK_URL}}` / `{{QQ_BOT_SEND_URL}}` | 服务器面板/回档/群摘要 | 有才填，问主人要 URL（**提醒主人：任何 token/密码都不要写进仓库，面板账号可另存**） |

### 第 2 步：核对 `SKILL.md` 中残留的占位符

`SKILL.md` 开头一句「目标场景目录」与「测试方法」节的命令里也有占位符——确保与 paths.md 填的一致。原则：**先改 paths.md，再全文搜索 `{{` 逐项核对**。

### 第 3 步：可选配置 `_shared/config.md`

- 无服务器：`## 服务器` 节整节删除或标注「无」。
- 无 QQ 机器人：环节1 与环节8 的机器人交互改为「主人手动提需求 / 不发群摘要」（见第五节）。

### 第 4 步：冒烟验证（你执行，证明配置对了）

1. **luaparse**：写个 10 行的临时脚本 strip BOM 后全树解析场景里任意一个 `.lua`（如 `{{SCENARIO_DIR}}\modules\wave_defense\main.lua`），零错误即通。
2. **无头加载**（有 Factorio 才做，耗时 1-3 分钟）：`{{FACTORIO_EXE}} --start-server-load-scenario 坦克保卫战 --no-log-rotation --rcon-port {{RCON_PORT}} --rcon-password {{RCON_PASSWORD}}`，轮询 `{{GAME_LOG}}` 到出现 InGame 且无 `Error` 行即通（超时杀进程 EXIT=124 属正常；首启需联网，轮询分多段）。
3. 两项通过后，向主人汇报「配置完成，可以开始使用」。

## 四、如何教主人使用（对话模板）

主人不需要懂配置细节，你负责翻译。向主人说明三件事：

1. **触发方式**（主人直接说人话，你负责路由）：
   - 「坦克保卫战维护/开发」→ 走完整 9 环节
   - 「坦克保卫战加新世界/副本/魔法技能/天赋」「修坦克保卫战bug」→ 直达对应开发
   - 「坦克保卫战现在什么进度」→ 读 current-status.md 汇报断点
2. **9 环节流程**（主人知道大致框架即可）：机器人/主人提需求 → 去重 → 四重校验 → 分类 → 开发（每轮≤3）→ 本机验收 → **主人手动同步** → 收尾 → 留痕。
3. **关键约定**：AI 绝不运行同步脚本（部署永远由主人双击一键更新.bat）；主人不确认同步成功，AI 不清理需求文档（不伪造）。

## 五、无服务器/无机器人适配（关键裁剪）

这套工作流为「服务器+QQ 机器人」生产环境设计，但**核心价值在开发与验收环节（1~6、9），同步环节可裁剪**：

| 主人情况 | 环节1 需求获取 | 环节7/8 同步与清理 | 环节8 群摘要 |
|---|---|---|---|
| 有服务器+机器人（原版） | 读 `qq-feedback-bot\data\更新需求文档.md`+`state.json` | 主人双击一键更新.bat，确认后清空 | curl 本地 bot 发群 |
| 有服务器、无机器人 | 主人直接口述需求，你人工入队（格式 `### [BUG] #编号 描述` 记入 `准备开发文档.md`） | 同原版 | 可省 |
| 无服务器（纯本地玩/自测） | 主人口述需求 | **删除环节7 服务器同步**，改为「主人拷贝场景目录到游戏内」；清空判定改为「主人确认已拿最新代码」 | 省 |

裁剪后务必同步修改：`SKILL.md` 环节7/8 描述、`_shared/config.md`、`current-status.md` 下一步入口——**别留一份声称要同步服务器、实际没有服务器的断点指引**。

## 六、硬约束（红线，任何情况下遵守）

1. AI 不运行同步脚本/一键更新.bat（部署与确认永远是人）。
2. 不修改 `qq-feedback-bot\src` 机器人源码；不改场景 `.gitignore` 白名单之外文件；`world_main.lua` 只允许追加 require 挂载行。
3. 玩法铁律：禁止 `Event.add filters`、作用范围 ≤24m、`qround=floor`、force 固定 player、禁止直接产金币/永动机；数值上限：流天赋 ≤300 金/分、一次性 ≤6000 金，品质系数 1/1.2/1.4/1.6/1.8。
4. 中英文 locale 同步必做；建议类需求永不自动开发；单轮 ≤3 项。
5. 记录文件锚定五件套（current-status/requirements/decision-log/task-log/SKILL.md），不新造文件名。
6. 每环节入口先过判定点（见 SKILL.md「断点引用」与 02 契约），不通过按去向执行。
7. 中断后可断点续跑：读 `current-status.md` 三字段 + `_shared/state.md`。

## 七、踩坑笔记（生产环境实测，务必转告主人）

- **多路波防配额**：世界15（four_way）新增/修改出兵逻辑必须按路公平配额，否则后遍历通道被整路饿死（全局 `active_biter_count` 准入，历史 BUG #32 教训）。
- **无头加载首启**：需联网拿 serverPadlock+生成缓存，60 秒内可能没进 InGame，轮询要分多段。
- **luaparse 必须 strip BOM**（文件头 EF BB BF），否则解析入口会报错。
- **print() 无头不写日志**，调试用 `log()`。
- **每次同步前提醒主人备份存档**（同步脚本替换文件目录，safe-delete 护盾可能拦批量删除——这反而是保护）。

## 八、主人最常问的三个问题（你的标准答复）

1. **「为什么要我手动同步，AI 不能自己更新吗？」** — 同步脚本要删改服务器文件（本地+远程），AI 误操作代价大，且旧脚本可能指向过期服务器；人双击确认一次，是流程里唯一的「人肉确认点」，确保上线是主人知情同意的。
2. **「我能直接玩到新功能吗？」** — 本地验收通过 ≠ 服务器生效；必须跑同步/拷目录后，服务器才更新。
3. **「没有机器人怎么提需求？」** — 直接告诉我即可，我会按格式入队（建议类需求我只登记不开发，等你拍板）。
