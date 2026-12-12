# Reader Resilience（读者面韧性）

> 目标判据：**只要一个页面曾经成功返回过，后台再忙也必须先把那一版给读者，而不是 503。** 占位符同 SKILL.md。

## 1. 防线分层（从外到内）

| 层 | 作用 | 最容易出错的点 |
|---|---|---|
| CDN / 边缘缓存 | 吸掉大部分静态与命中请求 | 缓存键、真实访客 IP 还原 |
| nginx 公共缓存 | 源站慢或挂时先给上一版 | 路由漏掉语言前缀；`inactive` 太短；`must-revalidate` |
| 准入限速 | 单访客 / 爬虫 / 连接数分桶 | 把自己的数据请求算进读者桶 |
| 应用读闸 | SSR 预算、`statement_timeout`、stale fallback | 冷缓存首查超预算，部署后不预热 |
| 读者优先闸门 | 读者面一红就停后台腿 | 误杀读者查询的「粗暴杀慢查询」 |

任何「后台/内容面怎么折腾」的方案，先确认最外面两层还在：真实事故里主库被打满、health 503、SSH 只剩 banner 超时，而读者页一直按 200 吐出来——靠的就是公共缓存。

## 2. 公共缓存

```nginx
# http 级：缓存目录与路由表（不随应用部署同步的那一层）
proxy_cache_path /var/cache/nginx/<app>_public levels=1:2 keys_zone=<app>_public:16m ...;

# server / location 级
proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
proxy_cache_background_update on;
add_header X-<App>-Public-Cache $upstream_cache_status always;
```

- **`use_stale` 只在有条目时救得回来**。条目被回收（`inactive` 太短），就只能把源站的 503 原样吐给读者。`inactive` 取小时/天级；`keys_zone`、`max_size` 按条目数估算。
- **缓存路由表必须覆盖每种语言前缀**和各数据接口。漏掉整棵子树时，别的语言靠旧版顶着，漏掉的那部分每一屏都回源冷渲染（案例 20）。核对方法：对每种语言、每类页面 `curl -sI`，看状态头是 `MISS` / `HIT` 而不是 `BYPASS`。
- 跳过条件：带 `Authorization` 一律绕过；后台路径不进名单；`Origin` 的 `Cache-Control`、`Set-Cookie`、`Vary` 仍是权威。
- **缓存路由表（http 级 map）与随部署同步的 conf.d 片段是两个东西**。不随部署同步的那一层，把装法、备份、回滚写进文件头（先 `grep -rln` 找到真实文件名，别假设），并纳入漂移核对。
- **部署或重启后预热**：API 快照之外，再走一遍每种语言的入口页。条目页不逐个热，靠长保留期 + 读者访问后的后台刷新。

### 应用侧缓存头：不要 `must-revalidate`

```
# ✗ s-maxage 一过，nginx 必须阻塞回源，stale-while-revalidate 与后台更新全部作废
Cache-Control: public, max-age=0, s-maxage=59, must-revalidate

# ✓ 读者永远先拿上一版，刷新在后台做，5xx 兜成旧内容
Cache-Control: public, max-age=0, s-maxage=59, stale-while-revalidate=59, stale-if-error=86400
```

真实事故：一条 `must-revalidate` 让移动端 TTFB 到 16.5 秒（案例 21）。改动要同步更新缓存头的单元测试。

## 3. 排障顺序

读者 503 / 慢：

1. **先看缓存状态头**。`MISS` 或没有条目 = 缓存问题（路由没覆盖、条目被回收、没预热）；`STALE` 还慢或超时 = 源站或主库的问题。
2. **PSI 与 load**：`cat /proc/pressure/io`、`uptime`。`some` 接近 99% 且持续数分钟是饱和，不是尖峰。
3. **主库活动会话**：`SELECT pid, now() - query_start AS age, state, left(query, 80) FROM pg_stat_activity WHERE state <> 'idle' ORDER BY query_start;`
4. 最后才是防火墙、fail2ban、CDN。

症状库：

| 症状 | 含义 |
|---|---|
| 端口在监听但 `ss -ltn` 显示 `backlog=0`、curl 返回 000 | 事件循环卡死；API 冷启动要 2–3 分钟，重启 web 无效，等 api 就绪 |
| 首页 503 / 16–26 秒，`/api/site/stats` 504 | 主库被长查询与配置问题拖死（案例 19） |
| 读者 429 | 多半是自己的 prefetch / 数据请求打满了页面桶（案例 22） |
| 页面时好时坏、只有某个语言 503 | 那个语言前缀不在缓存路由里（案例 20） |

## 4. 限速不要打到自己人

- 一个读者一屏会 prefetch 十几条，再发若干数据请求。全部算进同一个页面桶，正常浏览就被自己的数据请求打回 429（移动端更明显）。
- 配比参考：页面级 `10r/s + burst 30`（人手翻不出这个速度，爬虫仍被压住）；便宜且自带应用层限流的 JSON 数据接口从页面桶豁免；`limit_conn` 给到 16 这个量级。
- **回环（部署验收、预热器）用空键，不进限速桶**：否则一口气取十几个页面会把自己打成 503。按 slot 计数时回环也会被算成一个访客——键要统一。
- 爬虫用独立的 zone，key 只对具名爬虫 UA 非空，真实读者不进桶。
- **限速键要用真实访客 IP**。CDN 后面在 nginx 还原（`real_ip_header` + `set_real_ip_from`，网段列表进仓库并定期更新）。
- 应用侧推导访客地址：CDN → nginx → 应用时，`X-Forwarded-For` 的**末跳是 CDN 边缘地址**，不处理就是所有访客共用一个应用层限流桶。用一个可配置的头名开关（如 `CLIENT_IP_HEADER`）适配不同的前置。

## 5. 周期任务必须有预算

每个周期任务（sweep、对账、统计、告警聚合、重新定优先级）都要有 `statement_timeout` + `lock_timeout` + 条数上限；超时跳过本轮（幂等）并写结构化 warn（含预算与被跳过的明细）。

```ts
// 每组读各自一个只读事务、各自一份预算
const rows = await sql.begin(async (tx) => {
  await tx`SET TRANSACTION READ ONLY`;
  await tx`SELECT set_config('statement_timeout', ${SWEEP_STATEMENT_TIMEOUT}, true),
                   set_config('lock_timeout', '250ms', true)`;
  return tx`SELECT ...`;
});
// 57014 = statement_timeout：回填让路，这一组下一轮再来
```

- **多组读不要放进同一个事务**。一条超时会把其余已查出的组一起回滚，每轮都「budget exhausted」，失败作业一次都没被重排。改成每组独立只读事务、各 6 秒预算，并把 `skippedGroups` 写进作业明细。
- **缓存新鲜期必须长于预热节拍**。预热脚本每 10 分钟打一次统计，而缓存的 `freshMs` 也是 10 分钟——等于每次都重算一轮全表聚合（实测单条 36–90 秒）。改成新鲜 1 小时、可陈旧 6 小时；根治是账本化计数（计数器表或 `reltuples`）。
- 入队放在事务外：事务里只做读。
- 积压时的全表扫描要设预算事务：两条无预算的周期任务（抬升老任务、重算就绪状态）在 4 千条积压时实测跑了 112 秒 / 157 秒，改成 5 秒预算事务、超时写 `budget exhausted` 并跳过。
- **执行器的代码树必须同步到含预算的提交**才生效——预算只加在读者节点上没有用。

### 队头阻塞（FIFO 饥饿）

队列是先进先出时，慢种类（正文翻译）排在队头会堵住后面的快种类（标题、事件名、日报）：几百条到期作业一条都不被领取，worker 看起来在岗。给快种类更高的 `priority`，并对存量做一次优先级回填。

### 读者保护型 kill 要精确

```sql
-- 只终止「活动超过 60 秒且 SQL 命中回填查询形态」的会话
where state = 'active'
  and now() - query_start > interval '60 seconds'
  and (query ilike '%english_attempts%' or query ilike '%translations tr%')
```

「杀所有超过 45 秒的查询」的粗暴版本会误杀读者查询并产生 503，实测不可用。

### 表膨胀

- 大表死行比例很高（实测 96%）时，`WHERE status='unknown'` 这类查询也要扫几百秒。
- 部分索引：`CREATE INDEX CONCURRENTLY … ON receipts(updated_at) WHERE status='unknown'`（后台跑，进度看 `pg_stat_progress_create_index`）+ 例行 vacuum。

## 6. PostgreSQL 的覆盖层与小内存机

- 参数生效优先级里，**`ALTER SYSTEM` 写入的 `postgresql.auto.conf` 覆盖所有 `conf.d`**。改 `conf.d` 没生效，或出现自己没写过的值（真实事故：`commit_delay = 2000`，每次提交停 2 秒，回执写入卡 1 分钟），先查来源：

  ```sql
  SELECT name, setting, source, pending_restart FROM pg_settings
  WHERE name IN ('commit_delay', 'max_connections', 'work_mem', 'shared_buffers');
  ```
- 重启要重启**真正的集群单元**（带版本号的 `postgresql@<ver>-main`）；`postgresql` 只是 umbrella（`ExecStart=/bin/true`）。
- 小内存机的 `max_connections` 有合理上限（实测约 80），前提是各执行器的池压到 2/2。重启集群 1–2 分钟停机，之后 API 冷启动还要 2–3 分钟，这期间 health 与页面交替 000/503。
- 小内存机的参考值：`shared_buffers` 约 96 MB、`effective_cache_size` 约 384 MB、`work_mem` 4 MB、`max_parallel_workers_per_gather=0`、`idle_in_transaction_session_timeout=60s`、`lock_timeout=10s`（按机器实际内存折算）。
- 自己加的 `conf.d/…runtime.conf` 用完就删，避免与 `auto.conf` 说法打架。

## 7. 英文腿与读者面的关系

英文回填是 IO 大户，详见 `i18n-operations.md`。要点：sweep 挪到夜间窗口；英文腿放在执行节点而不是读者机；实测英文腿一开，主库单条读 14–24 秒、英文页连续 10 分钟以上 503，关掉 30 秒内恢复——换哪台执行器都一样，瓶颈在主库所在的那台小机。
