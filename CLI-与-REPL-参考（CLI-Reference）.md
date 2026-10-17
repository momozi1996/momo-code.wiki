# CLI 与 REPL 参考（CLI Reference）

> momo 的完整命令行入口、交互式 REPL 与模型管理命令。

## CLI 选项

```
momo \[options] \[prompt]
```

| 选项                      | 说明                             |
| ----------------------- | ------------------------------ |
| `--model, -m <id>`      | 模型 ID 或档位（ultra/standard/lite） |
| `--provider, -p <name>` | 指定服务商                          |
| `--json`                | JSONL 结构化输出（v2.0）              |
| `--help`                | 显示帮助                           |
| `--version`             | 显示版本                           |

## 三种入口模式（v2.0）


```
momo                     # 进入交互式 REPL（默认）

momo "prompt"            # 单次任务（自动检测 TTY）

momo exec "prompt"       # 显式单次执行

momo --json "prompt"     # JSONL 事件流输出

momo /evolve --demo      # v1.x 遗留命令（兼容）
```

## 交互式 REPL

进入 `momo` 后出现 `>` 提示符，可直接输入任务。

### 内置命令

| 命令      | 说明      |
| ------- | ------- |
| `/help` | 显示帮助    |
| `/exit` | 退出 REPL |
| `/cot`  | 切换思维链显示 |

### 键盘快捷键

| 快捷键  | 动作         |
| ---- | ---------- |
| `⌃T` | 展开 / 折叠思维链 |
| `⌃O` | 切换工具详情     |
| `⌃C` | 中断 / 退出    |

## 模型管理
```
momo models list         # 列出所有模型

momo models info \<id>    # 查看模型详情

momo models providers    # 查看可用服务商
```

输出示例（`models list`）：

```
Available Models

\================

Built-in Tiers:

&#x20; Ultra:    claude-sonnet-4, gpt-5, gemini-2.5-pro

&#x20; Standard: claude-sonnet-4, gpt-4.1, gemini-2.5-flash

&#x20; Lite:     claude-haiku, gpt-4.1-mini, gemini-2.5-flash-lite
```

## v1.x 遗留单次模式

```
momo                     # 显示帮助与 Banner

momo "prompt"            # 单次任务

momo --model claude-sonnet-4 "task"
```

## 分命令导航

| 命令族                                        | 说明             | 详细文档                            |
| ------------------------------------------ | -------------- | ------------------------------- |
| `/evolve`                                  | 经验快循环（秒级学习）    | [进化类命令](Commands-Evolution)     |
| `/fine-tune`                               | 权重慢循环（小时级训练）   | [进化类命令](Commands-Evolution)     |
| `/refine`                                  | 自我精炼（人工审批）     | [进化类命令](Commands-Evolution)     |
| `/agent`                                   | 递归子代理          | [自主执行命令](Commands-Autonomy)     |
| `/graph`                                   | DAG 图引擎        | [自主执行命令](Commands-Autonomy)     |
| `/goal` `/schedule` `/heartbeat` `/daemon` | 长时任务           | [自主执行命令](Commands-Autonomy)     |
| `/sim`                                     | Genesis 物理世界仿真 | [仿真与优化命令](Commands-Sim-Optim)   |
| `/optim`                                   | 推理驱动参数优化       | [仿真与优化命令](Commands-Sim-Optim)   |
| `/voice`                                   | 语音输入           | [语音与本地服务](Commands-Voice-Serve) |
| `serve`                                    | 本地仪表盘          | [语音与本地服务](Commands-Voice-Serve) |