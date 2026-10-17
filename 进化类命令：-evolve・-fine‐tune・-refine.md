# 进化类命令：/evolve・/fine-tune・/refine

> 让 momo 越用越懂你的三大命令。原理详见 [核心概念](Core-Concepts) 。

## `/evolve` — 经验快循环（秒级学习）

从使用经验中自动学习策略，并在下次对话时自动注入到 AI 指令中。

### 命令一览

```
momo /evolve                       # 默认设置运行进化
momo /evolve --mode=explore        # 偏向探索新策略
momo /evolve --mode=harden         # 偏向高胜率策略
momo /evolve --mode=convention-only # 仅约定类策略
momo /evolve --list                # 显示所有已学策略
momo /evolve --inject              # 为当前任务注入策略
momo /evolve --solidify            # 应用裁决，更新统计
```

### 常用子命令

| 命令                                        | 作用                                             |
| ----------------------------------------- | ---------------------------------------------- |
| `momo /evolve --demo`                     | 用 9 条模拟信号生成初始经验，适合首次体验                         |
| `momo /evolve --list`                     | 查看学到的策略及贝叶斯统计（winRate、α/β）                     |
| `momo /evolve --inject "任务描述"`            | 测试哪些 ACTIVE 策略会被注入                             |
| `momo /evolve --auto`                     | 在当前项目真正执行 `npm test` + `npx tsc --noEmit`，自动学习 |
| `momo /evolve --solidify <id> pass\|fail` | 手动确认某策略好坏                                      |

### 策略状态

| 状态         | 含义         |
| ---------- | ---------- |
| `DRAFT`    | 草稿策略，观察期   |
| `ACTIVE`   | 已激活，自动注入对话 |
| `PROMOTED` | 已晋升为正式策略   |
| `RETIRED`  | 已退役        |

### 输出示例

```
🧬 momo Experience Evolution

&#x20; Tactics: 2  Promoted: 0  Verdict: \~

&#x20; Storage: \~/.momo/experience/
```


```
📚 Learned Tactics

&#x20; DRAFT (1)

&#x20;   ✎ tac\_global\_dd04ac2f  Apply accepted edits with verification

&#x20;      winRate=0.750  α=3 β=1  uses=2

&#x20; ACTIVE (1)

&#x20;   ✓ tac\_global\_d57a5d64  Ensure tests pass after bash changes

&#x20;      winRate=0.857  α=6 β=1  uses=5
```

## `/fine-tune` — 权重慢循环（小时级训练）

对 `/evolve` 学到的策略进行统计优化与状态提升。

### 命令一览

```
momo /fine-tune              # 诊断，显示训练提案
momo /fine-tune run          # 执行训练流水线
momo /fine-tune run --dry-run # 预览，不实际执行
momo /fine-tune run --auto   # 完整 Curriculum → Train → Ratchet 流水线
momo /fine-tune status       # 查看训练状态
momo /fine-tune promote      # 将候选晋升到生产
momo /fine-tune rollback     # 回滚到前一个模型
momo /fine-tune reset        # 清空训练数据（需确认）
```

### 输出示例


```
🔬 /fine-tune Diagnosis

&#x20; Tactics: 2 total

&#x20;   draft: 2  active: 0  promoted: 0  retired: 0

&#x20; Ledger:  1 entries

&#x20; 💡 Need more tactics. Run: momo /evolve --demo
```



```
🏋️ /fine-tune Training

&#x20; Run ID: run\_xxxxxx

&#x20; Step 1/5: 📚 Curriculum

&#x20;   Gold: 0  Replay: 1  Hard-negative: 0

&#x20; Step 2/5: 🧪 Baseline Eval

&#x20;   pass@1: 75.0%

&#x20; Step 3/5: ⚡ Train (Priors)

&#x20;   1 status transition(s)

&#x20; Step 5/5: 🔒 Ratchet Gate

&#x20;   Δ = +0.0%  regressions: 0

&#x20; ✓ Ratchet PASS — candidate staged
```

## `/refine` — 自我精炼（人工审批）

复盘近期会话轨迹，提出**小步、可逆**的改进建议。任何变更都必须人工批准。

### 命令一览


```
momo /refine                 # 从近期会话生成提案
momo /refine list            # 列出提案（pending/approved/applied/rejected）
momo /refine show \<id>       # 查看提案的证据与内容
momo /refine approve \<id>    # 批准（评审门）
momo /refine apply \<id>      # 应用：策略→草稿，补丁→提示词文件
momo /refine reject \<id>     # 拒绝
```

### 提案去向

| 类型    | 应用位置                              | 后续       |
| ----- | --------------------------------- | -------- |
| 策略    | 以 `draft` 状态进入经验循环                | 需通过标准门晋升 |
| 提示词补丁 | `~/.momo/prompts/refine-patch.md` | 注入每个会话   |

## 相关页面

* [核心概念](Core-Concepts) —— KEP / MCGS / Ratchet Gate 原理
* [自主执行命令](Commands-Autonomy) —— /agent、/graph 等