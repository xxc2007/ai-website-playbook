# Multi-site on One Origin & Static Site Release（同源多站点与静态站发布）

> 适用于「同一个域下挂主应用 + 若干静态站 + 第三方评论服务」的形态。占位符：`<app>`（主应用）、`<site>`（静态站名）、`https://example.com`。

## 1. 同源布局

```
https://example.com/            静态站 A
https://example.com/<site>/     静态站 B（多语言）
https://example.com/<app>/      主应用（SSR + API，带后台）
https://example.com/comment/    第三方评论服务
```

优点：一张证书、一份 nginx、CDN 一处配置。代价：**同源 = 同权限**。

## 2. 同源的风险与隔离

后台会话 Cookie 通常是 `Path=/`，会随所有发往这个域的请求发送。于是：同源任何一处被注入脚本 → 带 Cookie 读后台的「我是谁」接口拿到 CSRF 令牌 → 可以调用任意后台写接口。管理员只要在登录状态下访问了被污染的页面就会中招。触发前提（同源存在脚本注入）未必存在，但成本最低的隔离应当先做。

按成本从低到高：

1. **每个站点强制自己的 CSP**。没有内联可执行脚本的静态站可以直接强制。
2. **第三方 SDK 放进 `sandbox` iframe**（不带 `allow-same-origin`），或只保留不需要 SDK 的方案；确需同源加载时，只在用户主动选择后加载。
3. **后台会话 Cookie 的 `Path` 收到应用前缀**（如 `/<app>`）。
4. 中期：把带后台的应用迁到独立子域。

验收问句：同源任一站被注入脚本时，能否带 Cookie 读到后台令牌？能，就是没隔离。

## 3. 响应头与 CSP

### nginx `add_header` 的继承规则

子 location 一旦自己写了 `add_header`，**父级的所有 `add_header` 都不再下发**。于是每一层都重述一遍安全头，结果是同一个头出现两次、而且值冲突。

- **一个头只由一层下发**。HSTS、`Permissions-Policy`、`X-Content-Type-Options`、`Referrer-Policy`、`X-Frame-Options` 归 nginx 且只写一次；应用只保留随响应类型变化的部分（缓存头、面板的 `frame-ancestors`）。
- 冲突的 `X-Frame-Options`（`DENY` 与 `SAMEORIGIN` 并存）浏览器多半直接忽略这个头；多条 CSP 同时存在时取交集——实际策略和你以为写下的任何一份都不一样。
- 重复的 HSTS 是例外：浏览器取最大的 `max-age`，无害（但要知道这是在依赖浏览器行为）。

### CSP 上线顺序

1. 先确认站点没有内联可执行脚本、没有内联事件属性；确需保留的内联常量改成 hash 白名单。
2. Report-Only **并配上 `report-uri` / `report-to`**（不配上报地址的 Report-Only 等于没有 CSP），观察两周。
3. 转强制。每改一步用 `curl -D -` 复验实际下发的头。

要点：

- **策略按站定制**。共用一条策略会把别的站才需要的域名放进来（比如只有地图站才用的瓦片域名）。
- `connect-src` 不要写 `'self' https:`——那等于放行任意 HTTPS 主机；写实际需要的主机。
- CDN 注入的脚本要进白名单：走同源路径的（如 `/cdn-cgi/…` 的邮箱解码）自然放行；跨域的统计信标要么显式加域名，要么关掉该功能。
- 依赖内联样式属性的页面需要 `style-src 'unsafe-inline'`；nonce 用不了的地方（SSR 内联脚本 + 公共缓存）短期只能保留 `script-src 'unsafe-inline'`，并把内联脚本压到最少。

### CDN 到源站的加密模式

- Flexible 模式下浏览器到 CDN 是加密的，但 **CDN 到源站在公网上是明文**：后台密码、会话 Cookie、全部读者流量都可被路径上的人读取或篡改。
- 全站 HTTPS 之后设为 Full (strict)；HSTS 只能在确认全站 HTTPS 之后开。
- 这个模式从外部判断不了，必须到 CDN 面板核对——审计里把它列为「待确认」而不是「已安全」。

## 4. 边缘 nginx 配置即代码

- **权威配置必须在仓库里**，不是 `.example`：服务器上 `sudo nginx -T` 的输出与入库文件做 diff。
- HTTP 块只留 ACME 挑战 + `301` 到 HTTPS。两份近乎重复的 server 块（HTTP 与 HTTPS 各约 200 行）必然漂移。
- 公共 location 抽成 snippet（`include`）供两个 server 共用。
- 典型漂移样例：一处是 `location = /<app>` 加 308，另一处只有 `^~ /<app>/`；不带斜杠的 `^~ /<app>` 会连带匹配以 `/<app>` 开头的任何路径。
- 核对脚本把差异分成 `REGRESSION`（必须修）与 `KNOWN-GAP`（已知、只报不红，并注明怎么消除）。
- CDN 还原真实访客 IP 的 `real_ip` 配置也在仓库里；CDN 网段列表定期更新。
- `nginx -t` 不过就别 reload——这一层的错误会直接影响读者面。

## 5. 静态站发布链

```bash
# 1) 提交前必跑：重算资源指纹（HTML 里的 ?v=）与 sitemap 日期
node scripts/prepare-release.mjs

# 2) 推分支 + PR。CI 跑：
#    prepare-release --check · node --test · 校验三方库哈希 · 双语对照 · 链接 · 体积预算

# 3) 合并后把本地同步到 GitHub main（部署脚本会比对，不一致直接报错）
git fetch origin && git reset --hard origin/main

# 4) 发布：干净工作区 + 本地 HEAD = 远端 main → 原子符号链接切换，保留上一版
node tools/deploy-release.mjs <site>

# 5) 验收
bash scripts/verify-sync.sh          # 期望 ALL CHECKS PASSED
```

部署脚本的护栏（自己写时逐条对照）：

- `execFileSync` 无 shell；`StrictHostKeyChecking=yes`；已知主机文件可显式指定。
- 发布前比对本地 HEAD 与 GitHub `main`，不一致直接退出；工作区必须干净。
- 发布目录名含提交 SHA 前缀 + 时间戳；先把新符号链接指向候选目录，源站自检通过后再原子替换 live 链接，失败自动切回上一版。
- 保留上一版；旧版本的清理延后，且不删仍被 live / previous 引用的目录。
- 产物输出结构化结果（站点、提交、源站检查、是否保留了上一版），便于留档。

## 6. 每次都会遇到的坑

- 改了 HTML / CSS / JS / 图片后必须先跑 `prepare-release`，否则 CI 报 `Stale immutable resource URLs`。
- **已经推上去、CI 才红**：本地跑 `node scripts/prepare-release.mjs`，把它改动的指纹与日期作为一个新提交追加到同一分支，再推一次。不要 force 改写已推送的历史，也不要手改 `?v=`。
- sitemap 的 `lastmod` 断言「等于最后一次改动页面的提交日期」：提交前该测试必红、提交后自动通过——不要为它改脚本（案例 42）。
- **CDN 会把不带指纹的 URL 缓存成旧版**。核验线上是否生效，要取 HTML 里的指纹 URL 再拉资源。回退改动后也要重跑 `prepare-release`（HTML 变回旧版会改变指纹与日期）。
- **体积预算用脚本断言**（如按需影片 ≤ 10 MB）：换更大的素材前先决定抬预算还是压素材，并同步 README。预算脚本要能识别「文件不存在」——否则打印「✓ 0 KB」然后通过。
- **README 里的数字表若被测试按行标签读取，改文案不能改标签**（案例库外最常见的一类「只是改了文案却红了」）。
- 多语言页面：N 份手工拷贝不可持续（实测每页 280 多个可翻译片段，页面之间只有约一成的行相同）→ 一份模板 + 字符串表，构建产物入库，部署方式不变。每页带 `hreflang` 互链；`dir="rtl"` 的语言单独处理。

## 7. 静态站安全与卫生基线

- 零内联可执行脚本、零内联事件属性、零默认第三方脚本 → 可以直接强制 CSP。
- **三方库**：按需裁剪的子集 + `dependencies.json` 记录来源、版本与每个文件的 sha256，CI 校验。
- `.gitattributes` 把 vendored 目录标成 `linguist-vendored`、生成物标成 `linguist-generated`——**模式要匹配真实路径**（多一层目录、`.js` 变 `.mjs` 都会让标记失效），否则语言统计把三方库算成你的代码。
- CI：动作钉到提交 SHA、`permissions: contents: read`、`concurrency` 取消同分支的旧运行。Dependabot（依赖 + actions）与密钥推送保护都开。
- 动态拼接 HTML 的地方（如留言墙）统一过转义函数；**服务端返回的数值也当不可信字符串处理**（`textContent` 而不是拼进 `innerHTML`）。
- 匿名身份不要由公开信息推导（昵称的哈希任何人都能算出来并冒用）；用本地随机数。
- **评论服务**：先审后显；上传体积上限；后台入口在 nginx 加限流；`trusted_domains` 只写 https 来源；保持更新。
- 键盘可达性：表单控件上的 `outline:none` 会压掉全局的 `:focus-visible`。
- 密钥只存在服务器的运行时配置里（如地图服务的运行时 JSON），不入库；入库的 SDK key 用正则校验后才拼进 URL。

## 8. 仓库重量

- 视频、大图**不要进 git 历史**：每换一版，旧版就永久留在历史里，克隆和 CI 全量拉取都要下载。实测三个仓库的 `.git` 合计约 343 MiB，而工作树合计只有约 200 MB，差额全是被换掉的旧版视频。
- 新素材放 Release 附件或专用媒体仓库。
- 字节相同的重复文件用哈希查重（跨仓库也会重复）。
- 已入历史的不建议改写：禁止 force push 的政策不动，各节点也要重新克隆。
