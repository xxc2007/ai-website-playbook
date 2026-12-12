# Security Review Checklist（安全审查清单）

> 每次生成/改动代码、发布、清理之前过一遍。约束以「验收条件」口径书写：直接按约束实现，不满足即视为未通过。

## A. 生成前扫描

- [ ] 本机安全扫描完整通过，拿到扫描 seal（如 sha256 摘要）。
- [ ] 扫描器报资源不足（如 `scanner_enobufs`）或任何「未得出完整结论」状态时：**不得宣称项目级安全结论**，不得触发真实推送/发布。
- [ ] 独立深度扫描的结论如实记录（seal、verdict、依赖告警数），不夸大为整体安全认证。

## B. 服务端请求 URL 校验（SSRF）

- [ ] 仅允许 `http` / `https` 协议。
- [ ] 发请求前校验 host：拒绝 `localhost`、环回地址、私有网段（10/8、172.16/12、192.168/16）、保留地址（169.254/16、::1 等）。
- [ ] 校验在**发请求前**完成，且对重定向后的目标同样生效（或干脆禁止跟随重定向到未校验目标）。
- [ ] 解析出的**所有**地址**逐个**校验，一个落在封禁段就拒绝；IPv6 的 v4 映射、NAT64、6to4、Teredo 地址折回内嵌 IPv4 再判断。
- [ ] 直连时在**拨号那一刻**再查一次 DNS（防重绑定）；重定向手动跟随并设上限（如 5 跳），跨主机跳转时剥离 `Authorization` / `Cookie` / `api-key`。
- [ ] 响应体流式读取并设大小上限（如 8 MB），整次请求一个总时限。
- [ ] 走出网代理时域名由代理解析：本地校验与实际拨号之间有间隙，代理侧要对回环与私网目标 `REJECT`。
- [ ] 为开发环境留的例外（如 fake-IP 网段）按环境收口，生产不放行。
- [ ] 所有不可信 URL 的抓取都收口到同一个守卫函数；新增抓取点时不直接用裸 `fetch`。

## C. 数据库查询

- [ ] 所有外部输入使用参数绑定（prepared statement / 占位符）。
- [ ] 不得用字符串拼接、`format`、f-string 组装 SQL——包括 ORDER BY、表名等动态片段（改用白名单映射）。

## D. 凭据管理

- [ ] 凭据只从环境变量或密钥服务读取；源码、示例、测试**不含可用凭据字面量**。
- [ ] 密钥不进仓库、文档、日志、提交信息、聊天输出。
- [ ] 服务器密钥统一在 `/opt/<app>/.env`（root 权限）；辅助配置在 `/etc/<app>/`；本机副本放加密 vault 目录（不在仓库树内）。
- [ ] 公开文档/报告描述密钥位置时用「服务器 .env」级别的模糊表述，不写具体文件名组合（凭据位置本身也是敏感信息）。
- [ ] 删除任何 vault/备份目录前，先核对其中的凭据是否已轮换——**轮换是删除的前置条件**。
- [ ] env 备份不放在代码目录（放 `$APP_HOME` 上层或专用配置目录）。

## E. 仓库与发布包卫生

- [ ] `.gitignore` 覆盖：`.env`、`.env.*`、`.data/`、密钥文件、工作区诊断产物（`_diag/logs/*.log` 等）。
- [ ] 发布包（`git archive`）排除清单：`node_modules/ .data/ .env .git`。
- [ ] **内网字面量护栏**：源码与测试中不出现真实私有 IP；测试要用内网地址语义时，用 RFC 5737 文档段（`192.0.2.0/24`、`198.51.100.0/24`、`203.0.113.0/24`）。若发布脚本带字面量护栏，护栏拒绝既有提交时先出 PR 改字面量或加排除，不带病发布。
- [ ] CI 定义双份逐字节同步（`diff` 核对），防两处定义漂移被利用。
- [ ] 审计/事故/清理文档放 `docs/history/`（只增不改）；**公开仓库不写凭据位置与内网拓扑**。

## F. 后台门禁验收

```bash
# 未登录访问后台 → 302 到登录页
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' https://example.com/<app>/admin
# 未登录访问后台 API → 401
curl -s -o /dev/null -w '%{http_code}\n' https://example.com/<app>/api/admin/nav-counts
```

- [ ] 两个状态码实测通过，不靠感觉。
- [ ] 会话 cookie 属性（HttpOnly、Secure、SameSite）与过期策略有明确配置并写在文档里。
- [ ] 后台路由**全部**经同一个鉴权包装（会话 + 写操作 CSRF 常量时间比较 + `Cache-Control: no-store`）；用脚本枚举路由表核对，不靠肉眼。
- [ ] 同源多站点时，后台会话 cookie 的 `Path` 收到应用前缀（见 §M）。
- [ ] 会话令牌 ≥ 256 位随机，数据库只存哈希；改密码后吊销旧会话（「登出全部设备」）。
- [ ] 登录限流：**被拒绝的尝试不再入账**，全局上限远高于单 IP，并有「清空限流窗口」的应急入口（案例 39）。
- [ ] 只开一种登录方式时，评估「登录被锁死 = 完全失联」的风险，准备应急通道。

## G. 维护锁协议

- [ ] 锁以 `O_CREAT | O_EXCL` 原子取得；文件内容含 owner、会话标识、时间戳。
- [ ] 发现非自身 owner、或无法确认排空时**立即停止维护**。
- [ ] 禁止按时间推算、SSH 断连、PID 消失、数据库无连接等间接信号推断排空并删锁。
- [ ] 高风险维护（需重启数据库/共享服务的变更）必须：维护锁 + 低流量窗口 + 资源门槛满足 + 逐条确认，四者齐备。

## H. 清理安全审查

每条候选按四元组评审（target / why / risk / rollback），**只出清单，逐条确认后执行**：

- [ ] 零引用判定有 `git grep` 证据，且区分历史文档命中与功能引用。
- [ ] 服务器侧候选有现场实测（监听端口、systemd/cron 引用 grep、目录 mtime 对账）。
- [ ] 风险评级与治理文档对齐，不私自降级；「是否仍有人工调用」只有主人知道 → 标 `requiresManual`，只提案不判定。
- [ ] archive 语义：移出活动树 + 外部留一份 + git 历史留一份（不是 `git mv` 进仓库归档目录）。
- [ ] 删除前先打包留底（如 `tar czf /opt/<app>/archive/stray-scripts-<日期>.tar.gz …`），tar 包即回滚。
- [ ] 红线复查：无 `docker compose down -v`；删库前有 `pg_dump`；无整体覆盖远端/生产；无夹带无关改动。
- [ ] 可再生缓存与不可再生数据分账；日志只控量（`journalctl --vacuum-size`）不删除。
- [ ] 没有可用入口的节点如实标「未盘点」；密钥面未读的文件不列为候选——宁漏不猜。

## I. 审计文档纪律

- [ ] 历史文档只增不改（审计、事故记录、执行台账）。
- [ ] 没实际跑过的检查，报告里写「未验证」，不写成已通过。
- [ ] 报告中的每条结论带证据（命令与输出、file:line、实测时间）。
- [ ] 运行优先级约束写入运维文档通俗版：读者页面可用性优先于回填/清理/诊断；维护避开读者高峰；不靠清未知回执、绕保护、盲目提并发制造吞吐。

## J. 报告诚信

- [ ] 推送/发布结果按四端身份核对口径给结论（本地 HEAD = GitHub = 每台 `.release` 完整 40 位 = `health.release`），不凭脚本退出码。
- [ ] 失败如实报：卡在哪一步、错误原文、已尝试的处置；不假推、不假绿。
- [ ] 需要人工逐条确认的事项列成清单交 owner（needsUser），不代签、不默认同意。
- [ ] 真实浏览器验收对生产只读导航，严禁误触「重建/清理/删除/发布/回填/重置」类按钮；写路径验证一律在 `_test` 环境。

## K. 依赖与平台设置

- [ ] 依赖锁精确版本。有安全公告的依赖逐个判断**可达性**（需要的功能没启用 ≠ 可达；但要留下判断记录），再决定升级、覆盖还是移除。
- [ ] 零引用的依赖直接删——它往往是某条高危公告进入依赖树的唯一路径。
- [ ] GitHub 仓库设置：Dependabot 安全更新、密钥推送保护**都开**；有 `dependabot.yml`（依赖 + github-actions）。
- [ ] 读告警时注意：**告警数 ≠ 公告数**，同一公告会在每个清单文件各报一次。先按公告去重再判断：

  ```bash
  gh api "repos/<owner>/<repo>/dependabot/alerts?state=open&per_page=100" \
    --jq '.[] | "\(.security_advisory.cve_id // .security_advisory.ghsa_id)  \(.dependency.package.name)  fix=\(.security_vulnerability.first_patched_version.identifier // "none")"' \
    | sort -u
  ```
- [ ] CI：动作钉到提交 SHA；`permissions` 最小化（通常 `contents: read`）；不用 `pull_request_target`；`persist-credentials: false`；需要写权限的 job 单独说明理由。
- [ ] 三方库（前端子集等）有来源、版本与 sha256 清单，CI 校验。

## L. 响应头与 CSP

逐个站点、逐个路径 `curl -sD - -o /dev/null <url>` 实测：

- [ ] `X-Content-Type-Options`、`Referrer-Policy`、`X-Frame-Options`（或 CSP `frame-ancestors`）、HSTS、`Permissions-Policy` 齐全。
- [ ] **每个头只出现一次**，只由一层下发；没有互相冲突的值。
- [ ] CSP：能强制的站点强制；Report-Only 的必须带上报地址；`connect-src` 不写 `'self' https:`；不为别的站放行域名；内联常量脚本改 hash。
- [ ] CDN 到源站是 Full (strict)，不是 Flexible（Flexible = 后台密码与会话 cookie 在公网上明文）。从外部判断不了，必须到面板核对。
- [ ] CDN 还原真实访客 IP 的配置在仓库里，否则限流与登录限速按 CDN 边缘 IP 记账。

## M. 同源多站点

- [ ] 列出同源下的全部站点与第三方脚本；确认每个站有自己的 CSP。
- [ ] 第三方 SDK 在 `sandbox` iframe 里或仅在用户主动选择后加载。
- [ ] 验收问句：同源任一站被注入脚本时，能否带 cookie 读到后台令牌？能，就是没隔离。
- [ ] 第三方服务（评论等）：后台入口有反向代理限流；先审后显；上传有体积与类型限制；`trusted_domains` 只写 https 来源；版本保持更新。

## N. 会话与登录

- [ ] 签名与会话密钥要求 ≥ 32 字节随机；代码里的最小长度检查与引导脚本的下限对齐。
- [ ] 图片代理等签名 URL：常量时间比较、HMAC 截断后的位数足够、过期即失效；**已过期的旧签名格式兼容分支删掉**。
- [ ] 提供带文件的响应（截图、代理图片）时加 `Content-Security-Policy: default-src 'none'; sandbox` 与 `nosniff`。
- [ ] 上传：MIME 白名单 + 文件头魔数校验 + 大小上限 + 随机文件名 + 落在 Web 根之外。
- [ ] 外部 HTML 与模型输出在**每条**写入路径上都过同一个净化白名单（含译文、二次加工的 Markdown）。

## O. systemd 加固

```bash
systemd-analyze security <app>-api.service      # 逐单元打分
grep -L '^User=' deploy/<app>/systemd/*.service  # 以 root 运行的单元清单
```

- [ ] 没有 `User=` 的单元列成清单；它们执行的可执行文件与脚本必须 **root 所有、其他用户不可写**——以 root 执行应用目录里的脚本，目录可写就是一条提权路径。
- [ ] 加固指令覆盖：`NoNewPrivileges`、`ProtectSystem`、`ProtectHome`、`PrivateTmp`、`PrivateDevices`、`ProtectClock`、`ProtectHostname`、`RestrictNamespaces`、`RestrictRealtime`、`CapabilityBoundingSet=`、`SystemCallArchitectures=native`、`RestrictAddressFamilies`。
- [ ] **不要**给 Node / V8 进程加 `MemoryDenyWriteExecute=yes`（JIT 需要可写可执行内存，加了起不来）。先在一台节点验证，再在低流量窗口上读者节点。
- [ ] 「生产」判定不要靠「声明了才开启」：两个环境标记都没声明时应按生产处理，而不是跳过拒启检查。
- [ ] 子进程用 `execFile` + 参数数组，不经过 shell；数据库口令经环境变量传给 `pg_dump`，不进命令行参数（同机其他用户能从进程列表读到）。

## P. 仓库卫生与重量

- [ ] 视频与大图不进 git 历史（Release 附件或媒体仓库）；`git count-objects -vH` 看对象库大小，与工作树对比。
- [ ] 字节相同的重复文件用哈希查重（跨仓库也会重复）。
- [ ] `.gitattributes` 的 vendored / generated 模式匹配真实路径。
- [ ] 机器侧配置进仓库；不随部署同步的手工安装层写明装法与回滚，并纳入漂移核对。
- [ ] shell 脚本 `set -euo pipefail`；首次引导后 `StrictHostKeyChecking=yes`；命令串里的变量加引号。
- [ ] 已关闭的功能模块：删除时连导入点和依赖一起处理；关闭的特性开关下仍被注册的路由也一并清理。
- [ ] 长文档把「现状 + 操作步骤」留在前面，日期化流水移到 `docs/history/`。

## Q. 只读审计方法

- [ ] 审计对象用 `git archive origin/main` 的快照（本地检出常落后远端、带着未提交改动）；不碰工作区、分支、stash。
- [ ] 线上只做普通 GET（看响应头、看 401/302/404）；不扫描、不写入、不利用。
- [ ] 每个结论带证据与分级（file:line、命令输出、实测时间；已验证 / 静态判断 / 待确认）。
- [ ] **成稿前逐条重测计数和行号**——凭记忆写的数字会错（案例 41）。
- [ ] 审计件放工作区 `docs/history/`，不进公开仓库；全文不含密钥值、主机 IP、凭据文件位置。
- [ ] 委派给子代理的结论，进报告前自己回代码复核；长会话里子代理结果可能丢失，关键数字自己读。
- [ ] 并行子代理一次不超过三四个（超过会被接口并发上限挡掉）。
- [ ] 区分「未逐行审阅」与「已确认无问题」，在报告里分开写。
