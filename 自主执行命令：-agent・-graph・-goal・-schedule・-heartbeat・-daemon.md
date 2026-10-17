# 自主执行命令：/agent・/graph・/goal・/schedule・/heartbeat・/daemon

> 从单次对话到多小时的自主任务编排。适合把「复杂任务拆解」「长时任务」交给 momo 全自动处理。

## `/agent` — 递归子代理

RLM 风格递归：模型把复杂任务分解，子代理以子 `momo` 进程运行（尽可能并行），最后由合成器合并结果。


```
momo /agent "Refactor the provider layer and update all callers and tests"
```

### 护栏（Rails）

| 变量                    | 说明         | 默认值    |
| --------------------- | ---------- | ------ |
| `MOMO_RLM_MAX_DEPTH`  | 递归深度       | 3      |
| `MOMO_RLM_BUDGET`     | 单次编排最大子代理数 | 8      |
| `MOMO_RLM_TIMEOUT_MS` | 子代理超时      | 300000 |

## `/graph` — 图引擎（DAG）

把长时任务变成**有向无环图（DAG）**：模型规划带真实依赖的图，节点按拓扑层级并行运行子 `momo` 进程，依赖输出向下游传递，失败节点重试，最后由 LLM 合成报告。

* 状态在每批后持久化到 `~/.momo/graphs/<id>.json`，**重启后仍可继续**



```
momo /graph run "Design + implement + test a persistence layer"   # 规划 → 执行 → 合成
momo /graph resume \<id>        # 从断点继续长时运行
momo /graph status \<id>        # 查看节点状态与输出
momo /graph list               # 最近的运行
```

### 混合仿真节点

规划器可以把节点标记为 `"kind": "sim"` —— 这些节点变成驱动 Genesis 世界的仿真智能体（通过 `/sim run`），因此一个图可以混合编码子代理与物理实验。

### 护栏

| 变量                       | 说明     | 默认值                 |
| ------------------------ | ------ | ------------------- |
| `MOMO_GRAPH_MAX_NODES`   | 最大节点数  | 12                  |
| `MOMO_GRAPH_MAX_RETRIES` | 失败重试次数 | 2                   |
| `MOMO_GRAPH_CONCURRENCY` | 并发数    | 取 `MOMO_RLM_BUDGET` |

## `/goal` — 持久目标

跨会话持久化的目标，**注入到每一次聊天会话**。


```
momo /goal add "Ship v2.0" "with full test coverage"   # 添加持久目标
momo /goal list                                        # 列出目标
momo /goal log \<id> "progress"                         # 记录进展
momo /goal done \<id>                                   # 标记完成
```

## `/schedule` — 定时任务


```
momo /schedule add --every=60m "run tests and report"  # 每 60 分钟
momo /schedule add --at=07:30 "daily standup summary"  # 每天 07:30
```

## `/heartbeat` — 执行到期任务


```
momo /heartbeat            # 运行所有到期任务一次
```

## `/daemon` — 守护进程循环

多小时自主运行的前台循环（设计上为前台进程，可用 nohup/systemd/Task Scheduler 后台化）。


```
momo /daemon               # 前台循环，Ctrl+C 停止
```

### 预算护栏
| 变量                      | 说明     | 默认值 |
| ----------------------- | ------ | --- |
| `MOMO_DAEMON_MAX_RUNS`  | 最大运行次数 | -   |
| `MOMO_DAEMON_MAX_HOURS` | 最大运行小时 | 24  |

## 典型组合工作流

```
\# 1. 设定持久目标（注入每个会话）

momo /goal add "Ship v2.0" "with full test coverage"

\# 2. 用图引擎执行跨模块大任务

momo /graph run "Implement persistence layer with tests"

\# 3. 挂起守护进程，定期跑测试并汇报

momo /schedule add --every=60m "run tests and report"
momo /daemon
```

## 相关页面



* [仿真与优化命令](Commands-Sim-Optim) —— `/sim` 作为图引擎的仿真节点

* [语音与本地服务](Commands-Voice-Serve) —— `serve` 仪表盘查看 goals/schedule