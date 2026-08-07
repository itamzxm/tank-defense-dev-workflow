---
name: tank-defense-dev
version: 1.0.0
description: Factorio 场景《坦克保卫战》开发与维护一体化工作流：QQ 反馈需求→去重合并→四重校验→可行性分类→开发(≤3项)→本机 headless 三层验收→用户手动同步上线→清空留痕。覆盖每日 21:00 自动化任务与手动开发（新世界/副本/魔法技能/天赋/修BUG/调数值）两条入口。触发场景：用户提及坦克保卫战场景的开发、维护、需求处理、加新世界/副本/魔法技能、修 BUG、同步上线。
triggers:
  - 坦克保卫战开发
  - 坦克保卫战维护
  - 处理坦克保卫战需求
  - 坦克保卫战更新需求
  - 加新世界
  - 加副本
  - 加魔法技能
  - 修坦克保卫战bug
---

> 规格来源=本人19项目单源样本，高置信默认值，非普适标准

# SKILL.md — 坦克保卫战开发维护工作流

技能入口：工作流用法与阶段导航。目标场景目录：`{{SCENARIO_DIR}}`（git 仓库，origin=itamzxm/car_defense）。

## 执行入口（9 环节，串行）

按 02_流程架构_流程设计图.md 的环节顺序执行，每环节完成即推进 current-status.md 断点：

1. **需求获取与源有效性判定**：读 `qq-feedback-bot\data\更新需求文档.md` + `state.json`（approved 项）。正常（含 `### [类型] #编号` 块）→ 环节2；空壳 → 直接收尾留痕（环节9）；损坏 → 从 state.json approved 恢复 → 环节2。
2. **同源需求去重合并**：同功能点/同 BUG/同名天赋合并为 1 项；同名天赋但现象不同不合并；同步关联清理 `待定文档.md` 同 BUG 条目。
3. **四重校验**：拦截 已有功能/无关/颠覆底层/新增实体 四项，全部计数为 0 才进入环节4；拦截项写入 `待定文档.md` 并汇报用户。
4. **可行性分类**：「可一气呵成实现、失败可隔离、不破坏他功能」→ `准备开发文档.md` 排队；其余 → `待定文档.md`（附原因）；建议类永不自动开发。
5. **实际开发（≤3 项）**：BUG 优先，魔法技能+天赋桶 ≤3，新世界独占。每项按落点模式开发（见下），产出「落点+行为+核验」三要素写入 `开发记录.md`。**注意：本环节由主代理承担并可用子代理串行，子代理回传 JSON。**
6. **本机 headless 三层验收**（见「测试方法」）：luaparse 5.2 全树零错误 + 无头加载至 InGame 日志零 Error +（可选）RCON 玩法验收。结果记录 `task-log.md`。
7. **同步指引与执行**：向用户输出同步指引（双击 `一键更新.bat`），**AI 不运行同步脚本**；用户确认同步成功后进入环节8。
8. **收尾清理**：`更新需求文档.md` 重置初始空壳（保留头部说明块）；`state.json` items 已处理项物理删除（generatedIds/seq 保留）；写 `summary_last.md` 群摘要（`curl {{QQ_BOT_SEND_URL}}`，file 必须相对路径）。
9. **留痕与断点推进**：`开发记录.md` 追加当日节（`## YYYY-MM-DD 执行记录`）；`task-log.md` 追加；`current-status.md` 断点推进。

## 断点引用

执行任何时刻中断后，读本项目 `current-status.md` 的「当前步/已完成交付物/下一步入口」三字段续跑；`_shared\state.md` 为跨环节共享状态快照。每环节入口先判定点（02 契约字段2），不通过按去向执行。

## 落点模式速查（环节5 使用）

| 开发类型 | 落点文件（全部中英文 locale 同步） |
|---|---|
| 新世界 | `maps\amap\world\worlds\world_XX_<name>.lua`（World.register，26 字段）+ `world_main.lua` 顶部追加 require（唯一挂载点）+ `locale\zh-CN\amap.cfg`+`locale\en\amap.cfg`（world_name_XX / world_name_info_XX，`[icw]` 之前）；编号跳过 4/5，递增不复用 |
| 新副本 | `maps\amap\instance\modules\<type>.lua`（Instance.register，display_name_key+difficulty_settings{easy/normal/hard}）+ `maps\amap\dungeon.lua` 顶部 require + `amap.cfg`(zh/en) |
| 新魔法技能 | `modules\rpg\spells.lua` 5 处（conjure_items 注册/itam_spell 登记/施法函数/handlers 登记/projectile_types）+ `locale\zh-CN\rpg.cfg`+`locale\en\rpg.cfg`（`[spells]` 段）；作用范围 ≤24m、force 固定 player |
| 新天赋 | time-skill→`maps\amap\tianfu_time_skill.lua`（函数+time_skills 登记+Public 导出）；once→`tianfu_once_skill.lua`；trigger→`tianfu_trigger_skill.lua`；分类图标→`tianfu.lua`；品质缩放→`tianfu_quality.lua`（DISPLAY 登记）；locale→`tianfu.cfg`(zh/en)（`xxx`/`xxx_tip`/`xxx_over`）；RPG 写属性→`rpgtable.get('rpg_t')[i].field=...`（once 后 `rpgtable.update_player_stats(player)`） |

波防机制要点（#32 教训固化）：`modules\wave_defense\main.lua` `spawn_unit_group()` 每 60 tick 按 `spawn_positions` 顺序逐路整编生成，每只虫准入检查 `try_register_biter_spawn`（`modules\wave_defense\table.lua:99`）读**全局** `active_biter_count`——多路世界（four_way=世界15）新增/修改出兵逻辑时必须按路公平配额，否则后遍历通道被整路饿死（表现为某两条通道固定不刷虫）。

## 测试方法（环节6 使用）

- **luaparse 5.2 全树解析**：node（`{{NODE_EXE}}`）调用 `{{LUAPARSE_DIR}}`（先 strip BOM，传 `{luaVersion:'5.2'}`）；解析入口脚本可临时自写（模板见 _shared/paths.md 注释）；
- **无头加载**：`{{FACTORIO_EXE}} --start-server-load-scenario 坦克保卫战 --no-log-rotation --rcon-port {{RCON_PORT}} --rcon-password {{RCON_PASSWORD}}`，到 InGame 且日志（`{{GAME_LOG}}`）无 Error = 通过；超时杀掉 EXIT=124 属正常；**首启需联网获取 serverPadlock+生成缓存，轮询需多段（第二段 10 秒内进入）**；
- **RCON 玩法验收（可选）**：`scenarios\rcon_driver.py`（127.0.0.1:{{RCON_PORT}}/{{RCON_PASSWORD}}）；纯数据/配置小改动只需 luaparse+目测；
- 日志断言工具：`tools\extract_logs.py --assert`。

## 硬约束（红线，违反即停）

1. **AI 不运行同步脚本**：`factorio_sync.ps1` / `一键更新.bat` 由用户手动执行（safe-delete 护盾 fail-closed）；脚本 param 是服务器权威真相源，不质疑不替换；
2. **不修改** `qq-feedback-bot\src` 机器人源码；不改场景 `.gitignore` 白名单之外文件；不改共享框架基础设施（world_main.lua 仅允许追加 require 挂载行）；
3. **玩法铁律**：禁止 Event.add filters、作用范围 ≤24m、qround=floor、force 固定 player、禁止直接产金币/永动机；数值遵循 `数值平衡参考.md`（V=Σ(Q×P×M)，流天赋≤300金/分、一次性≤6000金，品质系数 1/1.2/1.4/1.6/1.8）；
4. **中英文 locale 同步必做**；建议类永不自动开发；单轮自动化 ≤3 项；
5. 工作流自身文件锚定五件套（`current-status.md`/`requirements.md`/`decision-log.md`/`task-log.md`/`SKILL.md`），不新造文件名；`_shared\` 仅存共享配置；
6. 全程不新增外联（除机器人既有 HTTP 回调与用户手动同步）。

## 角色分工

| 角色 | 职责 | 交接点 |
|---|---|---|
| 需求机器人（QQ bot） | 每晚 22:00 生成 `更新需求文档.md`、维护 `state.json` approved 项 | 需求文档落盘 → 交接开发者（环节2） |
| 开发者（AI 主/子代理） | 环节1~5：源判定/去重/四重校验/分类/开发 | 开发三要素入 `开发记录.md` → 交接测试者 |
| 测试者（AI） | 环节6：headless 三层验收 | 测试结果入 `task-log.md` → 交接用户 |
| 同步执行者（用户） | 环节7：双击 `一键更新.bat` 并确认 | 确认结果 → 交接开发者收尾 |
| 记录员（AI） | 环节8~9：收尾清理 + 留痕 + 断点推进 | 断点推进 → 本轮结束 |
