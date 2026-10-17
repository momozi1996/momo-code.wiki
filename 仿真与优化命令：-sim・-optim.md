# 仿真与优化命令：/sim・/optim

> 两个「出圈」能力：控制一个持续存在的物理世界（Genesis），以及用推理驱动的参数调优。

## `/sim` — 仿真智能体（Genesis 物理世界）

LLM 驱动的智能体，控制一个持续存在的 [Genesis](https://genesis-embodied-ai.github.io/) 物理世界。需要 Python 且安装 `genesis-world`（`pip install genesis-world`）。

### 命令一览

```
momo /sim doctor                      # 检查 python/genesis/provider 环境
momo /sim run "Stack the red cube on the blue cube"   # LLM 控制循环
momo /sim run "\<task>" --steps=40 --viewer            # 预算步数 + 实时查看器
momo /sim exec "print(42)"            # 一次性世界 REPL
momo /sim exec --file=scene.py        # 在新世界中运行脚本
momo /sim skills                      # 列出已安装的世界技能
momo /sim eval --tasks=tasks.json     # 批量评估（每个 episode 全新世界）
```

### 工作原理


1. CLI 启动一个持久的 Python 进程（`python/genesis_world/``server.py`），持有 Genesis 场景
2. 每个循环步，模型回复 `{"thought": ..., "code": ...}`
3. 代码在持久世界命名空间中运行（`gs`、`scene`、`step(n)`，变量跨步存活）
4. 技能是放到 `~/.momo/sim/skills/` 的普通 `.py` 文件 —— 自动加载进每个世界
5. 仿真运行被记录为轨迹，馈入 `/refine` 自改进循环

### 环境变量

| 变量                   | 说明                 | 默认值   |
| -------------------- | ------------------ | ----- |
| `MOMO_SIM_PYTHON`    | Python 可执行文件       | -     |
| `MOMO_SIM_BACKEND`   | Genesis 后端：cpu/gpu | `cpu` |
| `MOMO_SIM_MAX_STEPS` | LLM 控制循环最大步数       | `20`  |
| `MOMO_SIM_SERVER`    | 仿真服务器地址            | -     |

## `/optim` — 推理驱动参数优化

受 [optim-agent](https://optim-agent.github.io/optim-agent/) 启发。**先读代码、再推理、后调参**：智能体先阅读代码，推断每个参数的物理 / 业务含义（语义地图），然后携带显式 `_reasoning`（为什么选这个点）和 `_note`（对目标地形的定性观察，作为跨试验的持久草稿纸）提出配置。

无效提案会降级为随机采样 ——**不稳定的智能体永远不会搞崩一次研究**。

### 工作流

```
read code → semantic map (human approve) → study (ask/tell)

&#x20;         → reasoning proposal (\_reasoning/\_note) → evaluate → history feedback → iterate
```

### 命令一览

```
\# 1. 读代码 → 起草语义地图（每个参数的物理意义/业务角色）

momo /optim scan src/train.py --param=lr:1e-5:1e-1:log --param=dropout:0:0.5

\# 2. 创建研究（搜索空间在 init 时冻结）

momo /optim init llm-quality \\

&#x20; \--target=src/serve.py \\

&#x20; \--param=threshold:0.05:0.95 \\

&#x20; \--param=budget:10:200:int,log \\

&#x20; \--metric=score --direction=max \\

&#x20; \--cmd="python eval.py --threshold {threshold} --budget {budget}" \\

&#x20; \--context="maximize answer quality under a strict per-request cost budget"

\# 3. 审查生成的 SEMANTICS.md，然后批准（人工门）

momo /optim semantics llm-quality approve

\# 4. 运行推理驱动循环

momo /optim run llm-quality --trials=20

\# 检查

momo /optim status llm-quality
momo /optim history llm-quality        # 含 \_reasoning / \_note 轨迹
momo /optim list
```

### 评估器

| 模式      | 工作方式                                                                                                 |
| ------- | ---------------------------------------------------------------------------------------------------- |
| `--cmd` | 业务逻辑：运行 shell 命令；`{param}` 占位符被替换，`OPTIM_<NAME>` 环境变量被导出。从最后一行 `<key>=<float>`（或含该 key 的 JSON 行）解析指标 |
| `--sim` | 物理：在持久 Genesis 世界中运行实验代码（SimBridge），然后在世界命名空间评估指标表达式。遵循 **ESTOP**—— 激活紧急停止会失败该试验而不是执行                |

### 设计原则

* **语义是最高杠杆旋钮**：批准的语义地图（每个参数的上下文、单位、交互、评估器约束）注入每个采样器提示。未批准时研究仍会运行 —— 但作为盲优化器，提示会明确标记为降级
* **推理是一等公民**：`_reasoning`/`_note` 与参数和值一起存入 `trials.jsonl`，完整决策轨迹跨会话持久化，并馈入 `/refine`
* **搜索空间冻结**：研究中途重新声明不同边界 / 类型的参数会响亮报错 —— 改变分布会使智能体推理的历史失效。请开新研究
* **优雅降级**：无服务商 → 随机采样；垃圾回复 → 一次纠正重试 → 随机点 + 警告；NaN/Infinity/ 错误类别 → 拒绝。研究永远继续

### 存储

`~/.momo/optim/studies/<name>/`：

| 文件               | 内容                                 |
| ---------------- | ---------------------------------- |
| `study.json`     | 冻结配置（方向、空间、指标、评估器）                 |
| `trials.jsonl`   | 追加式试验历史（参数、值、`_reasoning`、`_note`） |
| `semantics.json` | 语义地图 + 状态机 `draft → approved`      |
| `SEMANTICS.md`   | 人类可读渲染（审阅 / 编辑后批准）                 |

自动恢复：`run` 读取已有历史，智能体提示包含恢复前的试验，编号无缝继续。

### 环境变量

| 变量                   | 默认值 | 说明               |
| -------------------- | --- | ---------------- |
| `MOMO_OPTIM_HISTORY` | 5   | 每次提案展示给智能体的近期试验数 |
| `MOMO_OPTIM_N_INIT`  | 2   | 咨询智能体前的随机预热试验数   |
| `MOMO_OPTIM_TIMEOUT` | 300 | 每次采样 LLM 调用超时（秒） |

### `/evolve` vs `/optim`

|    | `/evolve`                | `/optim`              |
| -- | ------------------------ | --------------------- |
| 类型 | 经验快循环                    | 推理循环                  |
| 方法 | 统计（Thompson 采样，LLM 不在环内） | LLM 读代码、理解参数语义、带论证选配置 |
| 适用 | 会话战术                     | 有物理 / 业务意义的参数空间       |

## 相关页面

* [自主执行命令](Commands-Autonomy) —— `/graph` 中的 `sim` 节点
* [语音与本地服务](Commands-Voice-Serve) —— `serve` 仪表盘的 Optim 实时推理轨迹