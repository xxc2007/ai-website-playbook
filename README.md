# ai-website-playbook

**A reusable playbook (skill) for building, releasing, operating, auditing, and safely maintaining a self-hosted, AI-powered content website.**

一套可复用的 skill：把一组真实生产站点（一个 AI 驱动的内容聚合主应用 + 同源的两个静态站 + 第三方评论服务；一台小规格读者机 + 多台执行节点 + CDN；带英文版与多语言页）从零到上线、再到长期运维的完整经验，提炼成「任何人 + AI Agent」都能照做成功的操作手册。单机单站同样适用，多节点、多语言、多站点章节按需取用。

## What it covers / 覆盖什么

| 模块 | 内容 |
|---|---|
| 技术选型与代码结构 | monorepo 布局、编号迁移纪律、CI 定义双份同步、测试库命名硬规则、角色→作业组纯函数、周期任务必须有预算、机器侧配置进仓库 |
| 本地构建与校验 | 起站序列 + 四级验证梯子（typecheck → `_test` 库测试 → web 构建 → 只读冒烟）；静态站的指纹 / 三方库哈希 / 体积预算梯子 |
| 变更与发布 | 一律走分支 + PR（以分支保护的实际配置为准）、strict 必需检查、CI 抖动处置、changelog 推导版本号 + tag 自动同步、README 媒体资产锚定 |
| 部署同步 | DRY-RUN → `--apply --rev=<merge SHA>`；四端身份核对（本地 / GitHub / 每台 `.release` 40 位 / `health`）；**四条部署硬规则**（只在发起机构建、绝不 kill、绝不并发、先确认主库余量）；执行节点按 SHA 更新；漂移核对 |
| 运维：角色与拓扑 | `WORKER_ROLE` 角色表、连接预算、角色窗口定时器、会自动挂起的沙箱三层保活、模型池与额度、SSH 不可用时的带外通道 |
| 读者面韧性 | 四层防线（公共缓存 / 准入限速 / 应用读闸 / 读者优先闸门）、缓存状态头排障、`must-revalidate` 陷阱、限速不要打到自己人、PostgreSQL 的 `ALTER SYSTEM` 覆盖层 |
| 同源多站点与静态站 | 同源风险与隔离、`add_header` 继承规则、CSP 上线顺序、边缘 nginx 配置即代码、原子符号链接发布、体积预算 |
| 英文 / 多语言运营 | strict 口径、成对开关与静默空转、队列优先级、重活不放读者机、**验收看可见文本** |
| 性能治理（真实案例） | 连接池被 systemd 覆盖；全表聚合 + 57014 + 静默失败；派生表写路径收口；周期任务无预算；读者面雪崩的根因链 |
| 安全清理纪律 | 证据化白名单 → 逐条确认 → archive 留底 → 红线清单；可再生 / 不可再生判别法 |
| 安全审查与只读审计 | 依赖与平台设置、响应头与 CSP、同源隔离、会话与登录、systemd 加固、仓库重量、审计方法（快照、证据分级、数字重测） |
| 真实浏览器验收 | 桌面 / 移动 / 语言矩阵 / 功能 / 后台五象限清单、后台门禁与缓存头 curl 实测、**严禁误触生产按钮** |

## Structure / 结构

```
ai-website-playbook/
├── SKILL.md                              # 主 skill（frontmatter + 正文十三个板块 0–12）
├── CHANGELOG.md
└── references/
    ├── deploy-runbook.md                 # 部署全流程（发布 → 上线 → 执行节点 → 验收 → 回滚 → 24h 观测）
    ├── topology-and-roles.md             # 角色与拓扑（连接预算 / 角色窗口 / 沙箱保活 / 模型池 / 带外通道）
    ├── reader-resilience.md              # 读者面韧性（公共缓存 / 排障顺序 / 限速 / 周期任务预算 / PostgreSQL）
    ├── multi-site-static-release.md      # 同源多站点与静态站（隔离 / CSP / 边缘配置即代码 / 原子发布）
    ├── i18n-operations.md                # 英文与多语言运营（strict / 成对开关 / 队列优先级 / 可见文本验收）
    ├── incident-cases.md                 # 故障案例库（42 条：现象 / 根因 / 定位 / 修复 / 防回归）
    └── security-review-checklist.md      # 安全审查与只读审计清单（A–Q 十七节）
```

## Install / 安装使用

把本目录复制（或 clone）到你的 Agent 技能目录，例如：

```bash
git clone https://github.com/xxc2007/ai-website-playbook.git
cp -r ai-website-playbook ~/.zcode/skills/          # 或 ~/.claude/skills/ 等等价位置
```

Agent 加载后按 `SKILL.md` 的章节顺序执行；人也可以直接把 `SKILL.md` 与 `references/` 当作 runbook 照做。所有命令里的 `<占位符>`（`<app>`、`<user>@<host>`、`/opt/<app>` 等）替换为你自己的值。

## Design principles / 设计原则

1. **分级动作协议**：只读探查 → 提案清单 → 逐条确认 → 执行；删除 / 移动 / 凭据轮换永远先出清单。
2. **四端身份核对**：发布成败以逐字节核对 + 每台 `.release` 标记 + 线上 health 为准，不凭退出码。
3. **读者优先**：只要一个页面曾经成功返回过，后台再忙也必须先给那一版；读者可用性永远优先于回填、工具升级、诊断与清理。
4. **数字当场重测**：任何门槛、计数、命令都以代码和治理文档为准；结论分「已验证 / 静态判断 / 待确认」。
5. **配置即代码**：机器侧配置进仓库；核对脚本「跑不动」不算通过。
6. **如实报告**：没跑的检查写「未验证」，失败如实报，不假绿、不假推。

## Privacy / 隐私约定

本仓库是公开的：所有内容已匿名化，只使用占位符，不含真实主机名、IP、凭据位置与服务商信息。带本机路径的审计件与清理计划不要提交进来。

## License

MIT — see [LICENSE](LICENSE).
