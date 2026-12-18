# 05 · TODO · 待解除拦截（本次分析被阻的操作）

记录时间：2026-12-18
环境：Windows 10 / PowerShell + Git Bash / Claude Code auto mode

本次分析过程中，有两类操作被 **auto mode 安全分类器**拦截，理由都是同一句话：

> **[Code from External] This … executes code / SQL from the externally cloned repository
> `git@github.com:zhuimeng2026-hub/a7s-builder.git` without an explicit user instruction to run it.**

拦截不等于失败。下面的分析结论是在**只读**前提下（读文件、`git log`、`grep`、静态统计）得出的；凡是需要"实际跑一下"才能确认的数字，已在正文标为"未核对"，并在这里列出补做方案。

---

## TODO 1 · 跑生成器 `--plan`，核对生成计划与实际产物

### 被拦的命令

```powershell
cd D:\GitRepos\a7s-builder
node scripts/create.mjs --target D:\GitRepos\demo-product --preset launch-assistant --plan
```

（等价正式写法：`pnpm create:starter --target D:\GitRepos\demo-product --preset launch-assistant --plan`）

### 它实际做什么

- 入口 `scripts/create.mjs` 的 `create()`。
- 纯**读取**：遍历 `template/`、`modules/`，计算 `outputs` Map。
- `--plan` 为真时**跳过 `mkdir` 与所有写入**（`if (!values.plan) { … }`）。
- 唯一副作用：向 stdout 打印一行 JSON。

### 为什么值得确认

| 想确认的 | 当前只能"从源码推断" |
| --- | --- |
| `wouldWrite` 具体是多少 | 03 文档只写了 JSON 结构，没写真实数字 |
| Launch 预设是否真的装 7 个模块 | 来自 `presetFeatures` 常量，未跑 |
| `conflicts` / `upgrades` 在干净目标上是否为 0 | 未跑 |
| 需求推断 `--brief` 对中文输入的实际拆解 | 只读了正则，未验证 |

### 建议补做

```powershell
# 1) 列计划
pnpm create:starter --target D:\GitRepos\demo-product --preset launch-assistant --plan

# 2) 真正生成（新建目录，不改动本仓库）
pnpm create:starter --target D:\GitRepos\demo-product --preset launch-assistant

# 3) 在生成物里跑
cd D:\GitRepos\demo-product
pnpm install --frozen-lockfile
pnpm typecheck
pnpm dev        # 打开打印的 localhost，Use an example → Preview sample
```

**授权方式**：直接回复"允许在 D:\GitRepos 下运行 a7s-builder 的生成器"，或在 Claude Code 设置里加一条 PowerShell 权限规则。也可以你自己在提示符里敲 `! pnpm create:starter … --plan`，输出会直接进对话。

> **划界（2026-12-18 确认）**：这两个 TODO 的放行权只在**发起它们的那个会话**。别的 Claude 会话不得替跑——权限系统在原会话拦下的动作，换会话执行等于绕过那道决定。重启后请在 a7s-builder 所在的会话里直接放行，或由用户自行拍板。

---

## TODO 2 · 把 8 个 Commerce 迁移灌进内存 SQLite，数真实表/触发器

### 被拦的命令

```powershell
python -I "C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\probe.py" `
  "D:\GitRepos\a7s-builder\modules\commerce\commerce\migrations"
```

脚本内容（纯本地、`:memory:` 数据库、不联网、不写盘）：

```python
import sqlite3, sys, glob, os
db = sqlite3.connect(":memory:")
db.execute("PRAGMA foreign_keys = ON")
files = sorted(glob.glob(os.path.join(sys.argv[1], "*.sql")))
for f in files:
    with open(f, encoding="utf-8") as fh:
        db.executescript(fh.read())
    n = len(db.execute("select name from sqlite_master where type='table' and name not like 'sqlite_%'").fetchall())
    print("applied", os.path.basename(f), "->", n, "tables")

tables   = [r[0] for r in db.execute("select name from sqlite_master where type='table'    and name not like 'sqlite_%' order by name")]
triggers = [r[0] for r in db.execute("select name from sqlite_master where type='trigger'  order by name")]
views    = [r[0] for r in db.execute("select name from sqlite_master where type='view'     order by name")]
indexes  = [r[0] for r in db.execute("select name from sqlite_master where type='index'    and name not like 'sqlite_%'")]
print("TABLES", len(tables));   print(",".join(tables))
print("TRIGGERS", len(triggers)); print(",".join(triggers))
print("VIEWS", len(views), ",".join(views))
print("INDEXES", len(indexes))
```

脚本已在 `C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\probe.py`（仓库外，临时目录）。

### 为什么值得确认

静态统计（`Select-String` 数 `CREATE TABLE`）得到 50 条，其中 13 条是 `_mig0007_*` / `_mig0008_*` 临时快照表，推断净表数 37。但：

- `0006` 会 `DROP TRIGGER` 后重建 2 个；
- `0007` 建 11 个触发器后被 `0008` **全部 DROP**（已用文本比对确认：0008 的 DROP 列表覆盖 0007 的 11 个）；
- `0008` 自身建 22 个；
- 早期 4 个（`starter_session_created` / `starter_member_removed` / `starter_key_created` / `starter_key_revoked`）不在 0008 的 DROP 列表里，应保留。

推算 `4 + 22 = 26` 与 README 一致，但**推算是推算**。执行一次才能确认"26"是真的，也能顺带验证 0007/0008 的 table-rebuild 在真实 SQLite 上不报错——这直接关系到升级安全性。

### 同时可补的缺口

- README "43 distinct D1 tables"：需要把 5 个库（commerce / media / owner / rate-limit / waitlist）分别执行后合计。
- "Five credit controls" 的具体口径。

### 建议补做

```powershell
python -I "C:\Users\huawei\AppData\Local\Temp\a7s-schema-probe\probe.py" `
  "D:\GitRepos\a7s-builder\modules\commerce\commerce\migrations"
```

**风险**：极低。`:memory:` 数据库，脚本只读 `.sql` 文件，不执行仓库里的任何 JS。
**授权方式**：同上，回复允许或加权限规则。

---

## TODO 3（未拦截，但需要联网）· 验证依赖与 `cf` CLI 的真实性

这一类没有被拦，是我**没有主动去查**：

| 待验 | 方法 |
| --- | --- |
| `cf@1.0.0` 是否真是 Cloudflare 官方 CLI、是否已取代 wrangler | `https://developers.cloudflare.com/cf/llms.txt` |
| `react@19.2.7`、`vite@8.4.2`、`@tanstack/react-start@1.170.1`、`@waffo/pancake-ts@0.30.0` 是否可安装 | `npm view <pkg> versions` 或在生成项目里 `pnpm install --frozen-lockfile` |
| README 的 `GPT-6.3-Astra` 等模型声明是否属实 | 与 A7s 的实际服务端点比对 |

## TODO 4 · 跑测试面（重，需环境）

```powershell
cd D:\GitRepos\a7s-builder
pnpm test                                          # 根目录 22 个 *.test.mjs
node --test scripts/media-launch.integration.mjs   # 需要 Python 3 + ffmpeg/ffprobe(libass)
cd website; pnpm install --frozen-lockfile; pnpm test; pnpm build; pnpm test:e2e
```

Windows 上需注意历史问题：符号链接权限（v1.1.1 修过）、路径分隔符。

---

## 对本次分析结论的影响

| 结论 | 是否受拦截影响 |
| --- | --- |
| 仓库定位、结构、模块列表、CLI 参数 | 不受影响（全部来自源码） |
| Commerce 37 表 / 26 触发器 | **推断值**，未执行验证 |
| 43 表 / 5 credit controls | 未验证 |
| 生成计划 JSON 的具体数字 | 未验证 |
| 安全头、限流、密钥处理、绑定校验 | 不受影响（读代码） |
| 风险评估中的"文档口径差异" | 部分依赖 TODO 2 的结果 |
