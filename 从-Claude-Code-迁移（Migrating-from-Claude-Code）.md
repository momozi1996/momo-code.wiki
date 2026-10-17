# 从 Claude Code 迁移（Migrating from Claude Code）

> 零摩擦迁移：安装 momo 后直接继承你的 Claude Code 配置，无缝切换。

## 自动继承（默认开启）


| 继承项     | 默认 | 说明                             |
| ------- | -- | ------------------------------ |
| 配置      | 开启 | `~/.claude/settings.json` 自动合并 |
| MCP 服务器 | 开启 | `.claude/mcp/` 开箱即用            |
| 提示词     | 开启 | `.claude/prompts/` 直接可用        |

## 关闭继承

```
export MOMO\_CLAUDE\_CODE\_INHERIT=false
export MOMO\_ONLY=1
```

## 配置项

在 `~/.momo/momo.jsonc` 中：


```
{

&#x20; "inheritClaudeCode": true

}
```

## 迁移检查清单


1. 安装 momo（见 [安装指南](Installation)）
2. 确认 `~/.claude/settings.json` 中存在你的配置（默认自动继承）
3. 确认 `.claude/mcp/` 中的 MCP 服务器可用
4. 确认 `.claude/prompts/` 中的自定义提示词可用
5. 跑第一个任务对比效果：


```
momo "Refactor my login function to use async/await"
```

## 常见问题

**Q：momo 和 Claude Code 会冲突吗？**
不会。momo 读取但不会修改你的 `~/.claude/` 配置，两者可共存。

**Q：不想继承某些部分怎么办？**
用环境变量 `MOMO_CLAUDE_CODE_INHERIT=false` 全局关闭，或在配置中按需调整。

## 相关页面

* [快速上手](Quick-Start) —— 迁移后第一步
* [配置与环境变量](Configuration) —— 全部配置项