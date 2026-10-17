# 常见问题（Troubleshooting & FAQ）

> 安装、命令、模型配置的常见问题排查。

## 安装问题

### Q: 提示 `command not found: momo`

PATH 没生效。依次尝试：


```
source \~/.zshrc      # zsh 用户
source \~/.bashrc     # bash 用户
```

还不行就直接运行：



```
\~/.momo/bin/momo --version
```

如果直接运行可用，说明安装器没写入 PATH 行，手动追加：



```
echo '' >> \~/.zshrc
echo '# momo Code CLI' >> \~/.zshrc
echo 'export PATH="\$HOME/.momo/bin:\$PATH"' >> \~/.zshrc
source \~/.zshrc
```

### Q: 构建失败 `tsc: command not found`

devDependencies 没装上（旧 npm 或 `--production` 标志）。修复：


```
cd \~/.momo/lib/momo-code/packages/opencode
npm install            # 不是 npm install --production
npm run build
```

### Q: 构建失败 `Cannot find module fix-esm.mjs`

仓库版本过旧，拉取最新 main：


```
cd \~/.momo/lib/momo-code

git pull
```

### Q: macOS Gatekeeper 拦截 wrapper


```
xattr -d com.apple.quarantine \~/.momo/bin/momo
```

## API Key 问题

### Q: 提示 "No API key configured"

```
export MOMO\_API\_KEY=sk-...     # 通用

\# 或

export MOMO\_PROVIDER=anthropic
export MOMO\_ANTHROPIC\_API\_KEY=sk-ant-...
```

然后重新运行。

### Q: `momo "<prompt>"` 无输出且返回码 0

原因：没设置 `MOMO_API_KEY`（或服务商专属 Key）。设置后重试。

## 命令问题

### Q: `/evolve` 显示 `0 tactics, 0 dedup hits`

默认 `/evolve` 等待输入信号源。使用：



```
momo /evolve --demo     # 内置合成信号
momo /evolve --auto     # 从当前目录检测
```

### Q: `/evolve --auto` 运行测试很慢

正常 —— 它在真正执行 `npm test` 和类型检查（`npx tsc --noEmit`）。默认超时 120 秒。

### Q: 怎么知道 tactic 是否被注入？

运行对话时，如果 `~/.momo/experience/tactics.json` 中有 `ACTIVE` 状态的策略，它们会自动注入到 system prompt。可用 `/evolve --inject` 测试哪些策略会被选中。

### Q: 提示 "Build output not found"



```
cd packages/opencode
npm run build
```

## 自进化问题

### Q: `/fine-tune` 失败


1. 检查 API Key 与账单状态
2. 确认训练数据满足最低要求
3. 查看日志：`~/.momo/evolve/logs/`

### Q: 模型变差了

1. Ratchet 门应该防止这种情况
2. 若意外晋升，用 `/fine-tune rollback` 恢复
3. 对问题响应多给 `--bad` 标记

### Q: 训练数据太少

1. 多用 momo 产生交互
2. 导入现有对话（`/fine-tune import`）
3. 临时调低 `min_good_ratings` 阈值

## 其他

### Q: Windows 能装吗？

通过 WSL2（Ubuntu/Debian）运行。

### Q: 费用怎么算？

`/fine-tune` 的成本直接支付给模型服务商（如 OpenAI），momo Code 本身不收费。参考：GPT-4o-mini 约 $2–5/次，GPT-4o 约 $10–25 / 次。

## 反馈问题

到 [Issues](https://github.com/momozi1996/momo-code/issues) 提交，附上：
* `node -v` / `npm -v`
* `uname -sm`

* 具体命令与输出