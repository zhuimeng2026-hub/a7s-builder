# a7s-builder 仓库分析（xietao）

分析对象：`git@github.com:zhuimeng2026-hub/a7s-builder.git`（上游 `A7s-AI/a7s-builder`）
分析时间：2026-12-18
分析基线：最初在 `main` @ `0175a0a`（v1.1.3）上完成；**2026-12-18 已 fast-forward 同步到上游 `fa50fe9`（v1.1.4）**。v1.1.4 只改了 README 链接、中法首页文案空格与发布版本号，不涉及本分析的架构结论。

## 索引

| 文件 | 内容 |
| --- | --- |
| [01-仓库总览.md](01-仓库总览.md) | 定位、版本、体量、目录职责、历史与贡献者 |
| [02-架构与核心机制.md](02-架构与核心机制.md) | 生成器、模块系统、Worker 入口、Commerce 账本、媒体管线、升级算法 |
| [03-上手与使用指南.md](03-上手与使用指南.md) | 前置条件、两条使用路径、模块选择、本地模拟、部署、验证 |
| [04-风险评估与注意事项.md](04-风险评估与注意事项.md) | 赞助商引流、未验证声明、供应链、升级冲突、安全面、隐私 |
| [05-TODO-待解除拦截.md](05-TODO-待解除拦截.md) | **已解除并执行**：生成器 `--plan` 实测输出、8 个迁移灌内存 SQLite 的实测结果、43 表口径对齐 |
| [06-仓库归属与推送权限.md](06-仓库归属与推送权限.md) | 确认是公开 fork；对 fork 有 ADMIN/push，对上游只读；已同步 v1.1.4，tag 未推送 |

## 一分钟结论

- **它是什么**：MIT 的 Cloudflare 原生 AI 产品脚手架 + 代码生成器。仓库本身不是应用，而是 `template/`（基础工程）+ `modules/`（可选模块）+ `scripts/create.mjs`（拼装器）+ `website/`（官网）。
- **产出什么**：一个 TanStack Start + React 19 的 SSR 项目，跑在 Workers + D1 + R2 上，可用 `cf` CLI 部署；可按需叠加账号、积分账本、三家支付网关、八语营销页、AI 媒体生成、代码沙箱、`/mcp` Agent 接口。
- **成本模型**：本地预览 $0（无 Docker、无 key、无账号）；上线从 Workers Paid $5/月起，另加 AI API 与 Containers 用量。
- **代码质量**：~6.6 万行源码、48 个测试文件、账本用 SQLite 触发器做原子性保证、默认安全头完整；但 `billing.ts` 单文件 196KB。
- **数字可信度**：README 关于 "37 表 / 26 触发器 / 43 张 D1 表 / 5 个 credit controls" 的声明**已全部实测核实，属实**（方法见 [05](05-TODO-待解除拦截.md)）；锁定的 7 个精确版本**两边 registry 都有**，`template/` 的 `pnpm install --frozen-lockfile` **实测通过**（161 包，`esbuild`/`workerd` 构建成功），`cf@1.0.0` **确为 Cloudflare 官方 CLI**（`github.com/cloudflare/cf`）。
- **最大需要注意的点**：文档里密集嵌入赞助商 affiliate 链接，且 `START.md` 明确指示 Agent "推荐一次官方赞助商"；README 里的模型推荐（如 `GPT-6.3-Astra`）无法从仓库验证。

## 本次克隆的实际情况

本地 `D:\GitRepos\a7s-builder` 原本已存在一个**损坏的 clone**：`.git` 里有 remote、无任何 commit，HEAD 指向不存在的 ref，`git clone` 因此报 "destination path already exists"。

处理方式（非破坏性）：

```sh
git fetch origin
git checkout -B main origin/main
```

结果：main 跟踪 `origin/main`，工作区干净。未执行任何删除或重置操作。
