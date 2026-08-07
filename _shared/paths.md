> 规格来源=本人19项目单源样本，高置信默认值，非普适标准

# paths.md

共享路径：目录/文件路径锚点（全部绝对路径，引用自域调查 2026-08-08）

## 场景根
- 场景目录：`{{SCENARIO_DIR}}`
- git origin：https://github.com/itamzxm/car_defense.git（master；git 仅跟踪 8 目录+config.lua+.gitignore）

## 需求与数据
- 需求文档：`{{SCENARIO_DIR}}\qq-feedback-bot\data\更新需求文档.md`
- 权威数据：`{{SCENARIO_DIR}}\qq-feedback-bot\data\state.json`
- 群摘要：`{{SCENARIO_DIR}}\qq-feedback-bot\data\summary_last.md`
- 开发记录：`...\坦克保卫战\开发记录.md`（每日执行记录）
- 排队/待定：`...\坦克保卫战\准备开发文档.md` / `...\坦克保卫战\待定文档.md`

## 开发规范（落点真值源）
- `...\坦克保卫战\世界添加说明.md` / `副本添加说明.md` / `魔法技能增加说明.md` / `数值平衡参考.md` / `兼容审计报告.md`
- 天赋落点：`...\坦克保卫战\maps\amap\tianfu_time_skill.lua` / `tianfu_once_skill.lua` / `tianfu_trigger_skill.lua` / `tianfu.lua` / `tianfu_quality.lua`
- 世界落点：`...\坦克保卫战\maps\amap\world\worlds\world_XX_<name>.lua` + `maps\amap\world\world_main.lua`
- 副本落点：`...\坦克保卫战\maps\amap\instance\modules\<type>.lua` + `maps\amap\dungeon.lua`
- 魔法落点：`...\坦克保卫战\modules\rpg\spells.lua`
- locale：`...\坦克保卫战\locale\zh-CN\amap.cfg` / `tianfu.cfg` / `rpg.cfg` + `locale\en\` 对应文件

## 测试设施
- 本机引擎：`{{FACTORIO_EXE}}`（2.1.12）
- 游戏日志：`{{GAME_LOG}}`
- luaparse：`{{LUAPARSE_DIR}}`；node 可执行文件=`{{NODE_EXE}}`（在 PATH，域调查实测）；解析入口脚本=临时自写（strip BOM + `{luaVersion:'5.2'}`），模板见 04 契约试跑记录
- RCON：`{{RCON_DRIVER}}`
- 日志断言：`...\坦克保卫战\tools\extract_logs.py --assert`

## 测试注意事项（域调查+试跑实测）
- 无头加载首启需联网获取 serverPadlock + 生成缓存，60 秒轮询可能未达 InGame，需多段轮询（试跑实测第二段 10 秒内进入）
- 波防机制要点：`spawn_unit_group()`（modules/wave_defense/main.lua）每 60 tick 逐路整编生成，准入检查 `try_register_biter_spawn`（table.lua:99）读全局 `active_biter_count`——多路世界（four_way）须考虑公平配额，否则后遍历的通道被饿死（#32 教训）

## 同步设施（AI 不运行，用户手动）
- 同步脚本：`{{SYNC_SCRIPT}}`
- 一键更新：`{{ONE_CLICK_BAT}}`
- 发布上传：`...\scenarios\发布上传.bat`（release.py --upload，Factorio Mod Portal）；`推送github.bat`（git 同步）
