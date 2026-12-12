# Deploy Runbook（部署全流程）

> 本 runbook 把「本地源码 → GitHub → 读者节点 → 执行节点 → 线上行为」的完整流程写成可照做的步骤。占位符：`<app>`（应用名）、`<scope>`（npm workspace 前缀）、`<user>@<host>`（SSH 目标）、`/opt/<app>`（读者节点应用目录）、`https://example.com/<app>`（站点地址）。所有命令静默执行，不弹独立终端窗口。

## 0. 前置门（全部满足才动手）

- [ ] 本机安全扫描完整通过（扫描器报「资源不足 / 未得出完整结论」时不得宣称安全、不得触发真实推送）。
- [ ] 站长/用户已逐条确认本轮涉及的服务器动作与清理项。
- [ ] 低流量且资源充足窗口：`/proc/pressure/io` 的 `some` / `full` 不接近饱和（读者可用性优先于一切维护）。
- [ ] **主库有余量**：已在饱和状态时先停后台大户（执行器 worker、长扫描），部署完再按需起回。
- [ ] **没有另一个部署正在跑**；本轮也不打算中途取消（见 §7）。
- [ ] 以 `O_CREAT | O_EXCL` 原子取得维护锁；发现非自身 owner 或无法确认排空即停止，**不得**按时间、SSH 断连、PID、数据库无连接推断排空并删锁。
- [ ] 本轮 merge SHA 已确定（required checks 全绿的合并提交）；本轮要更新的节点清单（读者节点 + 哪些执行节点）已列出。
- [ ] SSH 通道就绪，带外通道已验证（见 §13）。

## 1. 四端身份核对（部署前摸底 + 部署后终检，同一组命令）

```bash
# 本地
git rev-parse HEAD                      # 本地 HEAD
git status -sb                          # 必须是 clean、与 origin/main 零偏离

# GitHub
git ls-remote origin main               # 远端 main SHA

# 服务器（逐台；readers-only 节点和无 git 的执行节点也要）
ssh <user>@<host> 'sudo cat /opt/<app>/.release'
# 必须读完整 40 位 SHA，不能用本地 Git HEAD 代替

# 线上行为
curl -s https://example.com/<app>/api/health
# 期望 {"ok":true,"db":"ok","release":"<40位SHA>"}
```

结论口径：本地 HEAD = GitHub main = 每台 `.release` = `health.release`，四者一致才算同步。health 的 `release` 字段读哪里（部署标记文件还是数据库）要先确认，再把它当证据。

## 2. 本地验证梯子（全套，逐级失败即停）

```bash
npm run typecheck                                     # 全部 tsc 工程 + web

createdb <app>_test                                   # 测试库名必须 _test/_ci 结尾
DATABASE_URL=postgres://…/<app>_test npm run db:migrate && npm test

npm run build -w @<scope>/web                         # 在发起部署的这台机器上构建
node --test apps/web/tests/*.test.ts

node scripts/smoke.ts --base https://example.com/<app>  # 只读冒烟，可对线上跑
```

改了 prompt/锚点类内容文件，补跑 `npm run brain -- --lint` 与 `--anchors`（或等价校验）。

## 3. 发布到 GitHub

**以仓库分支保护的实际配置为准。**

- `main` 不能直推时（现状：三个代码仓库都不能）：走 §4 的分支 + PR。仓库里若保留「快进推送发布脚本」，只在分支保护允许直推时可用；被拒（`push declined due to repository rule violations`）就改走 PR，不换令牌、不绕过。
- 允许直推的仓库：

  ```bash
  bash deploy/<app>/publish-to-github.sh --dry-run -m "<变更说明>"   # 只打印差异
  bash deploy/<app>/publish-to-github.sh -m "<变更说明>"             # 快进推送 + 当场验收
  bash deploy/<app>/verify-github-sync.sh                            # 独立逐字节核对
  ```

护栏：发布是**快进推送**，不 force、不改写线上历史。若发布脚本带内网字面量护栏（拒绝源码中出现私有 IP），测试里要用 RFC 5737 文档段（192.0.2.0/24、198.51.100.0/24）替代 `10.0.0.0/8` 等——护栏拒绝既有提交时，先出 PR 改测试字面量或加排除，再走发布。

## 4. PR 与必需检查

- 分支命名带日期与主题（如 `fix/usage-snapshot-20261121`）；提交只点名本轮的路径，不夹带别人的未提交改动。
- PR 必须先与 `origin/main` 同步，通过 required checks（`check`、`docker`，strict，**对管理员同样生效**）+ CodeQL。静态站仓库通常是 ruleset（如 `main-safety`）加一条质量工作流。
- 禁止 `--admin`、跳过检查、force push main。
- CI 抖动：`gh run rerun <run-id> --failed`；仍红则修测试稳定性（放宽时序窗、确定性谓词），按 PR 流程合并（详见 SKILL.md §3.2）。
- 合并后的 **merge SHA 是发布对象**。GitHub 抖动时 `gh pr merge` 可能 502 或报 `Merge already in progress`：到浏览器 UI 里重试合并，不要重复开 PR。

## 5. 同轮台账

- `industry/changelog.json` 新条目（读者/管理员可感知口径：说结果，不写组件名、环境变量、file:line）。提交台账另记，两层账不要混。
- 版本号由 changelog 推导，tag 同步交给工作流；每版本一个附注 tag，大版本建 GitHub Release。
- 紧急修复当轮回收为源码 + PR。

## 6. 读者节点部署

```bash
# 演练（默认 DRY-RUN）：核对 rev、tree、包成员数、排除路径
bash deploy/<app>/deploy.sh --web-prebuilt

# 正式上线（SSH 目标与密钥经环境变量注入，不写死在脚本里）
<APP>_SSH_TARGET=<user>@<host> <APP>_SSH_KEY=<key路径> \
  bash deploy/<app>/deploy.sh --apply --web-prebuilt --rev=<merge SHA>
```

脚本内建语义（自写部署脚本时逐条对照）：

1. 停归档类 timer + 拿维护锁（见 §0）；**之后要么跑完，要么一开始就别启动**。
2. 代码快照回滚点（改动前整树快照）。
3. `git archive` 包上传解包，排除 `node_modules/ .data/ .env .git`；解包前先检查包里确实没有这些路径。
4. **新目录带上旧目录的 `.env` 与 `.data/`**（不在 git 里；缺 `.data/` 时启用 `ProtectSystem=strict` 的单元以 226/NAMESPACE 失败）。
5. 解包后把部署树的 `.git` HEAD 对齐本次 rev；不盲拷别的机型的模板单元。
6. 迁移门在重启门之前：**迁移失败即中止、不重启服务**；**部署序列必须包含迁移**。
7. `wait_for_quiet` 门槛：等读者面安静再动（重迁移选此窗口）；每步有 IO 等待上限。
8. **目录切换分两条命令**，每条之后 `test -d` 校验，失败立即回退。
9. 重启常驻单元（清单集中定义）；readers-only 节点自动跳过 worker 重启。
10. 读者面预热（入口页 + 聚合接口，每种语言）。
11. `nginx -t` 不过即还原配置、不 reload；过了才 `systemctl reload nginx`。
12. 验收不过自动还原 `.env` 备份并打印回滚命令。

`--web-prebuilt` 说明：web 在发起部署的机器上构建（`BASE_PATH` 构建期注入）后上传。**不带它就是在生产机上跑构建**，小规格机器当场被打满。

## 7. 部署硬规则

1. **必须 `--web-prebuilt`（或等价开关）**：构建发生在发起部署的那台机器上。
2. **绝不 kill 正在跑的部署**：它会走回滚，回滚是把上万个小文件的快照解包回去，低 IOPS 盘上要十几分钟、期间 IO 打满到 sshd 发不出 banner。每步都有 IO 等待上限，等它自己走完。
3. **绝不并发跑两个部署**：一个在解包、一个在快照，互相踩坏；归档定时器被留在 stopped，要手工 `systemctl start <app>-archive.timer`。
4. **部署前先确认主库有余量**（PSI）。一次部署本身要付两份 IO（快照 + 解包）。

## 8. 执行节点更新

```bash
# 在执行节点上（无 git 检出）：
curl -fsSL https://<host>/<owner>/<repo>/archive/<sha>.tar.gz | tar -xz -C /opt/<app>-exec/tree   # 不带 --delete
cd /opt/<app>-exec/tree && npm ci
systemctl restart <app>-exec-worker     # 可能要等约 60 秒（SIGTERM 超时后 SIGKILL）
```

- 逐节点回读树上的版本标记；节点树会漂移，有节点曾停在 11 天前的提交。
- 升级后读回进程环境，确认新旋钮已显式设置（默认值可能变了）。
- 角色与并发的改动会被角色窗口定时器覆盖，长期改动改窗口脚本。

## 9. 迁移专项

- 新迁移按编号追加到 `database/migrations/`；每个迁移独立事务。
- `CREATE INDEX CONCURRENTLY` 在单事务内不可用：大索引构建（数十万行）锁写表分钟级——放在 `wait_for_quiet` 后的低流量窗口，并在 PR 描述里如实声明代价；迁移失败部署脚本会安全中止不重启。
- 迁移不做大回填：几十万行单 UPDATE 持锁数分钟 IO。回填走独立脚本（分批/游标/每批 statement_timeout，见 SKILL.md §6）。
- 迁移落盘验收：`node scripts/migrate.ts` 或部署日志显示 `database is up to date`；`schema_migrations` 行数含新迁移。
- 漏跑迁移的症状：新代码读不到新列，**所有页面接口一起 503**（案例 27）。

## 10. 逐台验收清单（不凭退出码）

- [ ] `bash deploy/<app>/verify-deploy.sh` 全绿（判红时逐条核对是否既有漂移：diff 两棵树的相关配置，零变化即为既有项，如实记录另行处置）。
- [ ] `bash deploy/<app>/verify-github-sync.sh` 逐字节一致。
- [ ] `bash deploy/<app>/verify-config-drift.sh` 退出码 0（1 = 有漂移；**2 = 这台机器核对不了，不能算通过**）。
- [ ] `node scripts/smoke.ts --base https://example.com/<app>` 全绿。
- [ ] `curl -s https://example.com/<app>/api/health` → `ok:true, db:ok, release=<merge SHA>`。
- [ ] 逐台读 `.release` 完整 40 位 SHA = merge SHA；执行节点读树上的版本标记。
- [ ] 迁移 applied 确认。
- [ ] 常驻单元 active；角色化跳过单元按预期 skipped；归档 timer `active + enabled` 还原。
- [ ] 未登录 `/admin` → 302 `/admin/login`；`/api/admin/*` → 401（curl 实测）。
- [ ] 缓存状态头：每种语言的入口页是 `HIT` / `STALE`，不是长期 `MISS` 或 `BYPASS`。
- [ ] 真实浏览器五象限清单（桌面/移动/语言矩阵/功能回归/后台），记录耗时基线（见 SKILL.md §10）。

## 11. 部署后 24 小时观测

```bash
# 关键失败是否落盘（应只有预期内计数）
sudo journalctl -u <app>-api --since "24 hours ago" | grep -c "admin snapshot refresh failed"
sudo journalctl -u <app>-api --since "24 hours ago" | grep -c 57014

# 资源压力
cat /proc/pressure/io
cat /proc/pressure/memory

# 保活组件的健康判据
journalctl -u <app>-sandbox-hold -n 5       # 应有「执行器在岗」
journalctl -u <lease>-lease.service -n 3    # 应有 lease ok + worker/tunnel 状态

# 读缓存头是否在工作（如实现了 x-admin-cache）
curl -sI https://example.com/<app>/api/admin/usage | grep -i x-admin-cache
```

只有新变更或实际失败才增加复测。

## 12. 回滚预案

- 脚本内置：构建失败自动整树还原快照；验收不过自动还原 `.env` 备份并打印回滚命令。
- 独立回滚：`bash deploy/<app>/rollback.sh`（默认 DRY-RUN 打印计划）→ 确认后 `--apply`。
- 回滚 = 把应用目录改名、旧目录改回、重启常驻单元；不是在线上 `git revert`，历史只进不改。
- 回滚本身很重：解包上万个小文件在低 IOPS 盘上要十几分钟，期间 IO 打满。选低流量窗口，先停后台大户。
- 数据库默认保留；真删库回滚前强制 `pg_dump`；**禁止 `docker compose down -v`**。

## 13. SSH 通道与带外通道

- **Windows 中文用户名的坑**：默认 ssh 读不到 `~/.ssh/config`（路径编码报错如 `/c/Users/\300\351...`）。必须显式指定 ASCII 路径：
  ```bash
  ssh -F <ASCII路径>/ssh-config -o UserKnownHostsFile=<ASCII路径>/known_hosts \
      -i <ASCII路径>/<key> <user>@<host> '<只读命令>'
  ```
  密钥、config、known_hosts 建议统一放 ASCII 路径。
- **连发停滞**：服务器 `MaxStartups` + fail2ban 在持续扫描噪声下会令连接 banner 超时（实测可达 ~120 秒），直连与堡垒链路都可能触发。对策：部署脚本内置护栏重试循环（指数退避 + 次数上限），或改走低频直连路线；这是服务器侧整改项，部署前与 owner 确认。
- **22 端口不通 ≠ 防火墙**：IO 饱和时 sshd 发不出 banner。先读 `/proc/pressure/io` 与 load，再看 fail2ban / 安全组。
- **`~/.ssh/config` 里指向已下线机器的 `ProxyCommand` / `ProxyJump`** 会让所有到某主机的连接表现为 banner 超时。备份后改为直连。
- **带外通道平时就验证**：云平台「运行命令」（走 VM 代理）、另一台能连的节点做跳板、沙箱平台的 exec API。
- 部署通道环境变量与脚本解耦（如 `<APP>_SSH_TARGET` / `<APP>_SSH_KEY`），远端一律以最小必要权限跑；脚本里不出现主机名/IP 字面量。
- 确认服务器规格时区分「内存紧」与「IO 紧」：前者换构建地点，后者要停后台负载。

## 14. 多轮部署纪律

- 多 PR 迭代时**每轮独立部署窗口**：分支独立、验证梯子全套、PR 独立、部署独立、验收独立。
- 先让主干基线转绿，再开下一个 PR，避免把红基线带进后续必需检查判定。
- 服务器侧动作（慢查询日志、扩展安装、缓存清刷、日志控量、回填脚本、角色与并发调整）一律单独立项：先提案 → 逐条确认 → 部署验收之后执行，避免与上线互相干扰。
- 结构性的容量改动（把数据库挪到有 IO 余量的机器、升配）单独提案，要维护窗口和 owner 点头。

## 15. 静态站发布（同源的兄弟站点）

见 `multi-site-static-release.md` §5：分支 + PR → 本地同步 main → `prepare-release` → `deploy-release`（原子符号链接切换）→ `verify-sync` 输出 `ALL CHECKS PASSED`。
