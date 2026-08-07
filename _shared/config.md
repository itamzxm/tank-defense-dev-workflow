> 规格来源=本人19项目单源样本，高置信默认值，非普适标准

# config.md

共享配置：通用变量与参数（引用真值源=场景侧文档与脚本，AI 不质疑不替换）

## 开发上限
- 单轮自动化开发上限：3 项（BUG 优先；魔法技能+天赋桶 ≤3；新世界独占计数）
- 建议类需求永不自动开发

## 数值平衡参数（`数值平衡参考.md`）
- 公式：V=Σ(Q×P×M)（Q=品质系数 × P=数值 × M=数量级）
- 品质系数：1 / 1.2 / 1.4 / 1.6 / 1.8
- 上限：流天赋 ≤300 金/分；一次性天赋 ≤6000 金

## 玩法铁律
- 禁止 Event.add filters
- 作用范围 ≤24m（施法距离 max_range 固定 36）
- qround=floor
- force 固定 player
- 禁止直接产金币 / 永动机

## 测试参数
- Factorio 2.1.12 本机无头加载 + RCON（端口 {{RCON_PORT}} / 密码 {{RCON_PASSWORD}}）
- luaparse 5.2 全树解析（先 strip BOM）
- 无头加载超时杀掉 EXIT=124 属正常；print() 无头不写日志，用 log()

## 服务器（同步脚本 param 为权威真相源）
- MCSManager 面板：{{MCSM_PANEL_URL}}
- 存档：saves/{{SAVE_FILE}}；ReplaceFolders=comfy_panel,commands,functions,locale,maps,modules,png,utils
- 自助回档：http://{{ROLLBACK_URL}}/（POST /api/rollback{minutes}，需用户授权）
- QQ 群摘要：{{QQ_BOT_SEND_URL}}
