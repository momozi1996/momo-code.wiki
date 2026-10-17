# 语音与本地服务：/voice・serve

> 语音输入让对话「动口不动手」；`serve`提供一个本地仪表盘，可视化 momo 的运行状态。

## `/voice` — 语音输入

对着麦克风说出任务，自动转文字并作为 prompt 运行。需要：


* `pip install sounddevice scipy`（录音）
* OpenAI 兼容的语音转文字（STT）端点

### 命令一览

```
momo /voice                       # 录音 5 秒 → 转写 → 作为 prompt 运行
momo /voice --seconds=10 --lang=zh
momo /voice --file=meeting.mp3    # 转写音频文件 → 运行
momo /voice transcribe --file=x.wav  # 仅打印转写结果
```

### 环境配置


```
export MOMO\_STT\_API\_KEY=sk-...       # 回退到 MOMO\_OPENAI\_API\_KEY / MOMO\_API\_KEY
export MOMO\_STT\_MODEL=whisper-1      # 默认

\# Groq（快速、慷慨的免费额度）：

export MOMO\_STT\_BASE\_URL=https://api.groq.com/openai/v1
export MOMO\_STT\_MODEL=whisper-large-v3
```


| 变量                   | 说明                 | 默认值         |
| -------------------- | ------------------ | ----------- |
| `MOMO_STT_API_KEY`   | STT Key（OpenAI 兼容） | -           |
| `MOMO_STT_BASE_URL`  | STT 端点             | -           |
| `MOMO_STT_MODEL`     | STT 模型             | `whisper-1` |
| `MOMO_VOICE_SECONDS` | 默认录音时长（秒）          | `5`         |

## `serve` — 本地服务器与仪表盘

零依赖本地 HTTP 服务器，把 momo 的状态暴露为 JSON API + SSE 实时流，带单文件仪表盘（无需构建）。



```
momo serve                      # http://127.0.0.1:4097（仪表盘在 /）

momo serve --port=8080 --token=s3cret
```

### API 端点

| 类型   | 端点                                           |
| ---- | -------------------------------------------- |
| GET  | `/api/sessions`、`/api/goals`、`/api/schedule` |
| GET  | `/api/optim/studies[/:name[/trials]]`        |
| GET  | `/api/sim/observe`                           |
| SSE  | `/api/optim/studies/:name/stream`            |
| POST | `/api/optim/studies/:name/run`               |
| POST | `/api/sim/estop`、`/api/sim/resume`           |
| POST | `/api/chat`                                  |

### 仪表盘标签页

* **Overview** — 总览
* **Sessions** — 会话
* **Optim** — 实时推理轨迹 + 最佳结果图表
* **Sim** — ESTOP 控制
* **Schedule & Goals** — 定时任务与目标
* **Chat** — 聊天

### 安全

* 默认仅绑定回环地址（loopback）
* 非回环监听必须 `--token`（Bearer 鉴权；浏览器 EventSource 回退用 `?token=`）

| 变量                 | 说明       | 默认值         |
| ------------------ | -------- | ----------- |
| `MOMO_SERVE_PORT`  | 端口       | `4097`      |
| `MOMO_SERVE_HOST`  | 监听地址     | `127.0.0.1` |
| `MOMO_SERVE_TOKEN` | 鉴权 Token | -           |

## 相关页面

* [自主执行命令](Commands-Autonomy) —— 仪表盘上的 goals/schedule 来源
* [仿真与优化命令](Commands-Sim-Optim) —— 仪表盘上的 Optim/Sim 标签页