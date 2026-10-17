# Architecturev2.0 架构详解（Architecture）

> 本文面向想理解 momo 内部机制的读者。概念层解释见 [核心概念](Core-Concepts)。

## 四层系统架构

```
┌───────────────────────────────────────────────────────────────┐

│ L4  CLI 与交互层                                               │

│  用户 → CLI/IDE 界面 → 输入模式（HTTP/REST / JSON / File       │

│  Watcher）→ Pi Extension Host（cot / permissions / brand 等）  │

│  → Agent Session（流式响应）                                    │

├───────────────────────────────────────────────────────────────┤

│ L3  经验、决策与自进化层                                        │

│  A. 经验记忆（KEP）  B. 权重进化（MCGS/LLM）                    │

│  C. JEV（影子模式→校准→强制模式）  D. RSI（R1/R2/R3 + 紧急STOP）│

├───────────────────────────────────────────────────────────────┤

│ L2  Agent 运行时与执行核心                                      │

│  Pi Agent Runtime · 任务编排（Plan/Code/Test/Debug/Refactor）   │

│  · 工具与执行层（Tool Registry / MCP / Sandbox / 重试）         │

│  · 专用能力（sim / API / optim / voice / reasoning）            │

├───────────────────────────────────────────────────────────────┤

│ L1  多服务商 LLM Hub                                            │

│  模型选择（size/speed/context/endpoint）· 模型网关（路由/计数/   │

│  限流/缓存/中间件观测）· 25+ 服务商 · 流式与可靠性（断路器/回退） │

└───────────────────────────────────────────────────────────────┘
```

右侧独立模块为 **Evolution Engine**：Observe → Learn → Evaluate → Govern → Promote 五阶段闭环。

## Pi 扩展架构（Extension 模式）

momo v2.0 将 Pi 作为 **npm 依赖**（`@earendil-works/pi-coding-agent@1.1.0`）集成，**不是 fork**，向 Pi 的 `AgentSessionRuntime` 加载 6 个自定义扩展：


```
Pi AgentSessionRuntime
├── momo-brand          # 启动时显示 ASCII Banner
├── momo-experience     # 向系统提示词注入策略
├── momo-permissions    # 写入/危险操作的 Y/n 门
├── momo-decisions      # 显示 L0 决策胶囊
├── momo-cot            # 思维链面板（⌃T 切换）
└── momo-rsi            # 记录 tool\_result + agent\_settled
```

## 双速进化算法

|      | FAST LOOP（快循环） | SLOW LOOP（慢循环） |
| ---- | -------------- | -------------- |
| 命令   | `/evolve`      | `/fine-tune`   |
| 机制   | 提示词注入          | LoRA 微调        |
| 时间尺度 | 秒              | 小时             |
| 学习对象 | 战术与提示词         | 模型权重           |
| 选择方法 | Thompson/UCB1  | MCGS 搜索        |
| 输出   | 更新后的战术         | 新模型            |

## JEV 决策层

* 5 个决策门：tool /tactic/route /diff/promote
* 影子模式：并行记录 JEV 决策与 LLM 决策，校准 ECE
* 校准标准：ECE < 0.05 后才允许 enforce 模式接管
* 多后端：TypeSafe（推荐）、Kev、Laya-MLX、规则降级

## RSI 三级自进化

| 层级 | 范围         | 自动化      | 人工  |
| -- | ---------- | -------- | --- |
| R1 | 提示词补丁、战术参数 | 全自动      | 无   |
| R2 | L0 决策模型权重  | 自动 + 校准门 | 门触发 |
| R3 | 评估器本身      | 仅生成提案    | 必须  |

安全：`touch ~/.momo/STOP` 立即停止所有 RSI 活动。

## momo-bench 评估框架

* 三层切分：selection (60%) /holdout (30%) /canary (10% 冻结)
* 晋升门：7 个反向测试防作弊
* 任务隔离：快照 + 验证器分离 + 预算限制

## 项目结构（v2.0）


```
packages/opencode/src/
├── cli/                 # v1.x 遗留命令（/evolve /fine-tune）
├── config/              # momo.jsonc v2 schema + resolver
├── decision/            # DecisionPort 类型契约
├── evolve/              # Evolution + EvolutionCandidate
├── experience/          # KEP 快循环 + 闭环链
├── jev/                 # JEV 决策层
├── momo-bench/          # 3 层评估 + 门
├── pi-extensions/       # 6 个 Pi 扩展
├── provider/            # 19 个 LLM 服务商集成
├── repl/                # 交互式 TTY REPL
├── rsi/                 # 3 级自进化循环
├── runtime/             # TaskResult + 事件信封
├── session/             # 提示词路由
├── test/                # Smoke + 集成测试
└── effect/              # Effect 工具集
```

## 技术选型

* **Effect**：组合式、类型安全的代码基础
* **TypeScript 5.0+**：全仓 TypeScript
* **MIT License**：开源协议（附加 [使用限制](Safety-Privacy)）

## 相关页面

* [核心概念](Core-Concepts) —— 双速进化原理详解
* [开发与发布](Contributing-Development) —— 构建与贡献指南