# 配置与环境变量（Configuration）

> `~/.momo/momo.jsonc`配置文件 + 全部环境变量速查表。

## 配置文件（v1 格式）

```
{

&#x20; "\$schema": "https://momozi.cc/config.json",

&#x20; "model": "standard",

&#x20; "provider": "anthropic",

&#x20; "inheritClaudeCode": true,

&#x20; "evolve": {

&#x20;   "enabled": true,

&#x20;   "auto": false,

&#x20;   "clusterThreshold": 10,

&#x20;   "budgetUSD": 50

&#x20; }

}
```


| 字段                        | 说明                   |
| ------------------------- | -------------------- |
| `model`                   | 默认模型或档位              |
| `provider`                | 默认服务商                |
| `inheritClaudeCode`       | 是否继承 `~/.claude/` 配置 |
| `evolve.enabled`          | 是否启用自进化              |
| `evolve.auto`             | 是否自动触发训练             |
| `evolve.clusterThreshold` | 策略聚类阈值               |
| `evolve.budgetUSD`        | 训练预算上限（美元）           |

## v2.0 配置 Schema

v2.0 扩展了配置，支持 Pi 运行时、JEV、RSI 与 UI 设置：

| Section      | Key                  | 说明                                 | 默认值                    |
| ------------ | -------------------- | ---------------------------------- | ---------------------- |
| `runtime`    | `engine`             | Agent 引擎：`pi` 或 `legacy`           | `pi`                   |
| `decision`   | `mode`               | JEV 模式：`shadow`/`enforce`/`off`    | `shadow`               |
| `decision`   | `points`             | 启用的决策门                             | `["tactic-relevance"]` |
| `experience` | `maxInjectedTactics` | 每次提示注入的最大策略数                       | `3`                    |
| `rsi`        | `mode`               | RSI 模式：`observe`/`auto`/`off`      | `observe`              |
| `rsi`        | `maxCampaignCostUsd` | 单次实验成本上限（美元）                       | `5`                    |
| `rsi`        | `stopFile`           | 停止信号文件路径                           | `~/.momo/STOP`         |
| `ui`         | `thinking`           | 思维链显示：`collapsed`/`expanded`/`off` | `collapsed`            |

## 环境变量速查表

### 基础与密钥
| 变量                        | 说明                |
| ------------------------- | ----------------- |
| `MOMO_API_KEY`            | 通用 API Key        |
| `MOMO_HOME`               | 主目录（默认 `~/.momo`） |
| `MOMO_MODEL`              | 默认模型 / 档位         |
| `MOMO_PROVIDER`           | 默认服务商             |
| `MOMO_ANTHROPIC_API_KEY`  | Anthropic Key     |
| `MOMO_OPENAI_API_KEY`     | OpenAI Key        |
| `MOMO_OPENROUTER_API_KEY` | OpenRouter Key    |

### 自进化（/evolve、/fine-tune）
| 变量                       | 说明                                           | 默认值                  |
| ------------------------ | -------------------------------------------- | -------------------- |
| `MOMO_XP_MODE`           | 进化模式：balanced/explore/harden/convention-only | `balanced`           |
| `MOMO_XP_DIR`            | 经验存储目录                                       | `~/.momo/experience` |
| `MOMO_SESSION_RECORD`    | 设为 `false` 关闭会话轨迹记录                          | -                    |
| `MOMO_EVOLVE_ENABLED`    | 启用自进化                                        | `true`               |
| `MOMO_EVOLVE_AUTO`       | 自动触发训练                                       | `false`              |
| `MOMO_EVOLVE_BUDGET_USD` | 训练预算                                         | `50`                 |

### RSI（v2.0）

| 变量                                | 说明            |
| --------------------------------- | ------------- |
| `MOMO_RSI_ENABLED`                | 启用 RSI 信号记录   |
| `MOMO_RSI_MAX_PROMOTIONS_PER_DAY` | 每日晋升上限        |
| `MOMO_RSI_MAX_COST`               | 单次实验成本上限（USD） |

### UI（v2.0）
| 变量                       | 说明     |
| ------------------------ | ------ |
| `MOMO_UI_DECISION_CHIPS` | 显示决策胶囊 |
| `MOMO_UI_EVIDENCE_BAR`   | 显示证据条  |

### 子代理与图引擎
| 变量                       | 说明                         | 默认值      |
| ------------------------ | -------------------------- | -------- |
| `MOMO_RLM_MAX_DEPTH`     | 子代理递归深度                    | `3`      |
| `MOMO_RLM_BUDGET`        | 单次编排最大子代理数                 | `8`      |
| `MOMO_RLM_TIMEOUT_MS`    | 子代理超时（毫秒）                  | `300000` |
| `MOMO_GRAPH_MAX_NODES`   | 图引擎最大节点数                   | `12`     |
| `MOMO_GRAPH_MAX_RETRIES` | 失败节点重试次数                   | `2`      |
| `MOMO_GRAPH_CONCURRENCY` | 并发数（默认取 `MOMO_RLM_BUDGET`） | -        |

### 长时任务 / 守护进程
| 变量                      | 说明       | 默认值  |
| ----------------------- | -------- | ---- |
| `MOMO_DAEMON_INTERVAL`  | 守护进程轮询秒数 | `60` |
| `MOMO_DAEMON_MAX_RUNS`  | 最大运行次数   | -    |
| `MOMO_DAEMON_MAX_HOURS` | 最大运行小时数  | `24` |

### 仿真（/sim）
| 变量                   | 说明                    | 默认值   |
| -------------------- | --------------------- | ----- |
| `MOMO_SIM_PYTHON`    | 仿真世界服务器的 Python 可执行文件 | -     |
| `MOMO_SIM_BACKEND`   | Genesis 后端：cpu/gpu    | `cpu` |
| `MOMO_SIM_MAX_STEPS` | LLM 控制循环最大步数          | `20`  |
| `MOMO_SIM_SERVER`    | 仿真服务器地址               | -     |

### 语音（/voice）
| 变量                   | 说明                   | 默认值         |
| -------------------- | -------------------- | ----------- |
| `MOMO_STT_API_KEY`   | 语音转文字 Key（OpenAI 兼容） | -           |
| `MOMO_STT_BASE_URL`  | STT 端点               | -           |
| `MOMO_STT_MODEL`     | STT 模型               | `whisper-1` |
| `MOMO_VOICE_SECONDS` | 默认录音时长（秒）            | `5`         |

### 参数优化（/optim）
| 变量                   | 说明               | 默认值   |
| -------------------- | ---------------- | ----- |
| `MOMO_OPTIM_HISTORY` | 每次提案展示的最近试验数     | `5`   |
| `MOMO_OPTIM_N_INIT`  | 随机预热试验数          | `2`   |
| `MOMO_OPTIM_TIMEOUT` | 每次采样 LLM 调用超时（秒） | `300` |

### 本地服务（serve）
| 变量                 | 说明       | 默认值         |
| ------------------ | -------- | ----------- |
| `MOMO_SERVE_PORT`  | 端口       | `4097`      |
| `MOMO_SERVE_HOST`  | 监听地址     | `127.0.0.1` |
| `MOMO_SERVE_TOKEN` | 鉴权 Token | -           |

> 完整列表见仓库 `src/env.ts`。

## 相关页面

* [核心概念](Core-Concepts) —— JEV / RSI / 双速循环
* [从 Claude Code 迁移](Migration-Claude-Code) —— `inheritClaudeCode` 详解