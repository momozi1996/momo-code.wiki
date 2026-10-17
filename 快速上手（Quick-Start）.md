# 快速上手（Quick Start）

> 从安装完成到跑通第一个编码任务，约 2 分钟。

## 第 1 步：配置 API Key

```
\# 通用 Key（适用于任意服务商）

export MOMO\_API\_KEY=your-api-key

\# 或指定服务商

export MOMO\_ANTHROPIC\_API\_KEY=sk-ant-...

export MOMO\_OPENAI\_API\_KEY=sk-...
```

支持的常见服务商及环境变量：

| 服务商                | 环境变量                     |
| ------------------ | ------------------------ |
| OpenAI             | `MOMO_OPENAI_API_KEY`    |
| Anthropic (Claude) | `MOMO_ANTHROPIC_API_KEY` |
| Google (Gemini)    | `MOMO_GOOGLE_API_KEY`    |
| MiniMax            | `MOMO_MINIMAX_API_KEY`   |
| Moonshot (Kimi)    | `MOMO_MOONSHOT_API_KEY`  |
| Zhipu (GLM)        | `MOMO_ZHIPU_API_KEY`     |
| DeepSeek           | `MOMO_DEEPSEEK_API_KEY`  |
| 其他 OpenAI 兼容       | `MOMO_API_KEY`           |

## 第 2 步：开始编码
```
\# 交互式 REPL（v2.0 默认入口）

momo

\# 单次任务

momo "Refactor auth to use Effect"

\# 使用模型档位

momo --model ultra "Complex architecture review"

momo --model standard "Fix the login bug"

momo --model lite "Quick code review"

\# JSONL 结构化输出（v2.0）

momo --json "Generate a todo app"

\# v1.x 兼容的单次执行

momo -p anthropic "task"
```

### 模型档位速查
| 档位         | 适用场景      |
| ---------- | --------- |
| `ultra`    | 复杂任务、大上下文 |
| `standard` | 日常编码      |
| `lite`     | 快速任务、低延迟  |

## 第 3 步：首次运行的目录结构

首次运行 momo 会创建 `~/.momo/`：

```
\~/.momo/

├── momo.jsonc          # 配置文件

├── sessions/           # 会话历史

├── experience/         # 学到的策略（自动创建）

│   ├── tactics.json

│   └── ledger.jsonl

├── rsi-meta.json       # RSI 循环元数据（v2.0）

└── STOP                # 安全停止文件（创建即停止 RSI）
```

## 下一步

* [CLI 与 REPL 参考](CLI-Reference) —— 全部命令与快捷键
* [配置与环境变量](Configuration) —— `momo.jsonc` 与 30+ 环境变量
* [双速自进化系统](Core-Concepts) —— `/evolve` 与 `/fine-tune` 的原理
* [从 Claude Code 迁移](Migration-Claude-Code) —— 零摩擦切换