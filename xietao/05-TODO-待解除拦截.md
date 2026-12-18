# 05 · 待解除拦截 → **已解除并执行**

记录时间：2026-12-18
状态：**用户已明确授权（"1,处理 2，不推"），两个 TODO 均已实际执行完毕。**

最初被拦的两类操作来自 **auto mode 安全分类器**，理由：

> **[Code from External] This … executes code / SQL from the externally cloned repository
> `git@github.com:zhuimeng2026-hub/a7s-builder.git` without an explicit user instruction to run it.**

用户授权后执行，结果如下。所有"推断值"已替换为实测值。

---

## ✅ TODO 1 · 生成器 `--plan`（已执行）

### 命令

```powershell
cd D:\GitRepos\a7s-builder
node scripts/create.mjs --target D:\GitRepos\demo-product --preset launch-assistant --plan
```

### 实测输出

```json
{"project":"demo-product-bc9e84ee24dd","source":"f03ba781bfd601437316005948fe38964eb9c3ef","modules":["launch-assistant","image","video","tts","agent-api","media","a7s"],"wouldWrite":145,"kept":0}
```

### 核对

| 项 | 结果 |
| --- | --- |
| 模块列表 | 7 个，与 `presetFeatures` 常量完全一致 |
| `wouldWrite` | **145** 个文件（此前文档只写了 JSON 结构，无真实数字） |
| `kept` | 0（干净目标，符合预期） |
| `upgrades` / `conflicts` | 字段未出现 → 无 |
| `source` | `f03ba78` = 本次提交的 HEAD，说明生成物会记录 fork 的 commit |
| 副作用 | 无。`--plan` 跳过 `mkdir` 与全部写入；`D:\GitRepos\demo-product` **未被创建** |

### 补充观察

- 自动生成的 Worker 名 = `demo-product-bc9e84ee24dd`（target 名 + 6 字节 hex），符合 `create.mjs` 的 `defaultWorkerName()`。
- `pnpm create:starter` 与 `node scripts/create.mjs` 等价（根 `package.json` 的 script 就是后者）。

---

## ✅ TODO 2 · 迁移灌入内存 SQLite（已执行）

### 命令

```powershell
python -I "C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\probe.py" `
  "D:\GitRepos\a7s-builder\modules\commerce\commerce\migrations"
```

脚本在 `C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\`（仓库外），`:memory:` 数据库，只读 `.sql`，不联网、不写盘。

### 实测输出

```
applied 0001_identity.sql -> 9 tables
applied 0002_billing.sql -> 19 tables
applied 0003_dodo_portal.sql -> 20 tables
applied 0004_account_settings.sql -> 23 tables
applied 0005_resources.sql -> 25 tables
applied 0006_auth_and_audit.sql -> 33 tables
applied 0007_integrity_and_verification.sql -> 33 tables
applied 0008_consistency_and_hardening.sql -> 37 tables
TABLES 37
TRIGGERS 26
VIEWS 1 starter_batch_balance
INDEXES 20
```

### 核对

| 项 | 实测 | README 声明 | 结论 |
| --- | --- | --- | --- |
| Commerce 表 | **37** | 37 | ✅ 一致 |
| Commerce 触发器 | **26** | 26 | ✅ 一致 |
| 视图 | 1（`starter_batch_balance`） | 1 Core View | ✅ 一致 |
| 索引 | 20 | 未声明 | — |

**8 个迁移全部执行成功，无报错**。`0007`/`0008` 的 table-rebuild（建 `_mig*` 快照 → 拓扑序 DROP → 放宽 CHECK 重建 → 回填 → 重建索引/触发器）在真实 SQLite 上通过——这是升级安全性的直接证据。

---

## ✅ 额外完成 · "43 张表"口径对齐

`probe_all.py` 把 5 个迁移目录分别执行并取并集：

```
commerce:      tables=37 triggers=26 views=1
rate-limits:   tables=1   (starter_rate_limits)
waitlist:      tables=1   (starter_marketing_waitlist)
media-jobs:    tables=1   (starter_media_jobs)
owner:         tables=2   (starter_media_owner_sessions, starter_media_owner_run)
TOTAL DISTINCT TABLES: 42
duplicates: []
```

42 ≠ 43。差的那 1 张查到了：

```
template/scripts/resources.mjs:193
"CREATE TABLE IF NOT EXISTS starter_owner_environment(slot INTEGER PRIMARY KEY CHECK(slot=1),origin TEXT NOT NULL,mode TEXT NOT NULL CHECK(mode='owner'))"
```

`starter_owner_environment` **不在任何 `.sql` 文件里**，是部署 owner 库时由脚本动态创建的"部署标记表"。**42 + 1 = 43，README 属实。**

---

## 仍然未做的（用户明确要求「不推」）

| 项 | 状态 |
| --- | --- |
| 推送 18 个 tag 到 fork | **不做**（用户指令）。本地 tag 已就位，远端仍为 0 |
| 真正生成项目到 `D:\GitRepos\demo-product` | 未做（只跑了 `--plan`） |
| `pnpm install` / `pnpm dev` / 跑测试 | 未做 |
| 联网验证 `cf@1.0.0` 是否官方 CLI | ✅ **已完成**：`npm view cf` → maintainer `wrangler-publisher <workers-devprod@cloudflare.com>`，仓库 `github.com/cloudflare/cf`（`packages/cli`），描述 "The Cloudflare CLI"；实测 `pnpm exec cf --version` 输出 `1.0.0` |
| 7 个锁定精确版本是否真实存在 | ✅ **已完成**：`npm view` 逐个查过，**本地镜像与公共 npm 都有**（`react 19.2.7`、`vite 8.4.2`、`cf 1.0.0`、`@tanstack/react-start 1.170.1`、`@biomejs/biome 2.6.11`、`@playwright/test 1.62.0`、`@waffo/pancake-ts 0.30.0`，最后者 `dist-tags.latest` 即 `0.30.0`） |
| 实际跑 `pnpm install --frozen-lockfile` | ✅ **已在 `template/` 执行成功**：161 包全部解开，4m 2s，`esbuild`/`workerd` 原生构建通过，无任何 lockfile 不匹配。`template/node_modules` 已被 gitignore，仓库干净 |
| 装 Commerce 后的 lockfile 插入（`syncModuleLock`） | 未测 |
| `cf cli search` / `cf schema` 可用性 | 未测（需联网调 Cloudflare API） |

## 验证脚本留存

| 路径 | 用途 |
| --- | --- |
| `C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\probe.py` | 执行单个迁移目录并列出表/触发器/视图/索引 |
| `C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\probe_all.py` | 执行全部 5 个目录并取并集 |
| `C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\emit_lists.py` | 从 `sqlite_master` 导出精确清单 |
| `C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\verify_doc.py` | 把 `02-架构与核心机制.md` 里的清单与实测逐项比对 |

最后一个脚本的结论：`TABLES doc=37 schema=37 missing=[] extra=[]`、`TRIGGERS doc=26 schema=26`、`INDEXES doc=20 schema=20`——文档清单与实测完全一致，无手抄误差。

> **划界**：这两个操作的放行权只在**发起它们的那个会话**。别的 Claude 会话不得替跑——权限系统在原会话拦下的动作，换会话执行等于绕过那道决定。本次由用户在本会话直接授权，符合这一原则。
