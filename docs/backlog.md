# 待办清单

状态：`待设计` → `设计中` → `落实中` → `已完成`。

流程：一次只推进一项。先在 `docs/design/` 出一份设计稿（现状、目标、数据/接口、改动点、迁移、验收、回滚），确认后再改代码。

| # | 事项 | 规模 | 依赖 | 状态 |
|---|---|---|---|---|
| 1 | 情绪系统细分 | 中 | 独立 | 待设计 |
| 2 | map 系统翻新 + 寻路 | 大 | 3 | 待设计 |
| 3 | 用户 loop / 自主 loop 切换 | 大 | 独立，建议早做 | 待设计 |
| 4 | 记忆系统 | 大 | 1、5 稳定后 | 待设计 |
| 5 | 随机事件生成器规范化 | 小–中 | 独立 | 待设计 |
| 6 | 时间观念 + 重规划 | 中–大 | 2、3 | 待设计 |
| 7 | 真实手机接入 | 大（外部） | 独立，安全先行 | 待设计 |
| 8 | 快速视觉模式 | 中 | 独立 | 待设计 |

建议顺序：**5 → 8 → 3 → 2 → 6 → 1 → 4 → 7**。先做事件和视觉两个独立项；3 是底层，越早改越省；2 依赖 tick 一致性；6 建在 map/loop 上；1 可插队；4 最大，等事件/情绪稳定后记忆才干净；7 涉及外部设备和安全，放最后或单独排期。

## 共同前置

- `tests/`：假时钟 + session 回放 + map / 事件快照。没有它，2 / 3 / 6 无法验收。
- 每项设计稿统一放 `docs/design/NN-名称.md`，写清旧数据迁移和回滚方式。
- 新配置项给默认值；读不到或类型不对时回退，不能因为少字段崩。

---

## 1. 情绪系统细分

**现状**：只有一根轴 `emotion.emotion`（0–240，中心 120），五段：低落 / 戒备 / 正常 / 高涨 / 昂扬。`body.py` 按用户言行给 ±36 以内的增减；`timers.py` 有 30/200 的锁、越界后 6 轮冷却、每小时按段位回归基线；`emotion` 工具可以 `break` 越界；`<state>` 注入当前段位的 `say` 当行为指引。

**问题**：一根轴混了“愉不愉快”和“激不激动”，表达不了“又怕又兴奋”“生气但亲近”；没有对象（对谁）、没有来源、没有短期情绪与长期心情之分；锁 + break 是补丁；段位文本固定。

**要做**：

- 改成 2–3 根轴（愉快度 / 激动度 / 亲近-戒备），或离散情绪 + 强度（喜 / 怒 / 哀 / 惧 / 羞 / 厌 / 爱）。
- 每条情绪带对象、来源（哪件事）、强度、衰减速度；`body/metabolism.json` 定义阶段和影响，代码只读数据。
- 事件、动作、记忆都能写情绪；`<state>` 渲染“最明显的两条 + 原因”。
- 旧存档迁移：老 `emotion` 映射成默认愉快度。

**验收**：同一事件能产生复合情绪；旧 character.json 可直接读；`<state>` 能说清“为什么”；drift / 锁 / 事件加减有单测。

涉及：`body/metabolism.json`、`engine/body.py`、`engine/timers.py`、`engine/events.py`、`engine/core.py`、`ui/app.py`。

## 2. map 系统翻新 + 寻路优化

**现状**：`state/world/map.json` 用地点名当主键；节点 `{risk, createdAt, updatedAt}`，边 `{a, b, seconds}` 无向；当前 27 节点 / 31 条边。`engine/worldmap.py` 的 `routes()` 是 DFS（最多 24 跳、最多 3 条、风险按 600 秒/级折价）；`active(short)` 只接受直接相邻的移动，不相邻就报错让模型逐段走；`ensure_current()` 遇到没见过的地点会自动建点；还有 `hash` / `refactoredHash` 这类 dream 迁移补丁字段。

**问题**：名称即 id，改名 / 合并就断边；没有楼层、楼栋、房间层级，全是平铺节点；边没有方向、门禁、电梯 / 楼梯、营业时间、拥挤度；DFS 节点一多就炸且无缓存；`ensure_current` 会把错别字悄悄变成新地点；路线结果没有分段说明；多跳移动要模型自己拆。

**要做**：

- schema v2：`places`（稳定 id、name、aliases、parent/region、坐标或层级、risk、tags）+ `links`（id、两端、秒数、双向/单向、方式、条件、风险增量）+ `version` + 迁移器。
- 寻路换 Dijkstra/A* + Yen k-最短路；按时间 + 风险 + 方式偏好算代价；按 map version 缓存；输出分段 legs、总时长、总风险。
- `active(short)` 支持两种模式：给目标由系统拆段（每段一个计时器），或返回“建议分几段”；地图时间偏差 > 20% 仍以地图为准。
- `ensure_current` 改成“找不到就返回建议和模糊匹配”，建点必须显式 `map(create)`；补 `rename` / `split`。
- `map` 工具输出路线细节；dream 的 merge / delete 在新 schema 上重做。

**验收**：改名 / 合并保留边；1000 节点随机图查询 < 10ms；跨三层楼的 `short` 能正确分段或给出计划；错别字不再自动生成节点；旧 map.json 迁移通过。

涉及：`engine/worldmap.py`、`engine/tools.py`、`engine/body.py`、`engine/timers.py`、`engine/dream.py`、`state/world/map.json`。

## 3. 用户 loop 与自主 loop 切换

**现状**：60 秒一个 tick；整个模型回合都持有 `LOCK`，`idle_loop` 拿不到锁就直接 `continue`——回合跑 10 分钟，这 10 分钟的 timer / 生理 / 事件结算全部延后。用户消息在回合中只能进 `QUEUED_TURNS` 排队；自主回合用 `recent_user_turn(3)` 猜“还算不算对话”；`USER_LOOP`、`REPLY_PENDING`、`TURN_BUSY`、`strategy`（sleep/active）散在各处；睡 / 醒、闹钟、维护各自判断。

**问题**：tick 会被长回合饿死；用户消息不能抢占自主回合；回合类型没有显式优先级；`recent_user_turn(3)` 是启发式；并发状态靠一把大锁，容易互相拖。

**要做**：

- 显式调度器：回合类型 = 用户 / 自主 / 事件 / 闹钟 / 维护，定义优先级、最长时长、队列和抢占规则。
- tick 线与模型线解耦：tick 每 60 秒照常结算（独立 state 锁），模型回合读一致快照；不再因为 `TURN_BUSY` 停表。
- 用户消息到达时：能取消就取消自主回合，不能就限时收尾（例如 60 秒）再跑用户回合；界面显示“排队中”。
- 睡 / 醒、维护、事件统一走调度器；`recent_user_turn` 换成显式会话状态。

**验收**：5 分钟的模型回合中，90 秒的 timer 仍能在 2 秒内触发；用户消息在自主回合中最多等一个短上限；睡着的角色不会被自主 loop 叫醒；压测无死锁、无重复回合。

涉及：`engine/server.py`、`engine/timers.py`、`engine/maintain.py`、`engine/events.py`、`ui/app.py`。

## 4. 优化记忆系统

**现状**：切片 240 条、块 7 条，`MEMORY.md` 只有两百来字节；检索是单次向量查询（最近 500 字做 query），`topK 6` 切片 + `3` 块，带相似度地板、边际和“看过了”惩罚；升格阈值是“切片被召回 ≥ 5 次且贡献 ≥ 5000 字 → 块；块召回 ≥ 30 次且 ≥ 2 来源 → MEMORY；≥ 3 个独立事件 → PERSONA”。没有评估集。

**问题**：块几乎不升格、长期记忆很薄；切片会重复；只有向量相似度，没有实体 / 关键词 / 时间加权；没有遗忘、矛盾消解、来源引用；USER.md 只常驻不参与检索；检索 query 只看最近输入，不会从 state / 计划里补线索；效果好坏了没人知道。

**要做**：

- 数据模型：episode / fact / entity / relation / preference 分开；每条带 entities、时间、来源、置信度、重要度、访问记录。
- 检索：dense + 关键词 / 实体混合，分数 = 相似度 + 时间衰减 + 重要度 + 使用反馈；MMR 去重；按类型分配预算；注入时带“什么时候、从哪来”的一句话引用。
- 巩固：近重复合并、矛盾检测、实体归并、遗忘曲线；dream 流水线加重审；`USER.md` 纳入检索或明确只常驻。
- 评估：固定一组 query → 期望记忆，跑 precision@k / 召回率；reindex 增量化和耗时指标。

**验收**：黄金集里至少 90% 的 query 能召回目标记忆；重复切片降到阈值以下；上下文里记忆块不超预算；reindex 有耗时和失败报告。

涉及：`model/memory_store.py`、`engine/recall.py`、`engine/slice.py`、`engine/block.py`、`engine/promote.py`、`engine/dream.py`、`engine/maintain.py`、`ConsciousnessRealm/embedding/`。

## 5. 随机事件生成器规范化

**现状**：每 tick 1% 触发、30 分钟冷却、有未完成事件时不生成；两次生成尝试；只校验“字段齐全 + condition 有多方向标记”；上下文 = 人格 + 世界观 + state + 最近 10 条言行 + 计划 + 最近 8 个事件标题；`temperature 0.8`、thinking 关闭；产出直接进 `agenda.json`。

**问题**（案例：2026-11-29 08:05 的 `ev-95910727`“电视里爬出的人”）：

- 没有世界观硬校验：写实都市里生成“电视里爬出湿人”。
- 24 小时不重复只是提示词，且只传标题：57 分钟内先“电视里钻出猫”、再“电视里爬出人”。
- 最近言行里的电视画面权重过高，生成器顺着写。
- 奖励 / 物品没有上限，NPC 和事件线没有收尾。
- 没有事件流水、标签、成功率 / 重复率指标。

**要做**：

- 定义事件 JSON schema + 硬校验器：结构、数值上限、至少两种真实不同的处理方向、地点 / 时间 / 风险合理性、世界观规则（LOREBOOK 没写超自然就拒绝超自然）、NPC / 物品连续性。
- 重复检测结构化：最近 24 小时事件的 tags / motifs / entities / verbs / 地点 / 道具做集合比对，生成后命中就重试；传给生成器的不能只有标题，要带 scene / opening。
- 生成参数：降 temperature 或开 thinking；system 里显式写“本世界规则”和“禁用意象”。
- 事件日志：id、tags、来源上下文、生成次数、失败原因、解决方式、是否遗留；结束后清理未收尾的 NPC / 物品。
- 指标：首次生成成功率、24h 重复率、跑出世界观率、平均解决率。

**验收**：重放 24 小时种子事件，同核心意象 0 次；写实世界超自然事件 0 次；JSON 首次成功率 ≥ 90%；每个事件都能被解决或按 penalty 收尾，不留悬空 NPC。

涉及：`engine/events.py`、`engine/body.py`、`ConsciousnessRealm/LOREBOOK.md`、`ConsciousnessRealm/plan/agenda.json`、`engine/dream.py`。

## 6. 重规划动作规划能力，明确时间观念

**现状**：`AGENT.md` 有一张动作时长表（2–6 秒到 40–90 分钟），`active.seconds` 必填，`short` 上限 120 秒；`short` 跨地点以地图时间为准（差 > 20% 按地图）；计时器回执写剩余时间和完成时刻；`<state>` 有“当前时间 / 距上一次行动 / 闹钟剩余”。但 `plan` 的步骤只有标题、状态、fallback，没有时长、开始 / 截止、地点；`<plan>` 只对随机事件显示“剩余”；`stepWindow=1`，一次只推进最近一步。

**问题**：

- 时间观念只到“这一拍多久”，没有“今天几点要做什么、做完几点、来不来得及”。
- 计划步骤不携带时间，算不了“10 点前能不能到”，也不会因为迟到自动重规划。
- 睡一觉或长回合后，错过的截止时间不会浮出来；`long/event` 只有 `end`，没有里程碑。
- 两件事撞时间、地点冲突没人检测；模型习惯“先做一拍再看”，多步计划容易漂。

**要做**：

- `plan` schema v2：每步带 `estimateSeconds`、`dueAt`、`location`、`dependsOn`；目标带 `dueAt` / `window` / `priority`。
- 时间预算视图：`<plan>` 显示“现在 / 下一件几点 / 预计做完几点 / 冲突”；递交动作回执带“预计完成时刻”。
- 重规划触发：到点回执、截止错过、事件插入、用户打断、地点变化 → 给 `[WARN]` 和重排提示；逾期步骤自动标记。
- `plan` 工具补 `check` / `replan` / `deadline`；`active(long/event)` 支持里程碑。
- 硬截止概念：有约、有人的事，错过要写清代价。

**验收**：09:55 开始一件 15 分钟的事、10:00 有约，能提前警告并给出两种改法；`<plan>` 能看到每步预计和截止；睡醒后错过的事会浮出来；重放一天不出现“有约还在磨蹭”。

涉及：`function/plan/plan.py`、`engine/core.py`、`engine/body.py`、`engine/timers.py`、`ConsciousnessRealm/AGENT.md`。

## 7. 真实手机接入

**现状**：手机完全在本地：`state/phone/{chat,moments,diary}.jsonl` + `state.json` + `media/`；`engine/phone.py` 提供 `append_incoming` / `send` / `publish` / `toggle_like`；界面通信设备通过 `/phone/*` 端点发消息。和真实设备没有任何连接。

**问题**：现在的“手机”只是界面里的一个页面。真短信、通知、来电、相册进不来，她的消息也出不去；没有设备身份、去重、离线补同步、权限和隐私边界。

**要做（先定通道）**：

- 通道候选：Android 伴侣 App（NotificationListener / SMS 权限 + relay）；ADB over Wi-Fi；IM 机器人（QQ / Telegram）；短信网关（Twilio）。
- 桥接层：独立 `bridge/` 进程，token 鉴权的本地 HTTP，或直接调 `engine/phone.py`；远端走 Tailscale / WireGuard，不暴露公网。
- 数据模型：chat 行加 `source`、`external_id`、`device`、`status`；`state.json` 按设备记已读游标；按 `external_id` 去重。
- 能力：真消息进出、图片下载、通知过滤（哪些配进模型）、未接来电 / 日程、离线补同步、限流、审计日志。
- 隐私：应用 / 联系人白名单；敏感内容不进 session；密钥不入明文。

**验收**：真机短信 2 秒内出现在通信设备；回复能发回；重复消息只显示一次；断网重连能补；图片可看；默认关闭，显式开启。

涉及：`engine/phone.py`、`engine/server.py`、`state/phone/`、新建 `bridge/`、配置。

## 8. 快速视觉模式

**现状**：唯一的图像是外观图。`core.appearance_message()` 每轮返回本地路径，`file_api.clean_messages` 按 sha1 上传换成 `file_id`，缓存在 `state/file/hash.json`。没有“截当前界面”的能力；模型要看屏幕，只能等用户发图或额外走一轮工具。

**问题**：视觉信息要么没有，要么单独占一轮请求；截图内容每帧都不同，走文件缓存会每轮上传新图，延迟和存储都不划算；截图也不该进 session。

**要做**：

- 上下文组装时按配置截一张“指定界面”（窗口标题 / Qt 页面 / 屏幕区域），压成 JPEG（宽度上限、质量 ~70），作为本轮临时 image part。
- 传输：先验证当前 API 是否接受 inline base64；不行就短时效上传、禁用 hash 复用，绝不落 session。
- 采集端二选一：引擎侧 `mss` / `PIL.ImageGrab` 按窗口标题抓（简单），或 UI 侧 `QWidget.grab()` 经本地端点回传（能精确指定页面）。
- 开关与频率：`harness.vision.fast.{enabled, source, maxWidth, quality, onlyUserLoop}`；同一轮工具循环复用同一张；关闭时零开销。
- 隐私：默认只截本应用窗口 / 指定区域；不写盘、不进 session / 日志；一键关闭。

**验收**：每轮最多一张、工具循环内不重复截；session 没有截图记录；p95 组装延迟增加 < 150ms；关闭时零采集；模型能回答“现在界面上是什么”。

涉及：`engine/core.py`、`engine/file_api.py`、`engine/modelio.py`、`ui/app.py`、`state/Philosophical.json`。
