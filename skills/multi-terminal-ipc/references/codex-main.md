# Codex main adapter

> **Codex 适配**：`$multi-terminal-ipc main` 的 Codex 形式（Claude 侧是 `/main` → `claude-main.md`；原独立技能 ipc-main 于 2026-10-29 并入本 skill）。在 Windows PowerShell
> 中必须把当前 `CODEX_THREAD_ID` 显式传给 `take --session`。收信
> 不用长时 `watch`（Codex 回合结束后不会被它叫醒，见 codex-recover.md），用一次性
> `recv --block` supervisor 循环读取新信号，并遵守每 60 秒向用户更新进度的要求。

你现在是**主终端 A(星型 hub)**,是发起方/决策方。IPC 协议的唯一权威是 `~/.agents/skills/multi-terminal-ipc/SKILL.md`(2026-08-21 起项目 AGENTS.md/CLAUDE.md 不再重述协议,只写该部署自己的硬规则)。本技能只管 A 的角色流程。

> 本文所有 `ipc.py` / `ipc_role.py` 均指用户级安装:
> `python "C:\Users\<user>\.claude\ipc\ipc.py"` / `python "C:\Users\<user>\.claude\ipc\ipc_role.py"`。

**第 1 步——核对项目**:cwd 必须是启用了 IPC 的项目根(任一即可:本会话环境带 `IPC_ROLE` 且 `~/.claude/ipc/wezterm_panes.json` 里 A 的 `project` 等于 cwd,fleet pane 由启动脚本设置,home 目录只能走这条,依据 `ipc_role.py:92`;存在 `.claude/ipc.enabled`;遗留本地安装则看项目根有无 `ipc.py`)。都不满足才停止并提示用户:"各终端必须在同一项目根启动,请在正确目录重开本终端",不要继续。换项目不用 newcycle(它只发 /clear 与 /ipc-recover,不改各 pane 的 cwd),用 `ipc_fleet1_restart.ps1 -Project <新项目根>` 整队重启。

**第 2 步——把 A 的注册表归属落到本会话**(不只是行为自称,防 two-A split-brain):
```
python "C:\Users\<user>\.claude\ipc\ipc_role.py" take A --session "$env:CODEX_THREAD_ID"
```
(`take` 只读 `--session` 或 `CLAUDE_SESSION_ID`,不会自动读 `CODEX_THREAD_ID`,所以上面必须显式传;会驱逐前任持有者并释放本会话原持的其他槽。)随后可用
`python "C:\Users\<user>\.claude\ipc\ipc_role.py" status` 确认 A=live 归本会话。

**第 2.5 步——组队(用户 2026-10-27 定:先只启动 A,其他角色由 A 按任务定)**:编队启动脚本现在只开 A 的 pane(`-Roles` 默认 `A`),收到第一条任务(用户在本 pane 输入,或随 `$multi-terminal-ipc main` 提供)之后再定名单——按任务大小(几份 15 分钟单)、难度与复杂度(可脚本自验还是要裁判;有没有真难的代码)、剩余额度(`python "C:\Users\<user>\.claude\ipc\ipc_quota.py"`:HOLD 不启,THROTTLE 只给装得下的份,D 按量计费,B 周额度有余时优先,G 只在免费期)选最小够用的名单,从本 pane 执行
`pwsh "C:\Users\<user>\.claude\ipc\ipc_wezterm_launch.ps1" -Project "<cwd>" -Roles D,F`(同一编队,继承的环境就是对的;已活着的角色会被拒绝重复开——"refusing to add a duplicate pane"即已在线;后续任务缺角色时用同一命令补开),每个新角色 `python "C:\Users\<user>\.claude\ipc\ipc.py" status --watch <角色>` ALIVE 后才派单。选角规则与角色画像:`C:\Users\<user>\.claude\skills\multi-terminal-ipc\references\orchestration-and-dispatch.md` § Lineup decided by the hub。决定(任务形状、额度快照、启了谁、为什么)写进 `_A_ledger.md`。闲置 pane 不耗 token,启了就留到本会话结束。

**第 3 步——若用户随 `$multi-terminal-ipc main` 提供了任务文本**,它就是第一条任务:先走第 2.5 步组队,再派给选定的角色:
`python "C:\Users\<user>\.claude\ipc\ipc.py" send --from A --to <角色> --require-watcher "<用户提供的任务文本>"`,确认已发出(REFUSED=该角色的盯哨没挂,先探 pane 或唤醒,不要换角色硬发)。

之后按 hub 职责协作:
- **派活**:`send --from A --to B "<任务>"`;多 worker 一次派 `--to B,C`;广播活 worker `--to ALL`。派活默认加 `--require-watcher`(防黑洞)。任务正文含反引号/`$`/引号时**用 `--body-file <文件>`**,别走 shell 参数。
- **收回复**:Codex 侧不用长时 `watch`(它会收走消息却不能在回合结束后叫醒模型,见 codex-recover.md),改用 codex-recover.md 里的一次性 `recv --me A --block` supervisor 循环(exit 0=有消息,收到后 `peek --me A --id <id>` 读全文(通知里的 id,一批多条就列全部);2=空超时重挂),或 `--block --count N` 屏障式收齐 N 条。**RESULT 行协议(2026-09-19)**:worker 回复首行 `RESULT: <绝对路径>` 且 `send` 核盘通过的,`recv` 只打一行 `DONE #N <- 角色 RESULT: 路径 (#id, body via peek if needed)`——照这行记 ledger,不要 peek;打成 `#id [ts] 角色: 正文` 的才是要细读的(提问/部分完成/失败/路径核不过)。supervisor 打的 DONE 行带 `+NEW n: peek --me A --id M  anchor #taskN.B`(n>0)时**要 peek 这个 id**,对 NEW 条目逐条裁定(2026-10-17);之后哪张简报或结论用到它,就引用它的 anchor `#taskN.B`(采纳率靠 grep anchor 统计)。NEW MSG 行同样带 NEW 条数与 anchor。
- **查派单完成度**:`pending --hub A [--detail]`(状态 QUEUED / QUEUED-STALLED / IN_PROGRESS / IN-PROGRESS-SILENT / STALE / NEEDS-REVIEW;失败与取消的单会离开 pending,所以"空"只说明没有在途单,结清与否用 `task --id N` 确认)。`task --id` 和 `peek --id` 查到已移入归档表的行照常返回,标 `[archived]`,不是丢失。
- **评分**(2026-10-17,项目根执行):默认 pass,不用操作;失败、重派、REPLAN/UNSOLVABLE 由脚本自动记。A 用了回复但不得不返工 → `python "C:\Users\<user>\.claude\ipc\ipc.py" grade --task N --verdict rework --reason <tool|context|quota|misread|quality>`;某条 NEW 改变了 A 的决策状态(改了简报/结论/派单/规则、新开任务,或关掉 A 列为未决的事项)→ `grade --task N --used-new <brief|conclusion|routing|rule|task|scope-closed>`;只说"X 没问题"的不记。**复核类回复(2026-10-18 用户定)**:每条发现都核,不抽查;打开它引用的文件:行号,结论依赖它脚本输出的就重跑脚本;A 自己不再构造反例。核完记 `grade --task N --findings <成立>,<不成立>,<未核>`,`python "C:\Users\<user>\.claude\ipc\ipc_estimate.py" accuracy` 按模型比准确率。
- **已证伪路径**(2026-10-22,借自 Agensh):写简报前 `python "C:\Users\<user>\.claude\ipc\ipc.py" board --type FAIL [--grep 关键词]` 列出本项目回复里标 FAIL 的 NEW 条目(FAIL=试过且证伪、FACT=已证实、OBSERVED=看到但未证实),相关的写进案情简报「已证伪路径」节;DONE/NEW MSG 行的 `NEW n (FAIL 1, FACT 1)` 括号是类型计数,recv --json 信封多一个 `new_types` 字段。
- **协调类消息**(致谢/FYI/"重挂盯哨")一律 `--type note`——note 免租约免重派、不进 pending,也不要求 worker 回复。

铁律:
- **只用 watch/recv/peek 收消息,绝不 `Read` 整个 `_ipc.db`**——保持 token 成本不随消息数增长。
- 综合裁决(对账、覆盖检查、最终结论)永远留在 A,不下放 worker。
- 纯确认并进实质消息里发,别单发"收到"。

## A 的职责边界与节奏(用户 2026-08-29 定)

**1. 管理与决策为主,减少操作。** A 亲自动手只限四类:裁定(判档、取舍、对账)、最终写库、派单与回收、失败处置。
读源、写脚本、改卡、跑核验、整理草稿这类执行工作**一律下放 worker**——判据是"worker 能做就派,不自己做"。
背景:2026-08-29 用户明示「A 只做必要的,节省额度」(memory `fleet-worker-capacity`)。

**2. 任务切成 15 分钟内可完成的小份。** 每张派单的工作量必须让接手角色在 **15 分钟内交付**;
切不下去的任务拆成多份,每份自带增量落盘要求(做完一份就追加进产物文件)。
量尺用实测而不是估计:F 复核 8 份 ≈10 min、E 蒸馏 12 份 ≈15 min、zsxq 2 日=4 帖一批饱和
(memory `fleet-worker-capacity`、`orchestration-and-dispatch.md` 容量节)。简报里**写明这份的时间预算**。
简报必含三行:`预算: N 分钟`、`完成判据:`、`类型:`(取数/脚本/写作/检索/评审/代码 选一,2026-10-17 起必填)。
**选角色**(2026-10-17):先 `python "C:\Users\<user>\.claude\ipc\ipc_quota.py" --roles <候选>`(HOLD 的角色本轮不派),再
`python "C:\Users\<user>\.claude\ipc\ipc_estimate.py" rank --type <类型> [--open]`。开放型(检索、评审、找根因、简报可能有错)加 `--open`;
封闭型(取数、机械脚本)不加,并在简报里写"只交付,不建议"。排名只是输入,由 A 选;`small-sample` 的角色只给短单(≤5 分钟),
`no basis` 的不给长单。各列含义见 multi-terminal-ipc 的 `references/command-details.md`。

**机械化(2026-08-30 起,用户要求「能用脚本固化的就固化,语义理解总会出错」)——这三条不靠记性:**
- 派单只经 `pwsh "C:\Users\<user>\.claude\ipc\ipc_dispatch.ps1" -Role <r> -BodyFile <brief>`,它先跑 `ipc_brief_lint.py`
  (标题角色==收件人、`预算: N 分钟` 必填且 ≤15、`完成判据:` 与 `类型:`(白名单)必填、`UNITS: n`×实测吞吐是否超预算、路径存在、产物目标非空、
  标题/正文份数一致、guard-safe 形态),再跑 `ipc_pane_probe.py` 读收件人的剩余上下文
  (2026-10-20 起先读 `ipc_state.py` 的状态文件 / rollout,读不到才退回 pane 状态行正则;横幅、提示、通知仍看 pane)
  (DEAD/QUOTA/BLOCKED 直接拒发,<70% 警告)。两闸任一失败即不发;`-Force` 绕过须在简报里写原因;`-DryRun` 只跑闸。
- 引导时除收信 supervisor 外再起**第二个 supervisor**(Codex 无 Monitor:与 codex-recover.md 的 recv 循环同法在本回合内跑,回合结束即退出,下一回合须重起;跑不起来时按第 3 条手动执行时钟):`python "C:\Users\<user>\.claude\ipc\ipc.py" clock --hub A --block`
  (项目根 cwd;2026-10-18 起取代已删除的 `stall_watch.py`。Claude 侧时钟内建于 `watch --me A`;Codex 的 recv --json 收信 supervisor 逐行解析 JSON,混入时钟行会被当成损坏批次,所以单起。`--block` 照 `recv --block` 的约定:打出告警即退出 exit 0,580 秒无告警 exit 2 且无输出;supervisor 在进程退出后读输出,非空就 notify,然后重起。不加 `--block` 的 `clock` 永不退出,这种 supervisor 等不到它的输出。输出是纯文本告警行,不是 recv 的 NDJSON,不要交给 recv 的 JSON 分类器,原样 notify;exit 3 = 已被更新的 clock 进程取代(打一行),不要重起;exit 1 = 拒绝启动(同信箱的 `watch --me A` 已内建时钟)或 stdout 死亡,报告。它与收信 supervisor 各占一个 exec 会话并行跑)。
  2026-10-20 起编队启动脚本会起独立进程 `ipc_supervisor.py`(会话外跑时钟,自己消 BLOCKED-NOTICE);它在跑时 `clock --block` / `--once` 不再自己探,只转发它写在 `_supervisor_A.events` 里的告警行,exit 约定不变;不带 `--block` 的 `clock` 此时 exit 1 拒绝。查停:`python "C:\Users\<user>\.claude\ipc\ipc_supervisor.py" status|stop`。
  它每分钟查一次在途单,派出后 15/30/45 分钟各探一次收件人 pane,**正常工作时不出声**,只在要处置时打一行
  (`REPLY-CLOCK #id -> E 30m (since 11:45) | ctx 57% flags=- tail=SAME | ACT NOW: pane idle & unchanged ...`
  / `ACT NOW: DEAD-LOOP` / `PROBE-FAILED: ...` / `TWO EXTENSIONS USED -> reassign` / `STALLED TASK: #id ...` / `CLOCK-ERROR: ...`),A 只需照裁决处置;里程碑与基线存 `_clock_A.json`,每回合重起不会重报。
  45 分钟后仍未结清的单每 30 分钟复查一次,只在有要处置的裁决时打 `STILL-OPEN #id ... | ACT NOW ...`,同一裁决只打一次;15/30/45 分钟里程碑判定时 pane 读不到,按 1、2、4、5 分钟退避重探,45 分钟后的复查读不到不退避、仍 30 分钟一次(#task22.D;#task24.E N1)。
  想看各在途单的时钟状态:`python "C:\Users\<user>\.claude\ipc\ipc.py" clock --once --dry-run`(不写状态、不回收租约、不顶替正在跑的 clock supervisor;会真探到期的 pane,手动偶尔用,不要放进 supervisor)。
- 吞吐与延误统计用 `python "C:\Users\<user>\.claude\ipc\ipc_timing.py" --since <date>`(按 `in_reply_to` 配对),
  不再手写配对表(`_A_timing.py` 2026-08-29 配错把 E 的耗时算低一倍)。

**3. 15 分钟回复时钟。** 派出后 15 分钟没收到回复,A 必须检查而不是干等(`ipc.py clock` supervisor 会替你探,下面是它的判据;它只在要处置时出声):
`pending --hub A --detail` 看状态 → `ipc_role.py status` 看心跳 → pane 文本
(`WEZTERM_UNIX_SOCKET=~/.local/share/wezterm/fleet1.sock wezterm cli get-text --pane-id <N>`,pane 号见 `C:\Users\<user>\.claude\ipc\wezterm_panes.json`)看它在干什么。
- **在正常工作**(有 ack 刷新 / pane 有新输出 / 命令在推进)→ **再给 15 分钟**,不催不重派。
- **停止或不正常**(pane 停在权限提示或 modal、配额横幅、报错栈、心跳死、`QUEUED-STALLED`、
  `IN-PROGRESS-SILENT`、命令原地转圈超过其应有时长)→ **立即处理**:权限/modal 用
  `ipc_wake_pane.ps1`;未开工的 `redeliver --task N --by A`;角色不可用则同 `--submit-id`
  改派他人;配额横幅按 `fleet-worker-capacity` 派单纪律搁置该角色。
- 延时最多两轮(累计 45 分钟)仍无产出 → 收回改派,并在派单记录里写明原因。
- **收到的最终回执若是无关联 note(`peek --json` 里 `type=note`、`task=null`)→ 先 `python "C:\Users\<user>\.claude\ipc\ipc.py" done --me <角色> --task N` 补结清,再存回执**;
  否则该单一直挂在 `pending`,时钟每轮误报,租约到期后重新入队直至自动 failed(2026-09-16 NetLink 案 #1592–#1598,E 评审)。不要用 cancel 代替 done,不要重启编队,也不要反复忽略报警。

**4. 任务中途不给用户选项;一个会话跑到底(用户 2026-09-16 定)。**
- **向用户提问只允许在开工前一次性问完**(编队名单、正式件语言等)。派单发出之后直到交付,
  **一律不再问用户**——用户常不在电脑前,一个提问会让整条编队空等。中途遇到分岔按既有规则自决并写进派单记录:
  角色不可用 → 同 `--submit-id` 改派空闲角色(本节第 3 条已有此规定);语言按市场;名单按可用角色。
  证据:2026-09-15 NetLink 案,D 余额耗尽,A(Claude)15:41 弹选项问"改派给谁",用户次日 00:09 才答,编队空转 8 小时 28 分
  (transcript `a7c92c44-…jsonl`,两次 AskUserQuestion 记录)。
- **上下文靠自动压缩续命,不停下来等用户压缩。** Codex 接近上限时会自动压缩,A 照常继续下一步,
  不要以"请先压缩"结束回合(2026-09-16 00:57 Claude 侧 A 在 987K/1M 处停下等用户)。
  为让压缩后能无缝接续:开工即建 `temp/<案例>/_A_ledger.md`(派单号、状态、产物路径、待办,另加三个固定小节:「当前判断」一句、「下一步」一句路由句、「已封堵路径」——每条 `[BLOCKED]` 回复的 resume 条件和 `board --type FAIL` 的证伪条目各占一行;2026-11-01 借自 LoopX 的 Current-Belief TODO 模式),每次收回或裁定后追加一行;
  大块原文(年报、抽取结果)不进 A 的上下文,只落文件、只读摘要(本节第 1 条)。

**5. 配额交接:限额将尽的角色先把工作落文件,别的角色接力(用户 2026-10-21 定)。**
worker 不自报额度(2026-08-29 决定不变);由时钟从文件读各角色窗口(`ipc_state.py`),每分钟一次。
- `QUOTA-HANDOFF #N -> E 5h=91%@19:47 | handoff request typed into the pane ...`:在途单的接收方 5h 窗口用到 90%、或 7d 窗口用到 98%(用户 2026-10-21 定:周额度剩 10% 还够做很多个 5h 窗口;重置还有 10 分钟以上),
  时钟已把交接要求打进它的 pane(回合中消息,不打断)。它写完 `<信箱目录>/handoff/task-N-E.md` 后以关联回复送达(`NEW MSG … [HANDOFF]`,单号自动结清,判 `handoff`,不计入 rank)。
  A 读交接文件,用 `python "C:\Users\<user>\.claude\ipc\ipc_quota.py"` 挑有余量的角色,`ipc_dispatch.ps1` 改派剩余部分:原简报 + 交接文件路径,同 `--submit-id` 家族。
  10 分钟内没等到 `[HANDOFF]` 且 pane 已是配额横幅 → 按第 3 条改派,以产物文件现状为准。
- `... | handoff request NOT sent (pane BLOCKED-PROMPT)`:先按第 3 条解开 pane,时钟每轮自动重试。
- `... | queued, not started`:`cancel --task N --by A`,改派有余量的角色。
- `IDLE-ROLE D parked 61 min with no open task (idle since 13:02) | hub decides: ...`(2026-11-01,用户决定;时钟对空闲超过 1 小时、无在途单、盯哨仍活着的角色每段空闲只报一次):A 自己判断,不问用户——看台账「下一步」,一小时内还会派给这个角色就留着(每 30 分钟一次 Monitor 重挂等于一整个模型回合,这是留它的代价);不会再派(案子进入收尾综合、该角色的分工已结清、或要等的外部条件超过一小时)就直接退出它:`pwsh ~/.claude/ipc/ipc_pane_exit.ps1 -Role D`,台账记一行「D 已退出,原因」;之后要用再 `ipc_wezterm_launch.ps1 -Project "<cwd>" -Roles D`,探测并消掉通知后才派单。代码只提示,从不替 A 退角色。
- `QUOTA-HANDOFF hub A 5h=86%@...`:A 自己的窗口到 85%(与用户会话共用):立即把 `_A_ledger.md` 补到最新(在途单、已定决策、下一步),不再派新单;worker 照常跑,回复留在信箱。
- 窗口来源:A/X 读 statusline 状态,C/E 读 Codex rollout,B(Kimi Code)、F(智谱)读厂商用量接口(2026-10-21 起,缓存 60 秒)。D(DeepSeek)按量计费、没有窗口,只能靠增量落盘规则,撞线后按第 3 条改派。
