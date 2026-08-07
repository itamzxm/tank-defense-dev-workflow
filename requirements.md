> 规格来源=本人19项目单源样本，高置信默认值，非普适标准

# requirements.md

需求规格：目标、边界、验收标准

## 任务名称
「坦克保卫战」Factorio 场景（`{{SCENARIO_DIR}}`）的开发与维护一体化工作流：反馈需求→去重合并→四重校验→可行性分类→实际开发（≤3 项）→本机 headless 三层验收→用户手动同步上线→清空需求与留痕，覆盖每日 21:00 自动化任务与手动开发（新世界/副本/魔法技能/天赋）两条入口。

## 真实场景
运营多人 Factorio 坦克保卫战服务器（MCSManager 面板 `{{MCSM_PANEL_URL}}`，存档 `saves/{{SAVE_FILE}}`），玩家经 QQ 群机器人（`qq-feedback-bot`，每晚 22:00 生成需求文档）提交 BUG/新功能需求。需要可被 AI 反复执行的工作流维持「反馈→开发→测试→同步→留痕」闭环。触发条件：① 每日 21:00 自动化任务（读取需求文档，空壳则跳过收尾）；② 用户手动开发/维护请求（新世界/副本/魔法技能/修 BUG/调数值）。

## 输入来源
- 已审批需求：`qq-feedback-bot\data\更新需求文档.md`（22:00 机器人自动追加）+ `qq-feedback-bot\data\state.json`（approved 项，损坏恢复用）；
- 历史与排队：`开发记录.md`、`准备开发文档.md`、`待定文档.md`；
- 开发规范：`世界添加说明.md` / `副本添加说明.md` / `魔法技能增加说明.md` / `数值平衡参考.md`；
- 测试设施：本机 factorio.exe（2.1.12 无头加载 + RCON {{RCON_PORT}}）、luaparse 5.2、`scenarios\rcon_driver.py`；
- 同步设施：`scenarios\factorio_sync.ps1` + `一键更新.bat`（用户手动执行，脚本 param 为权威真相源）。

## 输出物
- 工作流五件套：`SKILL.md`、`current-status.md`（断点三字段）、`requirements.md`、`task-log.md`、`decision-log.md`；
- 场景侧留痕（目标文件）：`开发记录.md`（当日执行记录）、`准备开发文档.md`（排队增删）、`待定文档.md`（待定增删）、`qq-feedback-bot\data\更新需求文档.md`（清空壳）、`state.json`（items 物理删除）、`qq-feedback-bot\data\summary_last.md`（群摘要）。

## 验收标准
1. 从 `更新需求文档.md` 取至少 1 条真实已审批需求，单次会话跑通「去重→四重校验→开发（落点+行为+核验三要素齐备）→本机 headless 三层验收（luaparse 5.2 全树解析零错误 + 无头加载至 InGame 日志零 Error）→同步指引（明示一键更新.bat 由用户执行）」全链，总耗时 ≤ 60 分钟；
2. `current-status.md` 断点三字段（当前步/已完成交付物/下一步入口）全程有值且随环节推进；中断后从断点续跑可完成剩余环节；
3. 开发项记录按既有格式写入 `开发记录.md`（`## YYYY-MM-DD 执行记录` + 落点/行为/核验三行），中英文 locale（zh-CN + en）同步更新无遗漏；
4. 自动化执行遵守硬约束：单轮开发 ≤3 项、四重校验拦截结果留痕于 `task-log.md`、AI 不运行同步脚本只出用户指引、已处理条目同步后清空且 `state.json` items 物理删除；
5. 全程无新增外联：除机器人既有 HTTP 回调与用户手动执行的同步外，AI 执行阶段不调用任何新 API/网络服务。

## 已知约束
- AI 不运行 `factorio_sync.ps1` / `一键更新.bat`（部署由用户手动执行）；脚本 param 是服务器权威真相源；
- 不修改 `qq-feedback-bot\src` 机器人源码、不修改场景 `.gitignore` 白名单之外文件；不改共享框架基础设施文件（world_main.lua 仅允许追加 require 挂载行）；
- 玩法铁律：禁止 Event.add filters、作用范围 ≤24m、qround=floor、force 固定 player、禁止直接产金币/永动机；数值遵循 `数值平衡参考.md` 公式与上限；
- 中英文 locale 同步必做；建议类需求永不自动开发；每轮自动化最多 3 项；
- 工作流自身文件锚定五件套，不新造文件名；`_shared/` 仅存共享配置；
- 盲区标注头措辞逐字保留：`> 规格来源=本人19项目单源样本，高置信默认值，非普适标准`。
