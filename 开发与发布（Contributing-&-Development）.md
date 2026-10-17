# 开发与发布（Contributing & Development）

> 为 momo-code 贡献代码或了解构建 / 发布流程。

## 开发环境搭建

```
\# 克隆仓库

git clone https://github.com/momo-team/momo-code.git
cd momo-code

\# 安装依赖

npm install

\# 类型检查

npm run typecheck

\# 运行测试

npm test
```

> 注： `docs/``build-release.md` 中同时提供了  `bun install` /  `bun run build`的用法，可按你本地的包管理器选择。

## 构建

```
\# 构建所有包
npm run build

\# 构建指定包
npm run packages/opencode/script/build.ts
```

## 冒烟测试


```
\# 在 packages/opencode 下

npm run smoke    # 23 项检查
npm run loop     # 循环测试
npm run bench    # 基准测试
```

## 发布流程

### 自动化发布（GitHub Actions）

1. 进入 **Actions > Release**
2. 点击 **Run workflow**
3. 选择版本提升类型（patch/minor/major）
4. 点击 **Run workflow**

工作流将依次：检查 opencode 品牌泄漏 → 类型检查 → 构建所有包 → 提升版本 → 发布 npm → 创建 GitHub Release。

### 手动发布

```
\# 设置环境

export MOMO\_NPM\_TOKEN=your\_token\_here

\# 运行发布脚本

npm run script/release.ts patch
```

## 平台二进制

| 平台      | 架构    | 包名                      |
| ------- | ----- | ----------------------- |
| macOS   | ARM64 | `momocode-darwin-arm64` |
| macOS   | x64   | `momocode-darwin-x64`   |
| Linux   | ARM64 | `momocode-linux-arm64`  |
| Linux   | x64   | `momocode-linux-x64`    |
| Windows | ARM64 | `momocode-win32-arm64`  |
| Windows | x64   | `momocode-win32-x64`    |

## 发布前检查清单

* [ ] 所有测试通过
* [ ] TypeScript 无编译错误
* [ ] 品牌检查通过（`bash scripts/``check-rebrand.sh`）
* [ ] CHANGELOG.md 已更新
* [ ] 版本号已正确提升
* [ ] npm 包构建成功
* [ ] GitHub Release 说明已准备

## 相关页面

* [v2.0 架构详解](Architecture) —— 代码结构
* [常见问题](Troubleshooting-FAQ) —— 构建问题排查