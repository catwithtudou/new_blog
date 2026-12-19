---
date: 2026-12-19
categories:
  - aigc
tags:
  - llm
  - agent
  - agent-runtime
  - temporal
  - backend
---

# Always-on Agent 是怎么连续工作几个月的？

## 0. Insight

- **Agent 每天都在工作，单次运行可能只有几分钟。** 早上写好草稿就可以结束这次运行，等到下午用户确认时，完全可以换个进程接手
- **保存对话能接着聊，保存任务进度才能接着做。** 哪一期还没跑、写到了哪一版、这一版能发给谁，都得有地方查
- **失败后要重做多少事，取决于上次把结果存到了哪一步。** 把查日志、调模型、写草稿放在一起重试，最后一步写库失败，连写好的正文都可能换一份
- **本地没记下回执，群里可能已经收到了消息。** 用两个 SQLite 数据库模拟了一次进程重启，即使接收方按编号去重，重试时换了编号，同一份早报依然会收到两次

> 每天早上九点，把昨晚的服务异常整理成一份早报，先发给我看。我确认以后，再发到项目群。

这句话只交代一次，任务可能会跑上好几个月。

假设某天早上我收到了草稿，十一点后台服务发版，下午两点多才想起来点「确认发送」。

**早上写稿的进程早就退出了。下午接手的进程怎么知道我确认的是哪份早报？**

<!-- more -->

## 1. 先把「一直在线」拆开看

Anthropic 在 [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents) 里区分了两个概念。一次唤醒后集中处理事情的过程叫 `Run`。几次 Run 可以共用一段会话，也就是 `Session`，里面记录了对话和工具调用。

放到早报里看，早上九点，Agent 查指标、看日志、整理草稿，发给我预览。这次 Run 到这里就可以结束了。

[![九点进程 A 生成草稿并保存。十一点发版，等确认的记录仍在。下午进程 B 校验用户确认，投递同一版并保存回执。时间仅作示意。](https://img.zhengyua.cn/image20261220001417665.svg?image)](https://img.zhengyua.cn/image20261220001417665.svg?image)

中间这几个小时，既不用占着一个模型请求，也不用专门留一个进程给这份早报。下午要不要再调一次模型，得看我回了什么。

- 如果我说「把昨晚两次报警合并一下，再说清楚影响范围」，需要模型继续分析，生成新版本
- 如果我点的是草稿下面的「确认发送」，按钮会带回本期编号、草稿版本和目标群，服务端核验通过就把这一版放进发件箱，整个过程用不着再调模型
- 如果我只在聊天窗口里说了句「可以发了」，手上又有两份待确认的稿子，那就得先问清楚我要发哪一份

所以，给 Agent 配一条每天九点执行的 Cron，只解决了最开始怎么唤醒它。要把整件事做完，还得处理后面陆续到来的消息。

## 2. 服务重启以后，哪些东西不能丢？

Anthropic 提到了定时器、收件箱、记忆、权限和发件箱这五个组件。我试着把它们放进早报的处理流程里。

[![定时器和用户回复写入收件箱，Worker 领取事件，读取偏好、校验权限，持久化当期任务。确认后同一事务更新审批记录并写入发件箱，投递后记录回执。](https://img.zhengyua.cn/image20261220001417663.svg?image)](https://img.zhengyua.cn/image20261220001417663.svg?image)

这里我单独加了一份业务记录，保存每一期的草稿、版本、目标群和审批状态。比如收到一句「可以发了」，收件箱只能告诉我有这么一条消息。到底有没有待确认的早报、有几份，得去查这份记录。

### 2.1 定时器管将来要做的事，收件箱管现在该做的事

同样是九点的早报没出来，有两种情况。

**第一种，九点整调度服务正在发版，根本没人触发今天的任务。**

我会把每份计划的下次触发时间 `next_run_at` 存下来。九点零五服务恢复时，扫描到九点这期还没执行，就按事先定好的有效期判断要不要补跑。

早报晚五分钟发，通常没什么问题。换成九点开会前的提醒，十点才恢复，再叫我准备开会就有点尴尬了。

**第二种，九点的任务已经生成了，通知执行进程（Worker）的请求却超时了。**

调度器可以先把「生成今天的早报」作为一条事件写进收件箱，再去唤醒 Worker。如果使用同一个数据库，写入事件和推进 `next_run_at` 可以放在同一个事务里。

即使唤醒请求丢了，后面还有 Worker 能定期捞出这条待处理事件。调度器重复提交时，用「计划编号 + 原定执行时间」做唯一约束，避免同一期重复入队。这里要用原定的九点，换成补跑时的九点零五，就成了另一条事件。

同一期只入队一次，执行时仍然可能有两个 Worker。比如第一个 Worker 卡住了，领取超时，第二个 Worker 接手，这时第一个又恢复了。

如果用数据库来做，我会在每次领取时换一个编号。写回进度时要求编号和当前记录一致，这样先前的 Worker 就没法覆盖新进度了。至于它已经发出去的消息，换个编号可收不回来，第四节专门做个实验。

### 2.2 「以后都这么写」和「这次可以发」是两类信息

「以后把受影响的用户数放在最前面」，适合记到长期偏好里。

「这次可以发」，必须落到一份具体的草稿和一组具体的收件人上。

把前面的流程稍微改一下。早上九点生成了第一版，九点半我又让 Agent 补充了几个案例，生成了第二版。下午我在手机通知里点了第一版下面的确认按钮，这次确认可以直接拿去发第二版吗？

我会给每期早报保留一条当前记录。等待确认期间，每次改稿或变更目标群，都要递增版本号。

用户点确认，服务端校验身份和权限后，再做一次有条件的更新。

```sql
UPDATE briefing
SET status = 'approved'
WHERE id = :briefing_id
  AND version = :viewed_version
  AND audience_id = :viewed_audience
  AND status = 'waiting_approval'
  AND approval_expires_at > CURRENT_TIMESTAMP;
```

这里要看的是**实际更新了几行**。我点的是第一版的卡片，数据库里已经是第二版，更新 0 行。这时可以把第二版展示给我，重新确认。对着同一版连点两次，第二次也匹配不到 `waiting_approval`。

只有更新了 1 行，才在同一个事务里把这一版的正文和目标群写入发件箱。后续投递直接取这份内容。如果等到发消息时再查一次「最新草稿」，前面费劲校验的版本号就白校验了。

### 2.3 跑了三个月，要把三个月的对话都带上吗？

假设今天是第 90 天。为了写今天的早报，Agent 大概率用不上第 12 天查过的几千行日志。倒是第 12 天我说的那句「同一次故障引起的报警合并写」，今天还得记得。

我会给每天的早报单开一个 Session。当天我追问「第二条为什么没有影响用户」，就接着这期的上下文查。第二天再跑，只带上长期偏好、还没处理完的异常和必要的查询入口。

比如昨晚同一个服务又报错了，想知道和上周是不是同一件事，就拿异常编号去查上周的记录。这样既不用每次重读三个月的日志，也不用指望一份不断压缩的对话摘要，刚好留下了今天需要的细节。

**长期保留一份记录，和每次调用模型都把它读进来，是两件事。**

### 2.4 一条早报要保存哪些状态？

前面分别讲了定时器、收件箱、草稿和发件箱。把它们按用户看到的主线串起来，一期早报至少要能走完下面这条状态链。实际落库时，我会拆成计划、执行事件、早报草稿和发件箱四类记录，各自维护自己的状态，下面这张图只用来说明它们之间的推进关系。

```text
planned → queued → running → draft(vN) → waiting_approval → approved → sending → sent
                              ↑                 │                            │
                              └── 改稿生成新版本 ┘                            └→ uncertain（结果待核实）
```

真正落库时，我不会只保存一句「生成早报，执行中」。每个状态都要留下恢复下一步所需的信息。

| 状态 | 需要持久化的字段 | 重启后怎么接着做 |
| --- | --- | --- |
| `planned` | 计划编号、`next_run_at`、有效期 | 调度器扫描是否漏掉了本期 |
| `queued` | 事件编号、原定时间、去重键 | Worker 重新领取未处理事件 |
| `running` | 当前步骤、`claim_token`、租约到期时间 | 租约过期后允许新的 Worker 接手 |
| `draft(vN)` | 正文引用、查询快照、版本号、改稿请求号 | 复用已经生成的正文，不重新调模型 |
| `waiting_approval` | 版本、目标群、等待确认的用户 | 从通知卡片带回版本和目标群 |
| `approved` | 确认人、确认时间、确认版本 | 同一事务写入发件箱 |
| `sending` | `send_id`、`claim_token`、租约、尝试次数、开始时间 | 根据回执完成，超时先进入结果核实，不能无条件重发 |
| `sent / uncertain` | 回执，或最后一次调用信息 | 已完成就结束，未知就查询或人工核实 |

[![同一期早报从计划到投递经过多个可恢复状态。claim_token 防止旧 Worker 写回，version 绑定用户确认的草稿，send_id 绑定一次业务投递。](https://img.zhengyua.cn/image20261220010236369.svg?image)](https://img.zhengyua.cn/image20261220010236369.svg?image)

`waiting_approval` 也要有有效期。早报过了当天仍未确认，就应该自动过期，不能让几天前的通知卡片继续批准旧内容。

这里有三个编号不能混用。

- `claim_token` 表示这次由哪个 Worker 持有任务。Worker 超时后，新的 Worker 接手时必须换一个 token。写回时同时检查 token 仍匹配且租约没有过期，旧 Worker 即使恢复，也不能再写回进度。查日志和调模型这种长任务还要定期续租，不能把正常执行误判成超时
- `version` 表示用户看到并确认的是哪一版草稿。第一版卡片不能批准第二版内容
- `send_id` 表示要完成哪一次业务投递。审批成功、写入发件箱时就固定下来，同一份早报重试时沿用它，接收方才能把重试识别为同一件事

这三个编号分别解决接管、审批和外发三个问题。把它们合并成一个 `task_id`，短期看起来省事，出故障时就很难判断到底是旧 Worker 写回了进度，还是旧版本被批准，或者消息被当成了新的投递。

## 3. 写草稿失败了，还要重新调一次模型吗？

比如查日志花了两分钟，模型整理早报又花了一分钟，最后写入草稿库时失败了。恢复后，如果唯一能找到的记录是「生成早报，执行中」，很可能得从查日志开始再跑一遍。

[Temporal 对常驻 Agent 的实现分析](https://temporal.io/blog/the-durable-execution-behind-always-on-agents)提供了一个切入点。由 Workflow 负责执行顺序和等待，把查询、模型调用、写入等涉及外部系统的操作放到 Activity 里。

可以把这段流程写得很简单。

```text
snapshot_ref = query_activity(time_range, query_id)
draft = model_activity(snapshot_ref, prompt_version)
save_activity(draft, briefing_id, request_id)
```

Workflow 只负责决定下一步做什么，并保存每一步的结果。`query_activity`、`model_activity` 和 `save_activity` 才负责访问外部系统。这样写库失败时，恢复逻辑可以从 `save_activity` 开始，而不是重新查询和生成。

这不要求所有业务都引入 Temporal。流程短、等待少时，数据库事务、Cron 和发件箱已经够用。跨天等待、需要接收用户信号、步骤多且经常从中间恢复时，可以让 Workflow 管编排和等待，业务表继续保存草稿版本、审批状态和发件箱记录。两者解决的是不同层次的问题。

[![查日志耗时两分钟，生成正文耗时一分钟。三步放进一个 Activity，写库失败会导致整段重试。分别保存前两步结果后，只需重试写草稿。时间为示例。](https://img.zhengyua.cn/image20261220001417662.svg?image)](https://img.zhengyua.cn/image20261220001417662.svg?image)

Temporal 恢复执行时，会根据事件历史重放 Workflow 的逻辑。已经记录完成的 Activity 可以直接复用结果。如果把查日志、调模型、写草稿全包进一个 Activity，最后一步写库失败，重试的单位也就变成了这一整段。

假如草稿已经写进去了，只是响应丢了呢？我会在更新当前草稿的同一个事务里，另外存一条改稿记录，用「本期编号 + 改稿请求号」唯一确定对应的版本。写当前草稿时还要带上 `expected_version`，只有当前版本仍然符合预期才允许更新。这样即使第二版已经写好了，第一版的写入请求又重试了一次，也只会查回第一版，当前草稿仍然是第二版。

对 Agent 来说，单独保存模型输出还有个比省 Token 更重要的收益。**同一份输入再生成一次，拿到的可能已经是另一份早报了。**

举个容易踩坑的例子。假如查询结果只存在某个沙箱的 `/tmp/report.json`，Activity 返回的也只有这个路径，沙箱一回收，下一次就算恢复了路径，也读不到文件。对于一份早报，把结果快照存到持久化存储里就够了。换成要接着改一个写了一半的工程，才需要进一步考虑工作区怎么恢复。

类似的能力也开始出现在 Agent SDK 里。Vercel 在 2026 年 12 月 16 日发布的 [HarnessAgent v2](https://vercel.com/changelog/harnessagent-v2-durable-execution) 支持跨进程恢复会话，另一个进程也能追加指令、取消运行。启用时要给 Agent 稳定的 `id`，并配置持久化的 `world`。

回头再看上面说的「已经记录完成」。如果外部操作已经发生，工作流还没记下结果，按[重试策略](https://docs.temporal.io/activity-definition#idempotency)，这个操作仍有可能再执行一次。

对查日志来说，可能只是多花了两分钟。换成发消息呢？

## 4. 做个实验，群里到底会收到几份早报？

消息已经发出去了，对方也收到了。就在本地准备记录「发送成功」时，进程挂了。

[![接收方已提交消息一，发送进程退出，本地回执仍为空。接收方按编号去重时，沿用发送编号返回原回执，换新编号会新增消息二。](https://img.zhengyua.cn/image20261220001417664.svg?image)](https://img.zhengyua.cn/image20261220001417664.svg?image)

我用 Python 和两个独立的 SQLite 数据库模拟了一下。发送方的发件箱里只有一份确认过的早报，接收方每成功插入一行，就算收到一份。

第一次执行时，刻意让发送进程在下面这个位置退出。

```python
receipt = deliver(key, body)  # 接收方已提交，回执只在当前进程里

if attempt == 1:
    os._exit(75)              # 模拟进程突然退出

sender.execute("UPDATE outbox SET receipt = ? WHERE send_id = ?", (receipt, send_id))
sender.commit()
```

此时三组实验的状态完全一样。接收方有 1 条消息，发送方的回执是 `NULL`。

再启动一个新进程，读取未拿到回执的记录，重试一次。表里的回执是接收方返回的消息编号。写入第一条时返回 1，重复请求命中已有记录也返回 1，新增第二条才返回 2。

| 发送方重试时 | 接收方怎么处理 | 最终收到 | 本地最终记录的回执 |
| --- | --- | ---: | ---: |
| 沿用原编号 | 每次都新增 | 2 份 | 2 |
| 沿用原编号 | 按编号去重 | 1 份 | 1 |
| 换了一个新编号 | 按编号去重 | 2 份 | 2 |

第三组很值得注意。接收方明明已经做了幂等，怎么还是收到了两份？

拿第二组的编号举个例子。

```text
morning/2026-12-19/team-a/v1
```

它标识的是 12 月 19 日发给 A 组的第一版早报。第一次和第二次请求，想完成的都是这一次发送。

第三组第一次发送时给编号加了 `/try-1`，重试时又换成了 `/try-2`。在接收方看来，这就是两次不同的发送。这里的 `key` 就是接收方拿来判重的业务键，第二组沿用 `send_id`，第三组把尝试次数也拼了进去。

这里刚好和前面 Worker 领取任务的例子相反。**换人接手，领取编号要换。同一份早报重发，发送编号要沿用发件箱里那一个。** 至于这是第几次尝试，另外记到日志里就好。

这次实验里，后两组通过接收方的唯一约束，把判重和入库放在了一起。真实的消息平台能不能做到这一点，还得看它支不支持幂等、能把编号保留多久。

??? example "本地复现三组实验（Python 3）"

    将下方代码保存为 `replay.py`，在可写目录中运行 `python3 replay.py`。只用标准库，要求 SQLite 3.24 或更新版本。两端分别使用临时数据库，不会发送真实消息。

    每组输出两行。第一次进程按预期退出，退出码为 75。第二次看 `received` 列，三组结果依次为 2、1、2。

    ```python
    """Run with python3 replay.py. Two SQLite files simulate two independent services."""
    import os
    import sqlite3
    import subprocess
    import sys
    import tempfile
    from contextlib import closing
    from pathlib import Path

    SCRIPT = Path(__file__).resolve()
    SEND_ID = "morning/2026-12-19/team-a/v1"
    BODY = "今日简报（已确认的第 1 版）"


    def deliver(key, body):
        with closing(sqlite3.connect("receiver.db")) as receiver:
            receiver.execute("INSERT INTO inbox (op_key, body) VALUES (?, ?) ON CONFLICT DO NOTHING",
                             (key, body))
            receiver.commit()
            return receiver.execute("SELECT max(id) FROM inbox WHERE op_key = ?", (key,)).fetchone()[0]


    def worker(mode, attempt):
        with closing(sqlite3.connect("sender.db")) as sender:
            send_id, body = sender.execute(
                "SELECT send_id, body FROM outbox WHERE receipt IS NULL"
            ).fetchone()
            key = f"{send_id}/try-{attempt}" if mode == "new-key" else send_id
            receipt = deliver(key, body)
            if attempt == 1:
                os._exit(75)  # 对方已提交，本地还没有记下回执
            sender.execute("UPDATE outbox SET receipt = ? WHERE send_id = ?", (receipt, send_id))
            sender.commit()


    def test(mode, expected):
        with tempfile.TemporaryDirectory(dir=SCRIPT.parent) as folder, \
             closing(sqlite3.connect(Path(folder) / "sender.db")) as sender, \
             closing(sqlite3.connect(Path(folder) / "receiver.db")) as receiver:
            # 审批已经结束，发送方只存一条带版本的已确认消息。
            sender.execute("CREATE TABLE outbox (send_id TEXT PRIMARY KEY, body TEXT, receipt INTEGER)")
            sender.execute("INSERT INTO outbox VALUES (?, ?, NULL)", (SEND_ID, BODY))
            sender.commit()
            constraint = "" if mode == "local-only" else "UNIQUE"
            receiver.execute(f"CREATE TABLE inbox (id INTEGER PRIMARY KEY, op_key TEXT {constraint}, body TEXT)")
            for attempt, exit_code in [(1, 75), (2, 0)]:
                result = subprocess.run([sys.executable, SCRIPT, mode, str(attempt)], cwd=folder)
                assert result.returncode == exit_code
                receipt = sender.execute("SELECT receipt FROM outbox").fetchone()[0]
                deliveries = receiver.execute("SELECT op_key, body FROM inbox ORDER BY id").fetchall()
                keys = [key for key, _ in deliveries]
                assert all(body == BODY for _, body in deliveries)
                assert (len(keys), receipt) == ((1, None) if attempt == 1 else (expected, expected))
                assert len(set(keys)) == (attempt if mode == "new-key" else 1)
                print(f"{mode:11}  {attempt}  {exit_code:>4}  {str(receipt):>7}  {len(keys):>8}  {keys}")


    if __name__ == "__main__":
        if len(sys.argv) == 3:
            worker(sys.argv[1], int(sys.argv[2]))
        else:
            print("mode        try exit  receipt  received  keys")
            test("local-only", 2)
            test("stable-key", 1)
            test("new-key", 2)
    ```

### 4.1 重试能保证什么？

这次实验能说明一件事。发送方的本地状态和接收方的实际状态，可能在进程退出的瞬间分开。持久化 Workflow 能让发送任务重新被找到，却不能凭空知道对方到底有没有处理请求。

我会按下面的情况决定重试策略。

| 能确认的情况 | 接收方能力 | 处理方式 |
| --- | --- | --- |
| 明确没有发出 | 任意 | 沿用原 `send_id` 直接重试 |
| 明确被拒收，例如权限或目标不存在 | 任意 | 标记失败，不自动重试 |
| 结果未知 | 支持稳定幂等键 | 在幂等窗口内沿用原 `send_id` 重试，接收方返回原回执 |
| 结果未知 | 可以查询发送结果 | 先等待并查询，避免因最终一致的空结果立刻补发 |
| 结果未知 | 既不能去重，也不能查询 | 标记为 `uncertain`，人工核实后再补发或取消 |

因此，Agent Runtime 能保证的是本地任务状态可恢复，外部调用通常是至少一次或结果未知，业务效果是否重复取决于幂等键和接收方去重。把 Activity 重试次数调得更高，不会自动得到「只发送一次」的保证。

发送 Activity 如果超时或进程退出，也应该按结果未知处理。对于不能确认幂等的外部发送，我会关闭 Activity 的自动重试，避免框架在没有结果时直接再发一遍。在代码里，我会把未知结果单独保存，而不是把它当成普通失败。

```text
try:
    result = send_activity(body, send_id, maximum_attempts=1)
except TimeoutOrCrash:
    mark_uncertain(send_id)
    # 单进程直接退出时，由重启后的 Worker 扫描滞留的 sending 记录补上这一步
    reconcile_or_ask_user(send_id)
else:
    if result.status == "sent":
        mark_sent(result.receipt)
    elif result.status == "retryable_not_sent":
        retry_with_same_send_id()
    elif result.status == "permanent_failed":
        mark_failed(result.reason)
    else:
        mark_uncertain(send_id)
        reconcile_or_ask_user(send_id)
```

这里的 `send_id` 需要在发件箱里长期保留，自动重试截止时间也必须短于消息平台的幂等窗口。超过这个窗口后，仍然不能查询结果的消息，就不能交给重试次数来解决，只能进入人工核实流程。

## 5. 我会挑哪几个时间点重启服务？

前面做实验时，发件箱里已经有了一份确认过的正文。假如重启以后只剩最初那句「帮我整理一份早报」，Agent 可能又查了一批数据，重新写了一遍。结果消息只发了一次，发出去的内容我却没看过。

所以如果让我验收这样一个 Agent，我会专门挑三个时间点重启服务。

- 早上九点快到了，重启后还记不记得今天该出早报
- 我已经看过草稿了，重启后点确认，发出去的是不是我看到的那一份
- 群里刚收到消息，本地还没来得及记下回执，重启后会不会再发一遍

这三次里，我最关心第二次。早报晚几分钟发，我大概率都注意不到。可如果每次点完确认，还得去群里看一眼它究竟发了哪一版，那我还不如自己转发。
