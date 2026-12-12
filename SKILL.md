---
name: ai-website-playbook
description: >-
  Use when building, releasing, operating, auditing or cleaning up a self-hosted
  content website (Node/TypeScript + PostgreSQL + systemd + nginx behind a CDN),
  especially with worker or executor nodes, an idle-suspending sandbox, an English
  or multi-language edition, or sibling static sites on the same origin. Triggers:
  releases that must stay identical across local repo, GitHub, every server and
  the live site; reader-facing 502/503, 429 or slow pages under load; queue
  backlog, silently idle workers, frozen nodes, drifted configs; login throttling,
  CSP, response headers, dependency advisories; safe cleanup, migration, rollback
  and real-browser acceptance without touching production buttons. 适用于自托管
  内容网站的构建、发布同步、读者面韧性、队列与节点运维、多语言版、同源静态站、
  安全加固与只读审计、清理、回滚、浏览器验收。
---

# AI Website Playbook

一套让「人 + AI Agent」都能照做成功的自托管网站全流程操作手册。它把一组真实生产站点（2026 年上线：一个 AI 驱动的内容聚合主应用、同源的两个静态站、一个第三方评论服务；一台小规格读者机承载 nginx / PostgreSQL / api / web，另有多台执行节点，其中含会自动挂起的沙箱；站点前面有 CDN）的构建、发布、运维、读者面韧性、多语言、安全与清理纪律，提炼成可复做的通用步骤。单机单站同样适用——多节点、多语言、多站点章节按需取用。

**怎么用本 skill**：

- 正文是主干流程，按章节顺序执行即可；每一步给出可直接复写的命令（`<>` 为占位符，替换成你自己的值）。
- 细化文档在 `references/`，正文相应章节会指过去：

| 文档 | 内容 |
|---|---|
| `references/deploy-runbook.md` | 部署全流程：前置门 → 发布 → PR → 上线（读者节点 + 执行节点）→ 验收 → 回滚 → 24h 观测 |
| `references/topology-and-roles.md` | 角色与拓扑：`WORKER_ROLE`、连接预算、角色窗口、沙箱保活、模型池、带外通道 |
| `references/reader-resilience.md` | 读者面韧性：四层防线、公共缓存、限速、周期任务预算、PostgreSQL 覆盖层 |
| `references/multi-site-static-release.md` | 同源多站点与静态站：隔离、响应头与 CSP、边缘配置即代码、原子发布、体积预算 |
| `references/i18n-operations.md` | 英文/多语言版：strict 口径、成对开关、队列优先级、可见文本验收 |
| `references/incident-cases.md` | 故障案例库（42 条：现象 / 根因 / 定位 / 修复 / 防回归） |
| `references/security-review-checklist.md` | 安全审查与只读审计清单（凭据、SQL、SSRF、依赖、响应头、会话、systemd、仓库卫生） |

**参考架构**（后文所有章节以此为准，替换成你的等价物）：

```
                    浏览器
                      │ https
              ┌───────▼─────────┐
              │  CDN / 反代层     │  TLS、边缘缓存、真实访客 IP 还原
              └───────┬─────────┘
        https://example.com/  （同一个源）
              ┌───────┴──────────────────────────────────┐
              │ 源站 nginx（读者节点，小规格）               │
              │   /<app>/      主应用（SSR + API）          │
              │   /  /<site>/  静态站（原子符号链接发布）    │
              │   /comment/   第三方评论服务                │
              └───────┬──────────────────┬────────────────┘
              api · web · PostgreSQL    公共缓存 + systemd 单元/定时器
                      ▲
        ┌─────────────┴───────────────┐
        │ SSH 隧道（数据库 + 模型网关）  │
   执行节点 ×N（无 git，按 SHA 更新）
   WORKER_ROLE = all | coordinator | content-executor | fetcher | media
   （含会自动挂起的沙箱节点 → 活动租约保活）

   本地仓库 ──构建 + git archive 包──▶ 读者节点
      └──────按 SHA 的归档包──────────▶ 各执行节点
      └────分支 + PR + required checks─▶ GitHub main（发布对象 = 合并提交）
```

---

## 0. 安全门与行动纪律（任何动作之前）

这一节是纪律层，优先级高于后面所有技术步骤。

### 0.1 先读治理文档，数字当场重测

- 动手前先读仓库自己的治理文档（agent 说明、发布同步政策、读者内容政策、清理政策）。**任何门槛、计数、命令都以代码和治理文档为准**；文档里的数字（阈值、并发、行数）一律当场重测，不抄旧值，更不凭记忆写。
- 结论分三级标注：**已验证**（读通完整路径或线上实测）/ **静态判断**（代码形态成立但未追到运行期）/ **待确认**（需要服务器或面板信息）。没跑过的检查写「未验证」。

### 0.2 分级动作协议

| 级别 | 动作类型 | 要求 |
|---|---|---|
| L1 只读 | `git status/log/diff`、`systemctl status/list-*`、读配置、`curl` 健康检查、EXPLAIN、日志查询、漂移核对脚本 | 随时可做，产出要带证据 |
| L2 提案 | 任何删除/移动/轮换/清理：**只出清单不执行** | 每条列 target / why / risk / rollback，逐条确认后才动 |
| L3 执行 | 部署、重启服务、迁移、改配置、角色切换、改数据库参数、删文件 | 前置门全过 + 逐条授权 + 当场验收 |
| L4 禁区 | force push 主干、跳过必需检查、`docker compose down -v`、未经 dump 删库、清审计数据制造吞吐；**中途 kill 或并发跑部署**；绕过读者保护或限速 | 不做，无例外 |

- 清理类输出永远先出白名单（见 §9），**站长/用户逐条确认后才执行**；未确认的一律不动。
- 历史文档（审计、事故记录、changelog）**只增不改**。
- 维护窗口安排在**低流量且资源充足**时段；读者可用性永远优先于历史回填、工具升级、诊断和清理。不得通过清除未知状态回执、绕过保护机制或盲目提高并发来「制造吞吐」。

### 0.3 并行工作共存

多个代理/工作流同时作业时：

- 维护锁互斥（`O_CREAT|O_EXCL`，见 §5.4）；各自独立分支 + PR；同一文件冲突就 fetch + rebase。
- 不改别人的草稿与未提交改动（提交只点名自己的路径）；**邻居站点的文件与服务零接触**。
- 安全类排查的伦理边界写死：只做无害探测、不带攻击载荷、密钥证据脱敏、sshd/防火墙类改动只出提案。

### 0.4 密钥纪律

- 密钥只存在于服务器 `.env`（或等价密钥服务）；**绝不进仓库、文档、日志、提交信息、聊天输出**。
- `.env`、`.data/`（运行数据）、密钥文件一律不提交；发布包与备份按 §4.3 排除清单排除。
- 公开仓库 / 公开文档里一律使用占位符（`<user>@<host>`、`https://example.com/<app>`），不出现真实主机名、IP、密钥路径、凭据服务商。
- 审计件、含本机路径的清理计划**不进公开仓库**（放工作区的 `docs/history/`）。

### 0.5 如实报告

- 发布成功与否以**逐字节核对 + 每台机器的 `.release` 标记 + 线上健康端点**为准，不凭退出码、不凭「脚本没报错」。
- 推送/发布失败就报失败，写清卡在哪一步、错误原文是什么；**不假推、不假绿**。
- SSH 无法连接、脚本不可达、某节点未盘点——照实说「未能验证」，宁可漏报不猜。
- 核对脚本「跑不动」绝不能算通过：退出码要区分「无漂移 / 有漂移 / 这台机器核对不了」。

### 0.6 AI Agent 附加纪律

- 只发只读命令，除非对当次会话已有明确授权；所有命令静默执行，不弹独立终端窗口。
- 改动前先完成安全扫描（本项目要求扫描完整通过；扫描器报资源不足等「未得出完整结论」时，**不得宣称项目级安全结论**，也不触发真实推送）。
- 委派给子代理的结论，进报告或交付物之前必须自己回代码复核；长会话里子代理的结果可能丢失，关键数字自己读。
- 真实浏览器验收时严禁误触生产按钮（见 §10.3）。

---

## 1. 技术选型与代码结构

### 1.1 推荐栈

| 层 | 选型 | 理由 |
|---|---|---|
| 语言/运行时 | TypeScript 全栈 + Node.js | 前后端同语言，类型检查可跨端复用 |
| 仓库形态 | npm workspaces monorepo | `apps/api`、`apps/web`、`apps/worker`、`packages/backend`（共享领域逻辑）各自可独立构建与测试 |
| 数据库 | PostgreSQL | `GROUPING SETS`/部分索引/触发器/行级锁等治理手段齐全；迁移用编号递增的 SQL 文件 |
| 前端 | React Router（Framework 模式，Vite 构建） | 支持 `BASE_PATH` 子路径部署（如 `https://example.com/<app>/`），**BASE_PATH 是构建期变量**，改了不重建不会生效 |
| 队列 | PostgreSQL 任务队列（pg-boss 类） | 与业务同库；角色决定注册哪些处理器；优先级可按作业种类设置 |
| 部署 | 一台源站（nginx + systemd）+ N 台执行节点，前置 CDN | 读者机只做读；重活挪到执行节点；nginx 静态反代 + `nginx -t` 门禁 |
| 静态站 | 零构建静态文件 + 原子符号链接发布 | 同源挂载；发布成本低到可以每次都走完整验收 |
| CI | GitHub Actions，必需检查 strict | `check`（typecheck + tests）与 `docker` 两类，**对管理员同样生效** |

### 1.2 目录结构模板

```
repo/
├── apps/api/                 # HTTP 服务（Fastify/Hono 均可）
│   └── src/routes/admin.ts   # 后台路由（全部经同一个鉴权包装）
├── apps/web/                 # 前端（构建产物带 BASE_PATH）
│   └── tests/                # 前端测试（node --test 可跑）
├── apps/worker/              # 队列执行入口（按 WORKER_ROLE 注册处理器）
├── packages/backend/         # 共享领域逻辑（db、jobs、publication、editorial）
├── database/migrations/      # NNNN_描述.sql，编号递增追加
├── industry/                 # 行业数据：changelog.json、信源表、主题词表、特性开关
├── scripts/
│   ├── smoke.ts              # 只读冒烟脚本（--base 可指本地或线上）
│   ├── migrate.ts            # 迁移执行器：每个迁移独立事务
│   └── backfill-*.ts         # 大回填：分批/游标/可续跑（不进迁移）
├── deploy/<app>/
│   ├── deploy.sh             # 默认 DRY-RUN；--apply --rev=<merge SHA> --web-prebuilt
│   ├── verify-deploy.sh      # 逐项验收清单脚本
│   ├── verify-github-sync.sh # 本地↔GitHub 逐字节核对
│   ├── verify-config-drift.sh# 机器侧单元/.env 键名与仓库是否一致（只读）
│   ├── rollback.sh           # 默认 DRY-RUN 回滚计划
│   ├── nginx/                # /etc/nginx/conf.d 片段（随部署同步）
│   ├── public-cache.conf     # http 级缓存路由表（不随部署同步的手工层，见 §6.2）
│   ├── systemd/              # 单元与定时器
│   └── bin/                  # 预热、读者闸门、角色窗口、保活脚本
├── docs/                     # 政策文档；docs/history/ 审计/事故/清理文档，只增不改
└── .github/workflows/check.yml
```

### 1.3 结构纪律

- **迁移按编号追加**，每个迁移独立事务（`sql.begin`）；迁移失败即中止、不重启服务。迁移单事务里 `CREATE INDEX CONCURRENTLY` 不可用，大索引构建要锁写表，必须选低流量窗口并如实声明代价。
- **CI 定义双份逐字节同步**：仓库内 `.github/workflows/check.yml` 与 `tooling/ci-check.yml`（或等价镜像）必须完全一致，用 `diff` 当场核对。
- **测试库命名硬规则**：测试套件启动时校验 `DATABASE_URL` 库名必须以 `_test` 或 `_ci` 结尾，否则直接拒绝运行。
- **角色 → 作业组是纯函数**（`workerPlan()` / `jobGroups()`），被单测钉住，不写在 `if/else` 链里（见 `references/topology-and-roles.md` §1）。
- **每个周期任务都有预算**：`statement_timeout` + `lock_timeout` + 条数上限，超时跳过并写结构化日志（见 §6.4）。
- **配置解析 fail closed**：连接池这类预算写错就报错，不回落默认值；反过来，关某个功能前先读它的解析代码——有的旋钮把 `0` 当「没设」。
- **机器侧配置进仓库**：systemd drop-in、nginx 片段、手工安装层的装法与回滚；漂移核对脚本只读，且区分三种退出码。
- **依赖锁精确版本**；有安全公告时逐个判断可达性再决定升级、覆盖还是移除（见 `references/security-review-checklist.md` §K）。

---

## 2. 本地构建与校验

### 2.1 本地起站序列

```bash
npm run env:init                          # 生成 .env（密钥只落本地）
npm run db:up -- --daemon                 # 起本地 PostgreSQL（Docker 或本机）
DATABASE_URL=postgres://…/<app>_dev npm run db:migrate
npm run build -w @<scope>/web             # BASE_PATH=/app 是构建期变量
BASE_PATH=/app npm run dev                # 本地预览
```

判据：`schema_migrations` 表行数 = `database/migrations/` 文件数（**编号跳号不算漏跑**）；`/api/health` 返回 `ok:true, db:ok`。

### 2.2 验证梯子（逐级失败即停，禁止跳级）

```bash
# 第 1 级：类型检查（全部 tsconfig 工程 + web）
npm run typecheck

# 第 2 级：数据库测试（先建专用库；库名必须 _test/_ci 结尾）
createdb <app>_test
DATABASE_URL=postgres://…/<app>_test npm run db:migrate && npm test

# 第 3 级：前端构建 + 前端测试（只在发起部署的那台机器上构建）
npm run build -w @<scope>/web
node --test apps/web/tests/*.test.ts

# 第 4 级：只读冒烟（对本地或线上都安全）
node scripts/smoke.ts --base https://example.com/<app>
```

- 冒烟脚本必须是**只读**的（GET 校验、内容断言），对生产零副作用，因此可在部署后直接对线上跑。
- 改了 prompt/锚点类内容文件后，补跑对应的 lint 与 anchors 校验命令。
- 每级失败先修本级，不许带着红基线往下走。

### 2.3 静态站的梯子

```bash
node scripts/prepare-release.mjs      # 提交前必跑：重算资源指纹（?v=）与 sitemap 日期
node scripts/prepare-release.mjs --check
node --test "tests/*.test.mjs"
node scripts/check-vendor.mjs         # 三方库 sha256 与 dependencies.json 一致
node scripts/check-links.mjs
node scripts/check-bytes.mjs          # 体积预算，期望 BUDGET OK
```

Windows 上用 Git Bash 跑构建时，涉及容器或路径映射的命令前加 `MSYS_NO_PATHCONV=1`，否则 Git Bash 会把 `/xxx` 改写成 Windows 路径。

---

## 3. 变更与发布流程（GitHub 侧）

### 3.1 分支与 PR 规则

- 一切变更走分支 + PR；**禁止 force push，禁止改写已上线历史**。
- `main` 受分支保护或 ruleset 保护：以仓库的**实际配置**为准。现状是三个代码仓库都不能直推 `main`——PR 必须先与 `origin/main` 同步，通过 required checks（`check`、`docker`，strict 语义）后合并（squash）；**管理员同样受规则约束**，禁止 `--admin`、跳检查。只有明确允许直推的仓库（如纯展示的资料仓库）例外。
- 仓库里若仍保留「快进推送发布脚本」，只在分支保护允许直推时可用；被拒（`push declined due to repository rule violations`）就改走 PR，不换令牌、不绕过。
- 合并后的 **merge SHA 就是发布对象**：部署、tag、changelog 都锚定它。

### 3.2 CI 抖动处置路径

时序敏感的并发观察测试在 CI 负载下会抖动（真实案例：5 秒观察窗的锁等待测试，同一树哈希一次绿一次红）。处置顺序：

1. 先 `gh run rerun <run-id> --failed` 重跑失败 job（只重跑同一提交，不动任何代码）；转绿即恢复基线，到此为止。
2. 仍红则**修测试稳定性**而非跳过检查：加长观察窗 deadline；把依赖查询文本匹配的谓词（如 `query LIKE '%FOR KEY SHARE%'`）换成确定性阻塞判定：

   ```sql
   -- 确定性判"这个连接正被阻塞"：不依赖等待事件文本
   datname = current_database()
     AND pid <> pg_backend_pid()
     AND cardinality(pg_blocking_pids(pid)) > 0
   ```
3. 超时抛错时附上当时 `pg_stat_activity` 快照（pid / wait_event_type / query 前 80 字符），便于下次定位。
4. 按正常 PR 流程过 check + docker 后合并；**任何情况下不跳过必需检查**。

### 3.3 同轮 changelog 与版本 tag

- 每个可感知变更**同轮**更新 `industry/changelog.json`（从读者/管理员视角描述结果，不写组件名与环境变量）。两层账不要混：**提交台账**逐条记提交，**更新日志**只记读者看得见的变化。
- 版本号由 changelog 推导（`major: true` 的条目开一个大版本，其余按时间递增修订号），不手写；每个版本一个附注 tag，大版本另建 GitHub Release 页。
- tag 同步交给工作流：`changelog.json` 变更触发，动作钉到提交 SHA，job 用 `contents: write`。坑：runner 默认没有 git identity，`git tag -a` 会直接失败——先配置身份。紧急修复当轮也要回收为源码 + PR，不留线上手改。

### 3.4 README 与媒体资产

- GitHub 内嵌视频只认 `user-attachments` 链接；**草稿里上传而不提交的附件会被回收**（出现过 404）。把素材上传到一个**已提交并锁定**的归档 issue/评论里再取链接；替换时只换 uuid，不要整条 URL 当 uuid 替换。
- 视频、大图**不要进 git 历史**：每换一版旧版就永久留在历史里，克隆和 CI 全量拉取都要下载。放 Release 附件或专用媒体仓库，README 用直链。
- 体积预算用脚本断言（如按需影片 ≤ 10 MB）；README 里的数字表若被测试按行标签读取，改文案不能改标签。

---

## 4. 部署同步（读者节点 + 执行节点）

> 细节全流程见 `references/deploy-runbook.md`，此处是主干。

### 4.1 四端身份核对（发布前后都要做）

发布是否成功以四端一致为准，**不能用本地 Git HEAD 代替服务器侧证据**：

| 端 | 核对方式 |
|---|---|
| 本地源码 | `git rev-parse HEAD` |
| GitHub | `git ls-remote origin main` |
| 服务器部署标记 | 逐台 `sudo cat /opt/<app>/.release` —— 必须读**完整 40 位 SHA**；无 git 的执行节点也要读树上的版本标记 |
| 线上行为 | `curl https://example.com/<app>/api/health` 的 `ok/db/release` |

以裸 bundle 或 `git archive` 解包部署的节点，工作树的 Git HEAD 可能停在旧提交；health 的 `release` 字段也未必读的是 `.release` 文件——先确认它读哪里，再拿它当证据。

### 4.2 部署流程

```bash
# 1) 演练（默认 DRY-RUN：核对 rev、包成员数、排除路径，不碰线上）
bash deploy/<app>/deploy.sh --web-prebuilt

# 2) 正式上线（rev = 本轮合并提交；SSH 目标与密钥经环境变量注入，不写死在脚本里）
<APP>_SSH_TARGET=<user>@<host> <APP>_SSH_KEY=<key路径> \
  bash deploy/<app>/deploy.sh --apply --web-prebuilt --rev=<merge SHA>

# 3) 验收（不凭退出码）
bash deploy/<app>/verify-deploy.sh
bash deploy/<app>/verify-github-sync.sh        # 本地↔GitHub 逐字节
bash deploy/<app>/verify-config-drift.sh       # 机器侧单元 / .env 键名 vs 仓库
node scripts/smoke.ts --base https://example.com/<app>
curl -s https://example.com/<app>/api/health   # ok:true / db:ok / release = merge SHA
```

### 4.3 部署硬规则（违者会直接造成读者面事故）

1. **前端只在发起部署的机器上构建**（`--web-prebuilt` 或等价开关）。不带它，脚本会在生产机上跑 `vite build`，小规格机器当场被打满。
2. **绝不 kill 正在跑的部署**：它走回滚，回滚是把整棵树的快照解包回去（上万个小文件），低 IOPS 盘上要十几分钟、期间 IO 打满到连 sshd 都发不出 banner。要么等它跑完，要么从一开始就别启动。
3. **绝不并发跑两个部署**：一个在解包、一个在快照，互相踩坏，归档定时器被留在 stopped。
4. **部署前确认主库有余量**：`/proc/pressure/io` 已接近饱和时，部署的每一步都会被 IO 等待拖长、验收也跑不完；先停后台大户（执行器 worker、长扫描），部署完再按需起回来。

### 4.4 部署脚本必备护栏（自己写部署脚本时逐条对照）

- **默认 DRY-RUN**，`--apply` 才动手；`--rev` 显式指定发布对象。
- 传输用 `git archive` 打包上传解包，排除 `node_modules/ .data/ .env .git`；解包前先检查包里确实没有这些路径。
- 开工先**暂停归档类定时器 + 原子取得维护锁**（`O_CREAT|O_EXCL`，见 §5.4）。
- 代码快照回滚点：改动前整树快照，构建/验收失败自动还原。
- **新目录必须从旧目录带上 `.env` 与 `.data/`**：它们不在 git 里；缺 `.data/` 时启用 `ProtectSystem=strict` 的单元会以 226/NAMESPACE 失败。
- **目录切换分两条命令**，每条之后 `test -d` 校验、失败立即回退。`mv app app-prev && mv stage app` 串成一条，第二段失败就把应用目录弄丢了。
- 解包后把部署树的 `.git` HEAD 对齐本次 rev，否则漂移核对会把仓库里已有的新单元判成「仓库里没有」。不盲拷别的机型的模板单元（按机型开关）。
- **迁移门在重启门之前**，而且部署序列必须包含迁移：漏跑迁移时新代码读不到新列，所有页面接口一起 503。
- `nginx` 配置变更先 `nginx -t`，通过后才 `systemctl reload nginx`；不过即还原不 reload。旧 worker 仍沿用旧连接、限流或白名单不生效时改用 `restart nginx`。
- **角色化节点跳过无关单元**：如 readers-only 节点自动跳过 worker 重启；常驻单元清单集中在一处定义。
- 重启后对读者面做预热（入口页 + 聚合接口，每种语言都要），再收尾。

### 4.5 执行节点更新

执行节点通常没有 git 检出，只经 SSH 隧道连主库和模型网关：

- 按 SHA 拉归档包解包覆盖（**不带 `--delete`**）→ `npm ci` → 重启 worker。
- **每次发布逐节点回读版本**：节点树会漂移，有节点曾停在 11 天前的提交，期间所有修复都没生效。
- 停 worker 可能要等 SIGTERM 超时后 SIGKILL（约 60 秒），`restart` 看起来像失败——等完再判。
- 升级后新旋钮的默认值可能变化（如某条腿的并发从默认 1 变成默认 0）：升级清单里写明必须显式设置的键，升级后读回进程环境。

### 4.6 回滚预案

- 脚本内置：构建失败自动整树还原快照；验收不过自动还原 `.env` 备份并打印回滚命令。
- 独立回滚脚本默认 DRY-RUN 打印计划，确认后 `--apply`。回滚 = 目录改名切回 + 重启，不是在线上 `git revert`。
- 数据库默认保留；**真要删库回滚前强制 `pg_dump`**；禁止 `docker compose down -v`（卷里是数据库、上传件与证书）。
- 多 PR 迭代时**每轮独立部署窗口**，不把两轮改动混进同一次上线。

---

## 5. 运维：角色、连接预算、定时器、带外通道

> 细节见 `references/topology-and-roles.md`。

### 5.1 节点角色

- `WORKER_ROLE` 决定节点注册哪些作业组：`all` / `coordinator` / `content-executor` / `fetcher` / `media`。读者节点是 readers-only（只跑 nginx / api / web，worker 停着）。
- **集群里必须恰好有协调者**（`all` 或 `coordinator`）。没有它，定时任务到期无人领取，表现为「今天没有更新」，而日志里没有任何报错。
- 切角色前看角色表：`fetcher` 会把正文抽取一起关掉；分时段角色由定时器改写 `.env`，**手工改的角色会在下一个窗口被覆盖**。
- **disabled 单元 ≠ 无效资产**：按角色休眠的单元是设计的一部分，勿清理。

### 5.2 配置覆盖链

应用配置生效链（高 → 低）：**systemd drop-in 的 `EnvironmentFile` > 单元 `Environment=` > 应用 `.env`**。改了 `.env` 没生效的最常见根因就是被 systemd 覆盖。验收必须读**进程实际环境**：

```bash
systemctl show <app>-api --property=MainPID
sudo tr '\0' '\n' < /proc/<MainPID>/environ | grep -E 'DATABASE_POOL_MAX|PGBOSS_POOL_MAX'
```

数据库参数另有一层：**`ALTER SYSTEM` 写入的 `postgresql.auto.conf` 覆盖所有 `conf.d`**（见 §6.5）。

### 5.3 连接预算与并发

- 主库 `max_connections` ≥ 所有节点连接池之和 + 读者 api/web + 运维余量。执行节点要**显式写小池**（如数据库 2、队列 2）；不写就是默认值，三台执行器就能把小内存机的连接数打满。
- **提高并发前先对账池上限**：并发 4 而池仍是 2，结果是把吞吐全耗在重连上。并发宁小勿大：`+1` 槽级别，附资源余量证据与回退条件。
- 内容吞吐的天花板通常是**模型额度**（免费档 429），不是服务器；四台机器 CPU 都闲着时加并发只会多撞 429。

### 5.4 定时器与维护锁

```bash
systemctl list-timers --all          # 巡检所有 timer
systemctl cat <app>-archive.timer    # 看定义
```

- 部署窗口先 `systemctl stop` 归档类 timer，收尾恢复；恢复后确认 `active + enabled`。
- **维护锁协议**：以 `O_CREAT | O_EXCL` 原子创建锁文件（如 `/var/lib/<app>-maintenance/owner.json`，内容含 owner 与时间）。拿到锁才可维护；发现锁属于别人、或无法确认排空，**立即停止维护**。
- **禁止**按时间推算、SSH 断连、PID 消失、数据库无连接等间接信号推断「对方已结束」并删锁。

### 5.5 会自动挂起的沙箱节点

- 按需沙箱按「**外部活动**」判空闲（如 30 分钟，免费档固定不可调）。**进程在跑不等于有人在用**；挂起时进程被冻结、不领队列，而单元状态看起来仍是 active。
- 保活 = **活动租约**：TTL 取上限，续租间隔远小于空闲阈值（如 10 分钟续 1 小时）；显式的 stop/suspend/restore 会让租约失效，操作后立刻重续。
- 做成**三层冗余**：主库侧守护单元定期唤醒；续租定时器**装在两台不同的常驻机**上；沙箱内单元 `Restart=always`、`StartLimitIntervalSec=0`、enabled，数据放持久盘。
- 保活用的凭据轮换必须同步**所有**读取点，漏一处就静默退化成「进程在跑、每分钟 401」。保活组件要有有人看的健康判据。
- 判别是否被冻过：平台的「本次运行开始时间」是否被刷新；队列里到期未取的周期触发任务是否堆积。

### 5.6 日志治理

```bash
journalctl --disk-usage                                   # 现状
sudo journalctl --vacuum-size=500M                        # 控量（不手工删日志文件）
sudo journalctl -u <app>-api --since today | grep -c 57014 # 超时计数
```

- 日志**不可再生**，只控量不手删。
- **静默失败是诊断缺口**：审查每个快照/后台刷新/周期任务的失败分支——失败必须落一条结构化 warn 日志（含错误码与被跳过的明细），否则故障期间服务端零痕迹。

### 5.7 nginx 纪律

```bash
sudo nginx -t && sudo systemctl reload nginx   # 先测后重载，失败即还原不 reload
```

- 配置片段**先进仓库再部署**；只活在服务器上的配置谁也无法照仓库重建。
- `add_header` 不被子 location 继承：子 location 一旦自己加头，父级的安全头全部丢失（见 `references/multi-site-static-release.md` §3）。
- 限速桶不能把自己的数据请求和 prefetch 算进去；回环（部署验收、预热器）不计数（见 §6.3）。

### 5.8 资源压力观测（PSI）

```bash
cat /proc/pressure/io      # some / full 接近 99% 且持续数分钟 = 饱和，不是尖峰
cat /proc/pressure/memory
df -h /
```

- 后台重聚合/快照刷新前设**资源门槛**（IO/内存/磁盘余量），不满足即跳过本轮（自愈，只是延迟）。
- 小内存读者机的瓶颈通常是**磁盘 IO**：load 很高而 CPU 很低，就是它。缓解顺序：停执行器 worker（几分钟内恢复）→ 把重活挪走 → 最后才考虑升配。

### 5.9 SSH 不可用时

22 端口不通，按这个顺序排查：

1. **先读 `/proc/pressure/io` 与 load**：IO 饱和时 sshd 连 banner 都发不出——这不是防火墙。
2. **再看本机 `~/.ssh/config`**：指向已下线机器的 `ProxyCommand` / `ProxyJump`，会让所有到某主机的连接表现为 banner 超时。
3. **最后才看 fail2ban / 安全组**。

连不上时走**带外通道**，平时就验证一遍：云平台的「运行命令」（走 VM 代理，不依赖 22）、另一台能连的节点做跳板、沙箱平台的 exec API。

---

## 6. 读者面韧性与性能治理

> 细节与完整案例见 `references/reader-resilience.md`。目标判据：**只要一个页面曾经成功返回过，后台再忙也必须先把那一版给读者，而不是 503。**

### 6.1 四层防线

| 层 | 作用 | 最容易出错的点 |
|---|---|---|
| nginx 公共缓存 | 源站慢或挂时先给上一版 | 缓存路由漏掉某个语言前缀；`inactive` 太短；`must-revalidate` |
| 准入限速 | 单访客 / 爬虫 / 连接数分桶 | 把自己的数据请求算进读者桶 |
| 应用读闸 | SSR 预算、`statement_timeout`、stale fallback | 冷缓存首查超预算 → 部署后不预热 |
| 读者优先闸门 | 读者面一红就停后台腿 | 误杀读者查询的「粗暴杀慢查询」 |

### 6.2 公共缓存

- 开 `proxy_cache_use_stale error timeout updating http_500 … 504` + `proxy_cache_background_update`，并输出缓存状态头（如 `X-<App>-Public-Cache`）。
- `use_stale` **只在有条目时**救得回来：条目被回收就只能把源站的 5xx 原样吐给读者。`inactive` 取小时/天级，部署或重启后预热入口页。
- 缓存路由表必须覆盖**每种语言前缀**与数据接口；带 `Authorization` 的请求一律绕过，后台路径不进名单。
- 缓存路由表（http 级 map）与随部署同步的 conf.d 片段是**两个东西**：不随部署同步的那一层，把装法、备份、回滚写进文件头，并纳入漂移核对。
- 应用侧缓存头**不要追加 `must-revalidate`**：s-maxage 一过，nginx 必须阻塞回源，后台刷新全部作废。用 `stale-while-revalidate=<60..600>, stale-if-error=86400`。

### 6.3 限速不要打到自己人

- 一个读者一屏会 prefetch 十几条、再发若干数据请求。页面级给到 10r/s + burst 30 这个量级，把便宜且自带应用层限流的数据接口从页面桶豁免，连接数上限留够（如 16）。
- 限速键用**真实访客 IP**：CDN 后面必须在 nginx 还原（`real_ip` 配置进仓库）。应用侧推导访客地址时注意 CDN → nginx → 应用的 XFF 末跳是 CDN 边缘地址，不处理就是所有访客共用一个桶。

### 6.4 周期任务必须有预算

- 每个周期任务（sweep、对账、统计、告警聚合）都要 `statement_timeout` + `lock_timeout` + 条数上限，超时跳过本轮并写日志。
- **多组读不要放进同一个事务**：一条超时会把其余已查出的组一起回滚。每组独立只读事务、各给预算。
- **缓存新鲜期必须长于预热节拍**：预热每 10 分钟打一次、`freshMs` 也是 10 分钟，等于每次都重算全表聚合。
- 队列按种类设优先级：慢种类排在队头会堵住快种类（FIFO 饥饿）。
- 读者保护型 kill 要精确：只终止「活动超过阈值且 SQL 命中特定模式」的会话；「杀所有超过 N 秒的查询」会误杀读者查询，反而制造 503。

### 6.5 PostgreSQL 的覆盖层与小内存机

- 改 `conf.d` 没生效，或出现自己没写过的值（如 `commit_delay=2000`——每次提交停 2 秒），先查 `pg_settings` 的 `source`：`ALTER SYSTEM` 层覆盖一切。
- 重启要重启**真正的集群单元**（带版本号的 `postgresql@<ver>-main`）；`postgresql` 只是 umbrella。
- 小内存机的合理 `max_connections` 有上限（如 80），前提是各执行器的池压到 2/2；重启集群 1–2 分钟停机，之后 API 冷启动还要 2–3 分钟。
- 表膨胀会让简单查询扫几百秒：部分索引 `CREATE INDEX CONCURRENTLY` + 例行 vacuum。

### 6.6 性能治理方法论

**EXPLAIN 复现要用应用同款会话设置**（`statement_timeout`、`work_mem`、`jit off`、`enable_sort` 等），否则耗时与计划都不可信：

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY;
SET statement_timeout = '35s';
SET work_mem = '16MB';
SET jit = off;
SET enable_sort = off;
EXPLAIN ANALYZE <生产同款SQL>;
```

已沉淀的根因模式（完整版在案例库）：

| 模式 | 现象 | 要点 |
|---|---|---|
| 配置被覆盖链压扁（案例 6） | 读者聚合卡死、health 超时 | systemd drop-in 覆盖 `.env`；验收口径是进程环境 |
| 无时间下界的全表聚合 + 静默失败（案例 7、8、15） | 后台永远「正在生成」 | 加时间下界或预聚合派生表；失败分支必须有日志；`57014`/`55P03` 纳入 stale 可用集 |
| 派生表多条写路径（案例 9） | 回填的数不传播、写入被拖慢 | 传播触发器建在派生表本体；外键索引；大回填走独立分批脚本 |
| 周期任务无预算（案例 23） | 每隔几分钟盘被一次全表扫打满 | 预算 + 独立事务 + 新鲜期长于预热节拍 |
| 重活挤在读者机（案例 19） | 读者面雪崩 | 重活挪到执行节点；并发宁小勿大 |

慢查询可观测性分级：

| 手段 | 风险 | 步骤 |
|---|---|---|
| 开慢查询日志 | 低（只 reload） | `ALTER SYSTEM SET log_min_duration_statement='2s'; SELECT pg_reload_conf();`（注意 journal 增量；记得改回去——`ALTER SYSTEM` 层会一直覆盖） |
| 装 pg_stat_statements | 高（要重启 PostgreSQL） | `shared_preload_libraries` + `CREATE EXTENSION`；维护锁协议 + 低流量窗口 + 逐条确认 |

---

## 7. 同源多站点与静态站发布

> 细节见 `references/multi-site-static-release.md`。

### 7.1 同源的风险与隔离

多个站点挂在同一个域下（`/`、`/<site>/`、`/<app>/`、`/comment/`）时，**同源 = 同权限**：任何一个站被注入脚本，都能带着后台 Cookie 调用主应用的后台接口。按成本从低到高隔离：

1. 每个站点强制自己的 CSP（没有内联可执行脚本的静态站成本最低）。
2. 第三方 SDK 放进 `sandbox` iframe（不带 `allow-same-origin`），或只在用户主动选择后加载。
3. 后台会话 Cookie 的 `Path` 收到应用前缀（如 `/<app>`）。
4. 中期：把带后台的应用迁到独立子域。

### 7.2 边缘 nginx 配置即代码

- 权威配置必须在仓库里（不是 `.example`）：HTTP 块只留 ACME 挑战 + 301；公共 location 抽成 snippet 供两个 server 共用——两份近乎重复的 server 块必然漂移。
- **一个响应头只由一层下发**。冲突的 `X-Frame-Options`（`DENY` 与 `SAMEORIGIN` 并存）浏览器多半直接忽略；多条 CSP 取交集。
- Report-Only 的 CSP 不配上报地址等于没有 CSP。上线顺序：Report-Only + `report-uri` 观察两周 → 强制。策略按站定制。

### 7.3 静态站发布链

```bash
node scripts/prepare-release.mjs            # 提交前
# 推分支 + PR → CI 全绿 → 合并
git fetch origin && git reset --hard origin/main
node tools/deploy-release.mjs <site>        # 干净工作区 + 本地 HEAD = 远端 main
bash scripts/verify-sync.sh                 # 期望 ALL CHECKS PASSED
```

- 部署脚本护栏：`execFileSync` 无 shell、`StrictHostKeyChecking=yes`、发布目录名含提交 SHA、**原子符号链接切换**并保留上一版、源站自检失败自动切回。
- CDN 会把不带指纹的 URL 缓存成旧版：资源 URL 带 `?v=<指纹>`，核验线上要取 HTML 里的指纹 URL 再拉资源。
- 核对脚本把差异分成 `REGRESSION`（必须修）与 `KNOWN-GAP`（已知、只报不红、注明怎么消除）。

### 7.4 静态站安全与卫生基线

- 零内联可执行脚本、零内联事件属性、零默认第三方脚本。
- 三方库按需裁剪 + `dependencies.json` 记录来源版本与每个文件的 sha256，CI 校验；`.gitattributes` 把 vendored 目录标成 `linguist-vendored`（模式要匹配真实路径，否则语言统计把三方库算成你的代码）。
- CI：动作钉到提交 SHA、`permissions: contents: read`、`concurrency` 取消旧运行。
- 多语言静态页不要 N 份手工拷贝：一份模板 + 字符串表，产物入库。

---

## 8. 英文版 / 多语言运营

> 细节见 `references/i18n-operations.md`。

- **口径先定**：路由前缀 + 同一套组件 + 词典；**strict 默认**——缺英文的条目不进英文列表，空页是有意的，不能退回中文回退；有英文数据处优先英文；仍是中文的部分诚实标注。
- **成对开关**：一条腿往往要「worker 侧并发」和「名额」两个旋钮同时打开，缺一个就是静默空转（handler 注册了、每次领取都被判忙、日志零线索）。worker 启动期校验这类组合并告警；角色窗口脚本把成对的键一起写。
- **队列优先级**：慢种类（正文翻译）排在队头会堵住快种类，给快种类更高 priority。
- **重活不放读者机**：英文回填 sweep 是 IO 大户，挪到夜间窗口并给预算；英文腿放在执行节点。不能为了英文化牺牲实时性。
- **验收看可见文本**：SSR 的 hydration 数据按设计同时带两套语言，grep HTML 里的汉字全是假警。用真实浏览器的 `document.body.innerText`。

---

## 9. 安全清理纪律

### 9.1 只出清单，逐条确认

清理产出是**候选清单**，每条带四元组；删除、移动、凭据轮换都要站长/用户逐条确认后才执行。风险评级与既有治理文档对齐，**不私自降级**。

```markdown
- target: repo: scripts/xxx.ts        # 或 server: /opt/<app>/xxx
  why: 零功能引用（git grep 仅 3 个自命中 + 7 个 docs/history 审计文档命中，后者是历史文档非引用）
  risk: safe | risky
  rollback: git 历史可 revert / 先 tar 到 /opt/<app>/archive/ 再删
```

### 9.2 候选必须证据化

- 零引用要用 `git grep -ln "<名字>"` 证明，并**区分历史文档命中与功能引用**（`docs/history/` 命中不算引用）。
- 服务器侧要实测：`sudo ss -ltnp` 看监听、`/etc/systemd/system` 与 cron 目录按名字 grep、目录 mtime 与事件日期对账。
- 与仓库跟踪面 diff 得出的未跟踪散落件，先确认不在任何运行链路再列候选。
- 只有主人知道的「是否仍有人工调用」必须标 `requiresManual`，只提案不判定。
- 「关闭的功能模块」要看引用图：特性开关为 false 但仍被 import 的模块，删除时要连导入点一起处理。

### 9.3 archive 语义

「归档」= **移出活动树 + 外部留一份 + git 历史留一份**；不是 `git mv` 到仓库内的归档目录。

### 9.4 红线清单

- 禁止 `docker compose down -v`（卷里是数据库、上传截图与证书）。
- 回滚删库前强制 `pg_dump`。
- 不把旧共享工作树整体覆盖远端或生产；不夹带无关未提交改动。
- **凭据未轮换不删 vault/备份目录**（轮换是删除的前置条件）。
- env 备份不放在代码目录里。
- 数据库本体、运行时目录、最新一份 dump 是保留红线。

### 9.5 可再生 / 不可再生判别法

| 可再生（可清） | 不可再生（只控量/归档） |
|---|---|
| 图片代理缓存、OG 卡缓存（服务自动重建） | journald 日志（只 `--vacuum-size` 控量） |
| Playwright 浏览器缓存、npm/node-gyp 缓存 | 一次性修复的原始备份落盘（先移档归档） |
| 钩子基线快照（会话结束后按策略清） | 退役目录里的旧凭据（先核对轮换） |

缓存清刷会打慢盘与读者面，按 mtime 分龄、低流量窗口执行。不可再生的大件要删之前先上云一份并校验（如 `rclone check` 零差异）再删。

### 9.6 宁漏不猜

没有可用入口的节点如实写「未盘点」；涉及密钥面的文件没读就不列为候选——**宁可漏报，不误删**。

---

## 10. 真实浏览器验收

### 10.1 五象限清单（每次发布后跑一轮，记录耗时基线）

| 象限 | 检查项 |
|---|---|
| 桌面读者面 | 首页 200 且热缓存首屏 <3s；主要栏目页逐个 200；卡片→详情页→原文链接可达；正文无后台样式污染 |
| 移动端（视口 ≤430px） | 导航不溢出、卡片单列可读、图表可横向浏览、无横向滚动；用真实移动 UA 看 TTFB |
| 语言矩阵 | 每种语言的入口页 + 若干详情页 + 切换器；可见文本不含其他语言 |
| 读者功能回归 | 搜索、筛选、RSS、changelog 页可用；最新条目与内容台账一致 |
| 后台 | 登录后各页正常出数；角标有值；重聚合窗口内 journal 无 500 |

### 10.2 后台安全门与缓存（curl 实测，不靠感觉）

```bash
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' https://example.com/<app>/admin
# 期望：302 → /<app>/admin/login
curl -s -o /dev/null -w '%{http_code}\n' https://example.com/<app>/api/admin/nav-counts
# 期望：401
curl -sI https://example.com/<app>/ | grep -i 'x-<app>-public-cache'
# 期望：HIT / STALE；MISS 才是冷渲染（此时才会慢）
```

### 10.3 严禁误触生产按钮

- 浏览器验收**一律只读导航**：看页面、点链接、跑查询；**不点任何「重建 / 清理 / 删除 / 发布 / 回填 / 重置」类按钮**。
- 后台数据的变更动作改为服务端只读观测（读 `.release`、读进程环境、读 journal），需要验证写路径时在 `_test` 环境做。
- 用 Playwright MCP 或无头浏览器时，先列快照再交互；对含按钮的后台页，交互前逐个核对按钮语义，拿不准就不点。
- 截图留档到工作区（不进仓库），作为验收证据。

### 10.4 性能基线记录法

每轮验收记录：首屏耗时、点击到出数耗时、连续切换无卡顿、开着页面 5 分钟 journal 无大聚合连发、缓存状态头分布。基线写进验收记录，供下轮对比。

---

## 11. 只读安全审计

定期（或每次大改后）对全部站点做一次只读审计。方法与清单见 `references/security-review-checklist.md`。

- **审计对象用快照**：`git archive origin/main` 导出到临时目录。本地检出常落后远端，也常带着未提交改动；不碰工作区、分支、stash。
- **线上只做普通 GET**：看响应头、看 401/302/404；不扫描、不写入、不利用。
- **每个结论带证据与分级**（file:line、命令输出、实测时间；已验证 / 静态判断 / 待确认）。
- **成稿前逐条重测计数和行号**：凭记忆写的数字会错。依赖告警数 ≠ 公告数；同一公告在每个清单文件各报一次。
- 审计件放工作区 `docs/history/`，不进公开仓库；全文不含密钥值、主机 IP、凭据文件位置。

高频发现（自查时先看这些）：带安全公告的依赖与未开启的 Dependabot/密钥推送保护；被拒尝试也入账的登录限流；三层重复且冲突的安全响应头；只有 Report-Only 的 CSP；会话 Cookie `Path=/` 加上同源的第三方脚本；以 root 运行却执行应用目录脚本的单元；视频进了 git 历史。

---

## 12. 如实报告与升级路径

- **needsUser 信号**：需要人逐条确认的服务器动作、清理项、凭据轮换——列成清单交给 owner，不代签。
- 维护锁冲突即停；资源不满足即延期；扫描未完整通过不触发真实推送。
- 报告里「未验证」三字是合格报告的一部分：没跑的检查、连不上的节点、读不到的密钥面，都如实标注并写明原因。
- 部署/发布类结果按 §4.1 四端身份核对口径给结论，不凭脚本退出码。
- 结构性的容量问题（把数据库挪到有 IO 余量的机器、升配）单独提案、要维护窗口和 owner 点头，不在小故障里顺手做。

---

## 参考文档

| 文档 | 内容 |
|---|---|
| `references/deploy-runbook.md` | 部署全流程：前置门、四端核对、验证梯子、发布、PR、上线、逐台验收、迁移专项、执行节点更新、24h 观测、回滚、SSH 通道 |
| `references/topology-and-roles.md` | 角色与拓扑：角色表、连接预算、角色窗口、读者机上不跑重活、沙箱保活、执行节点、模型池、带外通道 |
| `references/reader-resilience.md` | 读者面韧性：四层防线、公共缓存、排障顺序、限速、周期任务预算、PostgreSQL 覆盖层 |
| `references/multi-site-static-release.md` | 同源多站点与静态站：隔离、响应头与 CSP、边缘配置即代码、原子发布、体积预算、安全基线 |
| `references/i18n-operations.md` | 英文/多语言版：strict 口径、成对开关、队列优先级、模型池、缓存预热、可见文本验收 |
| `references/incident-cases.md` | 故障案例库：42 条（现象 / 根因 / 定位 / 修复 / 防回归） |
| `references/security-review-checklist.md` | 安全审查与只读审计清单：凭据、SQL、SSRF、依赖与平台设置、响应头与 CSP、同源隔离、会话、systemd、仓库卫生、审计方法 |
