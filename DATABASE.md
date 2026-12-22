# MAuto 平台数据库与数据存储说明

> 适用代码：`/Users/mairi/AI/MAuto/mauto-platform`（下称“项目根目录”）
> 依据：`src/mauto/schema.sql`、`src/mauto/db.py` 的轻量迁移、各 `api/*.py` 的实际读写逻辑，以及本地数据库实测结果
> 数据快照：2026-12-13，本地库 `data/mauto.db`（服务当时正在运行，WAL 有未合并写入）
> 服务器口径：裸机部署在 `/opt/mauto-platform`，数据目录为 `/opt/mauto-platform/data`

---

## 1. 存储方案与真实路径

### 1.1 技术选型

| 项目 | 结论 |
| --- | --- |
| 数据库 | SQLite 3（单文件），无独立数据库服务、无 Redis、无对象存储 |
| 访问方式 | Python 标准库 `sqlite3`，每个线程一个连接（`threading.local`），`timeout=15`、`check_same_thread=False` |
| 日志模式 | `PRAGMA journal_mode=WAL`（连接建立时设置，`schema.sql` 里也声明了） |
| 外键开关 | `PRAGMA foreign_keys=ON`，但**所有表都没有声明 FOREIGN KEY**，因此该开关实际不产生约束效果（详见第 3 节） |
| 建表方式 | 启动时执行 `schema.sql`（全部 `CREATE TABLE IF NOT EXISTS`），再由 `init_db()` 做“只加列”的轻量迁移 |
| 迁移工具 | 无 Alembic/版本表。仅支持补列，不支持删列、改类型、改约束 |
| 数据目录 | 环境变量 `MAUTO_DATA_DIR`，默认 `<项目根目录>/data`（`src/mauto/config.py`） |
| 文件存储 | 上传件、导出件、图片缓存都落在数据目录下的子目录，数据库只存**绝对路径** |

### 1.2 三处环境的数据库路径

| 环境 | 进程工作目录 | 数据库文件 | 说明 |
| --- | --- | --- | --- |
| 本地开发 | `/Users/mairi/AI/MAuto/mauto-platform` | `/Users/mairi/AI/MAuto/mauto-platform/data/mauto.db` | 未设置 `MAUTO_DATA_DIR` 时的默认值；`BASE_DIR` 由 `src/mauto/db.py` 反推为项目根目录 |
| 服务器（裸机 / systemd） | `/opt/mauto-platform` | `/opt/mauto-platform/data/mauto.db` | `DEPLOY.md` 的 systemd 示例没有设置 `MAUTO_DATA_DIR`，因此默认取 `<项目根>/data` |
| Docker / 托管平台 | 容器内 `/app` | `/app/data/mauto.db` | `docker-compose.yml` 设置 `MAUTO_DATA_DIR=/app/data`，并挂载命名卷 `mauto-data` |

无论哪套环境，WAL 模式都会在数据库旁生成两个伴生文件：

```
mauto.db        主库文件
mauto.db-wal    预写日志（可能含有尚未合并进主库的最新事务）
mauto.db-shm    共享内存索引（进程间协调用）
```

### 1.3 数据目录实测结构

本地 `data/` 目录（2026-12-13 实测）：

```text
data/
├── mauto.db              15,183,872 B
├── mauto.db-wal           2,467,912 B   ← 有未 checkpoint 的写入
├── mauto.db-shm              32,768 B
├── uploads/                             聊天附件 + 项目知识库文件
│   └── pf_44338459f9e74e92.txt
├── exports/                             导出产物（PPTX/PDF/PNG/MD/DOCX）
├── cache/                               仅在 PPT 含远程图片时创建，本地暂无
├── seed.lock                            种子的跨进程文件锁（空文件）
├── news-bootstrap.lock                  资讯首抓锁（空文件）
└── scheduler.lock                       调度器单实例锁（空文件）
```

### 1.4 运行参数要点

- 连接参数：`sqlite3.connect(DB_PATH, timeout=15, check_same_thread=False)`；写操作由 `db.ex()` 立即 `commit()`。
- 同一进程内所有请求线程共用同一个线程局部连接；多 worker 时每个 worker 各自持有连接。
- 调度器、资讯抓取、种子写入通过 `data/*.lock` 文件锁（`fcntl.flock`）保证多 worker 下只有一个进程执行。
- 数据库可读性检查入口：`GET /healthz` 执行 `SELECT 1`，失败返回 503。

---

## 2. 数据表清单与字段说明

### 2.1 总览

共 **24 张表**，全部为业务表，没有 SQLite 内部分区表（`sqlite_%` 除外）。

| 表名 | 用途 | 本地行数（快照） |
| --- | --- | --- |
| `user` | 账号 | 1 |
| `token` | 登录令牌 | 49 |
| `conversation` | 会话 | 44 |
| `message` | 消息 | 130 |
| `attachment` | 聊天上传附件元数据 | 0 |
| `task` | 定时任务定义 | 3 |
| `task_run` | 定时任务执行记录 | 33 |
| `notification` | 站内通知 | 34 |
| `news_category` | 资讯行业分类 | 10 |
| `news` | 资讯条目（RSS 抓取结果） | 3744 |
| `news_state` | 用户对资讯的已读/收藏 | 8 |
| `news_subscription` | 资讯订阅 | 0 |
| `news_sync` | 资讯同步状态（单行） | 1 |
| `plugin` | 插件市场条目 | 14 |
| `user_plugin` | 用户安装关系 | 6 |
| `plugin_call` | 插件调用日志 | 2 |
| `ppt_template` | PPT 模板 | 12 |
| `ppt_document` | PPT 文档 | 5 |
| `ppt_version` | PPT 历史版本 | 1 |
| `ppt_job` | PPT 生成任务 | 5 |
| `project` | 项目空间 | 2 |
| `project_file` | 项目知识库文件 | 1 |
| `project_member` | 项目成员 | 2 |
| `event_log` | 前端埋点事件 | 710 |

行数会随使用和 RSS 刷新变化；服务器上 `news`、`event_log`、`token` 通常显著多于本地。

通用约定：

- 主键全部是业务生成的字符串 ID，格式为“前缀 + 16 位十六进制”，例如 `c_`、`m_`、`t_`、`tr_`、`n_`、`p_`、`pd_`、`prj_`、`pf_`、`pm_`、`ev_`。
- 所有时间为 **UTC ISO 8601 字符串，精确到秒**，例如 `2026-12-13T13:59:42+00:00`；前端按 `Asia/Shanghai` 展示。
- 布尔值统一用 `INTEGER` 0/1 表示。
- 以 `_json` 结尾的列都是 JSON 文本，读取时经 `db.jload()` 容错解析，解析失败回退默认值。
- `TEXT` 列在 SQLite 中不强制长度，接口层的长度限制见“含义”列。

### 2.2 账号与会话

#### `user` — 账号

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 用户 ID，注册时生成 `u_` + 16 位十六进制 |
| `nickname` | TEXT | NOT NULL | 昵称，注册默认取邮箱 @ 前部分，接口限制 1~32 字 |
| `email` | TEXT | NOT NULL, UNIQUE | 登录邮箱，写入前统一转小写 |
| `password_hash` | TEXT | NOT NULL | `PBKDF2-HMAC-SHA256`，12 万轮，输出十六进制 |
| `salt` | TEXT | NOT NULL | 随机盐，`secrets.token_hex(8)`（16 个十六进制字符） |
| `avatar` | TEXT | 可空 | 头像地址；注册写空串，可由 `PATCH /users/me` 修改 |
| `status` | TEXT | NOT NULL, DEFAULT `'active'` | 账号状态；登录时只放行 `active`，其他值报“账号已被禁用”。代码中没有任何修改入口或管理后台 |
| `prefs_json` | TEXT | NOT NULL, DEFAULT `'{}'` | 用户偏好 JSON：`model`、`web_search`、`deep_think`、`theme`、`language`、`sidebar_collapsed` |
| `created_at` | TEXT | NOT NULL | 注册时间（UTC） |

#### `token` — 登录令牌

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `token` | TEXT | PK | `secrets.token_urlsafe(32)` 生成的随机串 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `created_at` | TEXT | NOT NULL | 签发时间 |

说明：

- Token 同时写入 HttpOnly Cookie `mauto_token`（`max_age` 30 天），也接受 `Authorization: Bearer`。
- **没有 `expires_at`、没有吊销标记**；退出登录只清 Cookie，不删除数据库行。因此 `token` 表只增不减，旧令牌在数据库层面永久有效。
- 实测 1 个用户对应 49 条令牌，属于多次登录累积。

#### `conversation` — 会话

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 会话 ID，`c_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id`，所有会话查询都带此条件做归属隔离 |
| `title` | TEXT | NOT NULL, DEFAULT `'新会话'` | 会话标题；首条用户消息前 20 字自动作为标题 |
| `project_id` | TEXT | 可空 | 逻辑引用 `project.id`；非空表示该会话属于某项目空间 |
| `model` | TEXT | NOT NULL, DEFAULT `'MAuto-Air'` | 会话最近使用的模型名 |
| `is_pinned` | INTEGER | NOT NULL, DEFAULT 0 | 是否置顶，列表排序优先 |
| `is_archived` | INTEGER | NOT NULL, DEFAULT 0 | 是否归档；归档会话不出现在默认列表 |
| `created_at` | TEXT | NOT NULL | 创建时间 |
| `updated_at` | TEXT | NOT NULL | 最近消息或改名时间，用于“最近”分组排序 |

索引：`idx_conv_user(user_id, is_archived, updated_at)`。

#### `message` — 消息

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 消息 ID，`m_` 前缀 |
| `conversation_id` | TEXT | NOT NULL | 逻辑引用 `conversation.id` |
| `role` | TEXT | NOT NULL | `user` / `assistant`；任务产出消息固定写 `assistant` |
| `content` | TEXT | NOT NULL, DEFAULT `''` | 消息正文；流式生成期间为空，结束后回写完整文本 |
| `tokens` | INTEGER | NOT NULL, DEFAULT 0 | 由 `llm.estimate_tokens()` 估算，不是真实计费值 |
| `status` | TEXT | NOT NULL, DEFAULT `'done'` | `generating`（生成中）/ `done` / `stopped`（用户停止或断连）/ `failed`（异常） |
| `model` | TEXT | 可空 | 该条消息使用的模型名 |
| `feedback` | INTEGER | NOT NULL, DEFAULT 0 | 用户反馈：`1` 赞、`-1` 踩、`0` 未反馈；前端再次点击同一按钮会归零 |
| `citations_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 引用卡片数组，元素形如 `{title, site, time, url, snippet}`；来源为联网检索或项目知识库 |
| `plugin_calls_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 本轮插件/联网搜索调用摘要（含名称、状态、耗时、输出片段），用于前端展示调用链 |
| `reasoning` | TEXT | NOT NULL, DEFAULT `''` | “深度思考”过程文本；仅在勾选深度思考时写入 |
| `attachments_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 用户消息携带的附件元数据（文件名、大小等）；不存文件本体，也不直接外键到 `attachment` |
| `created_at` | TEXT | NOT NULL | 消息时间；查询时配合 `rowid` 保证同秒顺序稳定 |

索引：`idx_msg_conv(conversation_id, created_at)`。

实测数据库中有 2 条长期停留在 `generating` 的记录，说明流式生成被中断（进程重启、客户端断开且未走到异常分支）时不会自动收敛，属于已知脏状态。

#### `attachment` — 聊天上传附件

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 附件 ID，`f_` 前缀，同时作为磁盘文件名主体 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `filename` | TEXT | NOT NULL | 用户原始文件名 |
| `stored_path` | TEXT | NOT NULL | 服务器上的**绝对路径**，形如 `<数据目录>/uploads/f_xxx.pdf` |
| `file_size` | INTEGER | NOT NULL, DEFAULT 0 | 字节数，单文件上限 50MB |
| `mime` | TEXT | 可空 | 浏览器上报的 Content-Type |
| `parse_status` | TEXT | NOT NULL, DEFAULT `'parsed'` | 文本抽取结果：`parsed` / `failed` |
| `text_excerpt` | TEXT | NOT NULL, DEFAULT `''` | 抽取文本前 20000 字，供模型引用 |
| `created_at` | TEXT | NOT NULL | 上传时间 |

说明：允许 pdf/docx/xlsx/pptx/txt/md/png/jpg。本地库该表为 0 行；代码里没有附件删除接口，删除消息也不会删除附件记录和磁盘文件，长期会产生孤儿文件。

### 2.3 定时任务与通知

#### `task` — 定时任务

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 任务 ID，`t_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `name` | TEXT | NOT NULL | 任务名，接口限制 1~30 字 |
| `prompt` | TEXT | NOT NULL | 执行指令，上限 2000 字；调度时交给 `llm.generate_once()` |
| `freq_type` | TEXT | NOT NULL | `daily` / `workdays` / `weekly` / `monthly` |
| `freq_value` | TEXT | NOT NULL, DEFAULT `''` | `weekly`：逗号分隔的星期序号，`0`=周一；`monthly`：1~28 的日期；其他类型为空 |
| `run_time` | TEXT | NOT NULL | `HH:MM` 本地执行时刻 |
| `timezone` | TEXT | NOT NULL, DEFAULT `'Asia/Shanghai'` | 计算 `next_run_at` 使用的时区 |
| `notify_types` | TEXT | NOT NULL, DEFAULT `'["inbox"]'` | 通知方式 JSON 数组：`inbox` / `email` / `wechat`（后两者仅生成一条模拟通知记录） |
| `output_format` | TEXT | NOT NULL, DEFAULT `'chat'` | `chat`：只写入任务会话；`file` / `markdown`：额外在 `exports/` 落一份 `task_<id>_<时间戳>.md` |
| `status` | TEXT | NOT NULL, DEFAULT `'enabled'` | `enabled` / `paused`；连续失败 3 次会自动改为 `paused` |
| `next_run_at` | TEXT | 可空 | 下次执行时间（UTC），调度线程按 `status='enabled' AND next_run_at <= now` 扫描 |
| `last_run_at` | TEXT | 可空 | 最近一次执行时间 |
| `last_status` | TEXT | 可空 | 最近一次结果：`success` / `failed` |
| `last_result` | TEXT | 可空 | 最近一次成功结果的前 5000 字 |
| `output_conversation_id` | TEXT | 可空 | **轻量迁移新增列**；每个任务复用的“任务产出”会话 ID，逻辑引用 `conversation.id` |
| `fail_count` | INTEGER | NOT NULL, DEFAULT 0 | 连续失败次数，达到 3 自动暂停；成功或重新启用时清零 |
| `retry_count` | INTEGER | NOT NULL, DEFAULT 0 | 当前失败后的重试轮次（0~2），每轮 5 分钟后重试 |
| `retry_at` | TEXT | 可空 | 下次重试时间（UTC）；非空且到期时调度器优先重试 |
| `created_at` | TEXT | NOT NULL | 创建时间 |
| `updated_at` | TEXT | NOT NULL | 更新时间 |

索引：`idx_task_due(status, next_run_at)`。

#### `task_run` — 任务执行记录

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 执行记录 ID，`tr_` 前缀 |
| `task_id` | TEXT | NOT NULL | 逻辑引用 `task.id` |
| `run_at` | TEXT | NOT NULL | 本次执行开始时间（UTC） |
| `status` | TEXT | NOT NULL | `success` / `failed` |
| `duration_ms` | INTEGER | NOT NULL, DEFAULT 0 | 执行耗时（毫秒），包含固定 sleep 的模拟耗时 |
| `result_content` | TEXT | NOT NULL, DEFAULT `''` | 模型完整输出；失败时为空 |
| `error_msg` | TEXT | NOT NULL, DEFAULT `''` | 失败原因，格式 `异常类型: 信息` |
| `summary` | TEXT | NOT NULL, DEFAULT `''` | **迁移新增列**；结果摘要（优先 Markdown 表格数据行，截断到 320 字） |
| `conversation_id` | TEXT | 可空 | **迁移新增列**；本次产出写入的会话 ID |
| `message_id` | TEXT | 可空 | **迁移新增列**；本次产出对应的消息 ID |
| `attempt` | INTEGER | NOT NULL, DEFAULT 1 | 第几次尝试（手动执行固定为 1，自动重试递增） |

索引：`idx_run_task(task_id, run_at)`。每个任务只保留最近 30 条执行记录，插入后立即清理更早的记录。

#### `notification` — 站内通知

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 通知 ID，`n_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `type` | TEXT | NOT NULL | `system`（注册欢迎）/ `task`（任务结果）/ `task_channel`（邮件、微信等外部渠道的模拟记录）/ `plugin`（插件审核） |
| `title` | TEXT | NOT NULL | 标题；`task_channel` 会加 `[email/wechat]` 前缀 |
| `body` | TEXT | NOT NULL, DEFAULT `''` | 正文或摘要 |
| `ref_type` | TEXT | NOT NULL, DEFAULT `''` | 关联对象类型：`task` / `conversation` / `plugin` / 空 |
| `ref_id` | TEXT | NOT NULL, DEFAULT `''` | 关联对象 ID，与 `ref_type` 搭配使用，无外键 |
| `is_read` | INTEGER | NOT NULL, DEFAULT 0 | 0 未读 / 1 已读 |
| `created_at` | TEXT | NOT NULL | 生成时间 |

索引：`idx_notif_user(user_id, is_read, created_at)`。

### 2.4 资讯模块

#### `news_category` — 行业分类

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 行业 ID，如 `ind_ai`、`ind_chip` |
| `name` | TEXT | NOT NULL | 行业名（电子、芯片、AI、医疗、教育、能源、汽车、金融、制造、消费） |
| `sort` | INTEGER | NOT NULL, DEFAULT 0 | 展示排序，种子按 1~10 写入 |
| `icon` | TEXT | NOT NULL, DEFAULT `''` | 行业图标（emoji 字符） |

说明：只在启动种子时插入，不覆盖已有记录；分类集合固定为 10 个。

#### `news` — 资讯条目

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | `news_` + 规范化 URL 的 MD5 前 14 位，同一链接天然去重 |
| `title` | TEXT | NOT NULL | RSS 标题，截断到 200 字 |
| `summary` | TEXT | NOT NULL, DEFAULT `''` | 摘要；取正文前 180 字，正文过短时退回标题 |
| `content` | TEXT | NOT NULL, DEFAULT `''` | 正文；RSS 内容上限 4000 字，详情页可按需补全到约 6000 字 |
| `source` | TEXT | NOT NULL, DEFAULT `''` | 媒体来源名（36氪、IT之家、虎嗅等） |
| `industry_id` | TEXT | NOT NULL | 逻辑引用 `news_category.id`；由标题/摘要关键词打分归类 |
| `publish_at` | TEXT | NOT NULL | 原文发布时间（UTC）；解析失败时取抓取时间 |
| `heat` | INTEGER | NOT NULL, DEFAULT 0 | 热度指数，抓取时按发布时间排序线性生成（1000~100000），仅用于“热榜”排序 |
| `status` | TEXT | NOT NULL, DEFAULT `'online'` | 目前只写 `online`，代码没有下架/审核流程 |
| `ai_points_json` | TEXT | NOT NULL, DEFAULT `'[]'` | AI 摘要缓存，形如 `{summary, points[], model}`；首次打开详情页生成，正文更新后重置为 `[]` |
| `url` | TEXT | NOT NULL, DEFAULT `''` | 原文链接；**空字符串表示历史演示数据**，每次真实抓取会执行 `DELETE FROM news WHERE url = ''` |
| `cover` | TEXT | NOT NULL, DEFAULT `''` | 预留封面字段；种子和抓取都写空串，前端也未读取，**实际未使用** |
| `read_count` | INTEGER | NOT NULL, DEFAULT 0 | 详情页每打开一次 +1，用于“热榜”排序 |

索引：`idx_news_ind(industry_id, publish_at)`。写入策略：单次同步最多取 240 条（`MAUTO_NEWS_MAX_ITEMS`），抓取成功后删除 45 天前且 `url != ''` 的条目。因此库内总量是“45 天内累积”，实测已达 3744 条，并非恒定 240 条。

#### `news_state` — 用户资讯状态

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `user_id` | TEXT | NOT NULL, 联合 PK | 逻辑引用 `user.id` |
| `news_id` | TEXT | NOT NULL, 联合 PK | 逻辑引用 `news.id` |
| `is_read` | INTEGER | NOT NULL, DEFAULT 0 | 是否已读；打开详情即置 1 |
| `is_favorite` | INTEGER | NOT NULL, DEFAULT 0 | 是否收藏；再次点击取消 |
| `created_at` | TEXT | NOT NULL | 首次建立状态的时间；后续更新不改写 |

主键 `(user_id, news_id)`，无自增 ID。资讯被 45 天清理后，此表会留下无主记录。

#### `news_subscription` — 资讯订阅

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 订阅 ID，`sub_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `type` | TEXT | NOT NULL | `industry`（按行业）/ `keyword`（按关键词） |
| `target_id` | TEXT | NOT NULL, DEFAULT `''` | `type=industry` 时为 `news_category.id` |
| `keyword` | TEXT | NOT NULL, DEFAULT `''` | `type=keyword` 时的关键词 |
| `created_at` | TEXT | NOT NULL | 订阅时间 |

说明：接口支持增删查，但资讯列表、推荐和通知逻辑**都没有读取此表**，目前只是“存下来并在分类接口回显”，属于未闭环功能。

#### `news_sync` — 资讯同步状态

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 固定为 `'latest'`，全表只有一行 |
| `started_at` | TEXT | NOT NULL, DEFAULT `''` | 本次同步开始时间 |
| `finished_at` | TEXT | NOT NULL, DEFAULT `''` | 成功结束时间；失败时为空 |
| `item_count` | INTEGER | NOT NULL, DEFAULT 0 | 当前保有的真实资讯条数 |
| `feed_ok` | INTEGER | NOT NULL, DEFAULT 0 | 成功抓取的 RSS 源数量 |
| `feed_total` | INTEGER | NOT NULL, DEFAULT 0 | RSS 源总数（当前 14） |
| `error` | TEXT | NOT NULL, DEFAULT `''` | 部分失败或整体失败的原因汇总 |

用途：10 分钟节流判断、前端 `/news` 状态展示、后台 30 分钟自动刷新判断。

### 2.5 插件模块

#### `plugin` — 插件条目

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 官方插件用固定 ID（如 `plugin_web_search`），自建为 `p_` 前缀 |
| `name` | TEXT | NOT NULL | 插件名，自建上限 20 字 |
| `icon` | TEXT | NOT NULL, DEFAULT `''` | 图标字符 |
| `description` | TEXT | NOT NULL, DEFAULT `''` | 一句话简介，发布前必填 |
| `detail` | TEXT | NOT NULL, DEFAULT `''` | 详情页长描述 |
| `category` | TEXT | NOT NULL, DEFAULT `'办公效率'` | 办公效率 / 数据分析 / 内容创作 / 生活服务 / 开发工具 |
| `type` | TEXT | NOT NULL, DEFAULT `'public'` | 种子为 `public`；用户自建为 `custom` |
| `author_id` | TEXT | 可空 | 逻辑引用 `user.id`；`NULL` 表示官方插件 |
| `status` | TEXT | NOT NULL, DEFAULT `'approved'` | 生命周期：`draft` → `pending`（发布送审）→ `approved` / `rejected`；查询“我的插件”时还过滤了 `offline`，但代码从未写入该值 |
| `install_count` | INTEGER | NOT NULL, DEFAULT 0 | 安装数，安装 +1、卸载 -1（不低于 0） |
| `rating` | REAL | NOT NULL, DEFAULT 4.8 | 评分，仅种子赋值与回显，无打分接口 |
| `rating_count` | INTEGER | NOT NULL, DEFAULT 128 | 评分人数，同上 |
| `version` | TEXT | NOT NULL, DEFAULT `'1.0.0'` | 版本号，自建插件初始 `0.1.0` |
| `changelog` | TEXT | NOT NULL, DEFAULT `''` | 更新日志（种子统一写一段说明） |
| `params_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 参数定义数组：`{name, type, desc, required}`，调试时校验必填 |
| `examples_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 输入输出示例数组 |
| `permissions_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 权限声明字符串数组；非空时安装会提示需授权 |
| `auth_type` | TEXT | NOT NULL, DEFAULT `'none'` | 鉴权方式，目前均为 `none` |
| `api_url` | TEXT | NOT NULL, DEFAULT `''` | 真实调用地址；为空时走内置沙箱模拟 |
| `reject_reason` | TEXT | NOT NULL, DEFAULT `''` | 审核驳回原因 |
| `created_at` | TEXT | NOT NULL | 创建时间 |
| `updated_at` | TEXT | NOT NULL | 更新时间 |

#### `user_plugin` — 用户安装关系

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 关系 ID，`up_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `plugin_id` | TEXT | NOT NULL | 逻辑引用 `plugin.id` |
| `status` | TEXT | NOT NULL, DEFAULT `'enabled'` | `enabled` / `disabled`；对话中只允许调用 `enabled` 的插件 |
| `is_default` | INTEGER | NOT NULL, DEFAULT 0 | 是否默认插件；设为默认时会先把该用户其他记录清零，保证唯一 |
| `authorized` | INTEGER | NOT NULL, DEFAULT 0 | 是否已完成权限授权 |
| `installed_at` | TEXT | NOT NULL | 安装时间 |

唯一约束：`UNIQUE(user_id, plugin_id)`，重复安装走更新。

#### `plugin_call` — 插件调用记录

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 调用 ID，`pc_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `plugin_id` | TEXT | NOT NULL | 逻辑引用 `plugin.id` |
| `conversation_id` | TEXT | 可空 | 逻辑引用 `conversation.id`；插件调试台调用时为 `NULL` |
| `input_json` | TEXT | NOT NULL, DEFAULT `'{}'` | 实际传给插件的参数 |
| `output` | TEXT | NOT NULL, DEFAULT `''` | 输出文本；对话中截断到 2000 字 |
| `duration_ms` | INTEGER | NOT NULL, DEFAULT 0 | 调用耗时（含模拟耗时） |
| `status` | TEXT | NOT NULL, DEFAULT `'success'` | `success` / `failed`（当前模拟逻辑只写 success） |
| `created_at` | TEXT | NOT NULL | 调用时间 |

无清理策略，长期只增不减。

### 2.6 PPT 模块

#### `ppt_template` — 模板

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 模板 ID，与 `ppt_design.DESIGNS` 的 `design.id` 一致 |
| `name` | TEXT | NOT NULL | 模板名 |
| `category` | TEXT | NOT NULL | 商务汇报 / 教育教学 / 科技互联网 / 医疗健康 / 政府政务 / 简约通用 |
| `style` | TEXT | NOT NULL | 简约 / 科技 / 国潮 / 扁平 |
| `ratio` | TEXT | NOT NULL, DEFAULT `'16:9'` | 画布比例，也作为新建文档的默认比例 |
| `page_count` | INTEGER | NOT NULL, DEFAULT 12 | 推荐页数，仅展示 |
| `use_count` | INTEGER | NOT NULL, DEFAULT 0 | 使用次数；看详情或生成文档时 +1 |
| `color_a` | TEXT | NOT NULL, DEFAULT `'#1A5CC8'` | 主色，用作封面底色与文档 `cover_color` |
| `color_b` | TEXT | NOT NULL, DEFAULT `'#5B8DEF'` | 辅助色 |
| `layout` | TEXT | NOT NULL, DEFAULT `'classic'` | 版式标识，与设计器中的 `design.id` 对齐 |

注意：启动时 `seed_ppt_templates()` 会用代码中的设计常量**覆盖更新**除 `use_count` 外的字段。手工改库里的模板名/配色，下次启动会被改回。

#### `ppt_document` — PPT 文档

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 文档 ID，`pd_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `template_id` | TEXT | NOT NULL | 逻辑引用 `ppt_template.id`；可随编辑切换 |
| `title` | TEXT | NOT NULL | 标题，上限 60 字 |
| `content_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 页面数组，元素含 `title/subtitle/bullets/metrics/notes/layout` 等；真实内容全部在此 |
| `page_count` | INTEGER | NOT NULL, DEFAULT 0 | 页数，与 `content_json` 长度同步 |
| `ratio` | TEXT | NOT NULL, DEFAULT `'16:9'` | 比例 |
| `style` | TEXT | NOT NULL, DEFAULT `'简约'` | 来自模板的风格名 |
| `cover_color` | TEXT | NOT NULL, DEFAULT `'#1A5CC8'` | 封面主色 |
| `version` | INTEGER | NOT NULL, DEFAULT 1 | 当前版本号；每次改页面 +1 |
| `created_at` | TEXT | NOT NULL | 创建时间；**月度配额按此列统计**（每月 20 份） |
| `updated_at` | TEXT | NOT NULL | 更新时间 |

#### `ppt_version` — 文档历史版本

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 版本记录 ID，`pv_` 前缀 |
| `document_id` | TEXT | NOT NULL | 逻辑引用 `ppt_document.id` |
| `version` | INTEGER | NOT NULL | 保存时的旧版本号 |
| `content_json` | TEXT | NOT NULL, DEFAULT `'[]'` | 该版本的完整页面数据快照 |
| `created_at` | TEXT | NOT NULL | 快照时间 |

每次修改 `slides` 会先插入一条旧版本，再删除只保留最近 10 条。回滚操作会直接改文档，不额外生成版本记录。

#### `ppt_job` — 生成任务

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 任务 ID，`pj_` 前缀 |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `title` | TEXT | NOT NULL | 生成主题 |
| `status` | TEXT | NOT NULL, DEFAULT `'running'` | `running` / `success` / `failed` |
| `progress` | INTEGER | NOT NULL, DEFAULT 0 | 进度 0~100，供前端轮询 |
| `message` | TEXT | NOT NULL, DEFAULT `''` | 当前阶段文案或失败原因 |
| `doc_id` | TEXT | 可空 | 成功后逻辑引用 `ppt_document.id` |
| `payload_json` | TEXT | NOT NULL, DEFAULT `'{}'` | 生成入参快照（主题、页数、模板、大纲等） |
| `created_at` | TEXT | NOT NULL | 创建时间 |
| `updated_at` | TEXT | NOT NULL | 更新时间 |

启动时会删除“创建超过 1 天且仍为 running”的僵尸任务；成功/失败记录不会自动清理。

### 2.7 项目空间

#### `project` — 项目

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 项目 ID，`prj_` 前缀 |
| `owner_id` | TEXT | NOT NULL | 逻辑引用 `user.id`，拥有者 |
| `name` | TEXT | NOT NULL | 项目名，1~50 字 |
| `description` | TEXT | NOT NULL, DEFAULT `''` | 描述，≤200 字 |
| `icon` | TEXT | NOT NULL, DEFAULT 文件夹图标 | 项目图标字符 |
| `color` | TEXT | NOT NULL, DEFAULT `'#1A5CC8'` | 主题色 |
| `visibility` | TEXT | NOT NULL, DEFAULT `'private'` | `private` / `team`；**只做存储与回显，所有鉴权都基于 owner 和 `project_member`，该字段不参与权限判断** |
| `instructions` | TEXT | NOT NULL, DEFAULT `''` | 项目指令，会拼进该项目的对话提示词 |
| `is_archived` | INTEGER | NOT NULL, DEFAULT 0 | 是否归档 |
| `is_deleted` | INTEGER | NOT NULL, DEFAULT 0 | 软删除标记；删除进回收站时不物理删数据 |
| `deleted_at` | TEXT | 可空 | 删除时间；接口向用户展示“剩余 30 天”，但**没有定时清理任务真正执行物理删除** |
| `created_at` | TEXT | NOT NULL | 创建时间 |
| `updated_at` | TEXT | NOT NULL | 更新时间 |

#### `project_file` — 项目知识库文件

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 文件 ID，`pf_` 前缀，也是磁盘文件名主体 |
| `project_id` | TEXT | NOT NULL | 逻辑引用 `project.id` |
| `folder` | TEXT | NOT NULL, DEFAULT `'根目录'` | 虚拟文件夹名，不是真实目录 |
| `file_name` | TEXT | NOT NULL | 原始文件名，可重命名 |
| `stored_path` | TEXT | NOT NULL | 磁盘**绝对路径**，形如 `<数据目录>/uploads/pf_xxx.pdf` |
| `file_size` | INTEGER | NOT NULL, DEFAULT 0 | 字节数；单文件上限 100MB，单项目 500 个 |
| `mime` | TEXT | NOT NULL, DEFAULT `''` | 浏览器上报类型 |
| `parse_status` | TEXT | NOT NULL, DEFAULT `'parsed'` | `parsed` / `failed`，可手动重新解析 |
| `text_len` | INTEGER | NOT NULL, DEFAULT 0 | 抽取文本总长度 |
| `text_excerpt` | TEXT | NOT NULL, DEFAULT `''` | 前 20000 字，用于对话引用与项目上下文 |
| `created_at` | TEXT | NOT NULL | 上传时间 |

删除文件只删数据库行，不删磁盘文件；删除项目不级联删除文件记录或文件本体。

本地实测唯一条目：

```text
id          = pf_44338459f9e74e92
stored_path = /Users/mairi/AI/MAuto/mauto-platform/data/uploads/pf_44338459f9e74e92.txt
```

这是**迁移时最容易踩的坑**：换机器后若数据目录绝对路径变化，该记录会指向不存在的文件。

#### `project_member` — 项目成员

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 成员关系 ID，`pm_` 前缀 |
| `project_id` | TEXT | NOT NULL | 逻辑引用 `project.id` |
| `user_id` | TEXT | NOT NULL | 逻辑引用 `user.id` |
| `role` | TEXT | NOT NULL, DEFAULT `'viewer'` | `owner` / `editor` / `viewer`；创建项目时自动为拥有者写一条 `owner` |
| `created_at` | TEXT | NOT NULL | 加入时间 |

唯一约束：`UNIQUE(project_id, user_id)`。成员管理只允许 owner 操作，且不能修改/移除 owner 行。

### 2.8 埋点

#### `event_log` — 行为事件

| 字段 | 类型 | 约束 / 默认 | 业务含义与来源 |
| --- | --- | --- | --- |
| `id` | TEXT | PK | 事件 ID，`ev_` 前缀 |
| `user_id` | TEXT | 可空 | 逻辑引用 `user.id`；理论上允许匿名，但当前所有调用点都已登录 |
| `event` | TEXT | NOT NULL | 事件名，截断到 40 字 |
| `payload_json` | TEXT | NOT NULL, DEFAULT `'{}'` | 事件参数 JSON |
| `created_at` | TEXT | NOT NULL | 事件时间 |

已知事件：`page_view`、`send_message`、`stop_generate`、`chat_done`、`create_conversation`、`delete_conversation`、`click_news`、`create_task`、`run_task`、`install_plugin`、`generate_ppt`、`export_ppt`、`create_project`。

**只写不读**：代码中没有任何查询 `event_log` 的接口；也没有清理策略。实测 710 行，是增长最快的表之一。

### 2.9 未使用 / 已废弃 / 名不副实清单

| 对象 | 结论 | 依据 |
| --- | --- | --- |
| `news.cover` | 从未写入有效值，也未被任何查询返回 | 种子与抓取均写 `''` |
| `project.visibility` | 仅存储、回显，不参与鉴权 | 列表/详情/写权限全走 owner 或 `project_member` |
| `news_subscription` 整表 | 有增删查接口，但推荐、筛选、通知均未使用 | `api/news.py` 中仅 CRUD |
| `event_log` 整表 | 只写不读，无后台分析、无保留策略 | `deps.py` 唯一写入点 |
| `attachment` 整表 | 聊天上传会写，但无删除联动、无清理；本地为 0 行 | `api/chat.py` 仅 insert/select |
| `user.status` | 只有登录时的 `active` 判断，没有任何禁用入口 | `auth.py` |
| `plugin.status = 'offline'` | 查询里出现，但代码从不写入 | `api/plugins.py` |
| `task.retry_count` | 语义是“本次失败后的重试轮次”，不是累计次数；累计在 `fail_count` | `scheduler.py` |
| `message.status = 'generating'` | 中断后不会自愈，实测残留 2 条 | `api/chat.py` 流式异常分支只处理 `failed` |
| `project.deleted_at` + “30 天” | 回收站提示是前端固定文案，无到期物理清理 | `api/projects.py` 只有 restore |
| `token` 过期 | Cookie 30 天，但数据库行永不过期、登出不删除 | `auth.py` |

---

## 3. 表之间的关联关系

### 3.1 重要前提：只有逻辑外键，没有数据库约束

`schema.sql` 中**没有任何 `FOREIGN KEY` / `REFERENCES` 声明**，实测每张表的 `PRAGMA foreign_key_list` 都为空。`db.py` 虽然执行了 `PRAGMA foreign_keys=ON`，但没有约束可校验，因此：

- 可以插入任意不存在的 `user_id`、`conversation_id`；
- 删除主表不会自动删除/置空子表；
- 不存在 `ON DELETE CASCADE`、`RESTRICT`、`SET NULL`。

所有“级联”都由应用代码手写完成，见 3.3。

### 3.2 逻辑引用关系

| 子表.字段 | 引用 | 关系语义 | 是否强制 |
| --- | --- | --- | --- |
| `token.user_id` | `user.id` | 令牌属于用户 | 否 |
| `conversation.user_id` | `user.id` | 会话归属 | 否 |
| `conversation.project_id` | `project.id` | 会话挂载到项目（可空） | 否 |
| `message.conversation_id` | `conversation.id` | 消息属于会话 | 否 |
| `attachment.user_id` | `user.id` | 附件归属 | 否 |
| `task.user_id` | `user.id` | 任务归属 | 否 |
| `task.output_conversation_id` | `conversation.id` | 任务产出会话 | 否 |
| `task_run.task_id` | `task.id` | 执行记录属于任务 | 否 |
| `task_run.conversation_id` | `conversation.id` | 本次产出会话 | 否 |
| `task_run.message_id` | `message.id` | 本次产出消息 | 否 |
| `notification.user_id` | `user.id` | 通知归属 | 否 |
| `notification.ref_id` | 由 `ref_type` 决定 | 多态引用（task / conversation / plugin） | 否 |
| `news.industry_id` | `news_category.id` | 资讯所属行业 | 否 |
| `news_state.user_id` | `user.id` | 状态归属 | 否 |
| `news_state.news_id` | `news.id` | 状态对应资讯 | 否 |
| `news_subscription.user_id` | `user.id` | 订阅归属 | 否 |
| `news_subscription.target_id` | `news_category.id`（当 `type=industry`） | 订阅目标 | 否 |
| `plugin.author_id` | `user.id` | 自建插件作者（官方为 NULL） | 否 |
| `user_plugin.user_id` | `user.id` | 安装归属 | 有唯一约束 |
| `user_plugin.plugin_id` | `plugin.id` | 安装的插件 | 有唯一约束 |
| `plugin_call.user_id` | `user.id` | 调用者 | 否 |
| `plugin_call.plugin_id` | `plugin.id` | 被调用插件 | 否 |
| `plugin_call.conversation_id` | `conversation.id` | 来源会话（调试为 NULL） | 否 |
| `ppt_document.user_id` | `user.id` | 文档归属 | 否 |
| `ppt_document.template_id` | `ppt_template.id` | 使用的模板 | 否 |
| `ppt_version.document_id` | `ppt_document.id` | 版本属于文档 | 否 |
| `ppt_job.user_id` | `user.id` | 生成任务归属 | 否 |
| `ppt_job.doc_id` | `ppt_document.id` | 成功后的产物 | 否 |
| `project.owner_id` | `user.id` | 项目拥有者 | 否 |
| `project_file.project_id` | `project.id` | 文件属于项目 | 否 |
| `project_member.project_id` | `project.id` | 成员关系 | 有唯一约束 |
| `project_member.user_id` | `user.id` | 成员 | 有唯一约束 |
| `event_log.user_id` | `user.id` | 事件归属（可空） | 否 |

### 3.3 代码里的实际级联行为

| 删除动作 | 代码实际处理 | 未处理（会留下孤儿） |
| --- | --- | --- |
| 删除会话 `DELETE /conversations/{id}` | 先删 `message`，再删 `conversation` | `task_run.conversation_id/message_id`、`task.output_conversation_id`、`plugin_call.conversation_id`、项目里的会话计数（实时统计，无残留） |
| 清空全部会话 | 循环删除消息后删除该用户全部会话 | 同上；任务产出会话也会被删，任务下次执行会新建 |
| 删除任务 `DELETE /tasks/{id}` | 先删 `task`，再删 `task_run` | 已生成的“任务产出”会话和消息保留（设计如此）；`exports/task_*.md` 保留 |
| 删除 PPT 文档 `DELETE /ppt/documents/{id}` | 删 `ppt_document` + `ppt_version` | `ppt_job.doc_id` 悬空；`exports/` 中已导出的文件保留 |
| 删除项目 `DELETE /projects/{id}` | 仅软删除：`is_deleted=1`、`is_archived=1`、`deleted_at=now` | 项目文件记录、项目成员、项目会话均保留；无物理清理 |
| 删除项目文件 | 只删 `project_file` 行 | `data/uploads/pf_*` 磁盘文件保留 |
| 删除消息（重新生成/编辑） | 按 `rowid` 条件删消息 | 附件记录与文件、`task_run.message_id`、`plugin_call` 保留 |
| 删除资讯（45 天清理、清理演示数据） | `DELETE FROM news` | `news_state` 对应行残留 |
| 卸载插件 | 删 `user_plugin` 行 | `plugin_call` 历史保留 |
| 删除通知 / 用户 | 无删除接口 | — |

### 3.4 数据完整性风险

1. `conversation.user_id` 无外键：若手工删 `user`，会话仍在，但登录接口无法再访问，形成“不可见但占空间”的数据。
2. `news_state` 与 `news` 无级联：每次资讯刷新清理旧条目都会产生孤儿状态。
3. `task_run.conversation_id/message_id` 与产出会话无级联：删会话后执行记录里的跳转 ID 会失效。
4. 所有 `stored_path` 都没有校验存在性：文件被手工清理后，下载接口会在 `FileResponse` 阶段报错。
5. 金额/计数类字段（`install_count`、`read_count`、`use_count`）都是“读改写”式的 `+1`，没有事务包裹，多 worker 并发下可能少计，但不影响主要功能。

---

## 4. 非数据库形态的数据

数据库只保存“元数据 + 路径 + 文本”，真实文件和其他状态分散在以下位置。

### 4.1 数据目录内的文件

| 路径 | 内容 | 谁写入 | 是否可重建 | 备份建议 |
| --- | --- | --- | --- | --- |
| `data/mauto.db` | 全部结构化数据 | SQLite | 否 | 必须 |
| `data/mauto.db-wal` | 未 checkpoint 的事务 | SQLite | 否（含最新写入） | 运行中备份必须一并处理 |
| `data/mauto.db-shm` | WAL 共享内存索引 | SQLite | 是 | 可随 WAL 一起拷，恢复时可删 |
| `data/uploads/f_*` | 聊天附件原文件 | `POST /files` | 否 | 必须 |
| `data/uploads/pf_*` | 项目知识库原文件 | `POST /projects/{id}/files` | 否 | 必须 |
| `data/exports/` | PPT 导出（`.pptx/.pdf/.png`）、会话导出（`.md/.docx`）、任务产物（`task_*.md`） | 导出接口、任务执行 | 大部分可从数据库重新生成，但历史导出件本身不自动重建 | 建议保留；体积大时可按需清理 |
| `data/cache/pptimg_*.img` | PPT 渲染时下载的远程图片 | `ppt_render._local_image()` | 是（可重新下载） | 可不备份 |
| `data/seed.lock` | 种子初始化文件锁 | 启动流程 | 是 | 不需要 |
| `data/news-bootstrap.lock` | 资讯首抓文件锁 | 启动流程 | 是 | 不需要 |
| `data/scheduler.lock` | 调度器单实例锁 | 启动流程 | 是 | 不需要 |

文件名规则：上传件以数据库 ID 命名（`f_<16hex>.<ext>`、`pf_<16hex>.<ext>`），原始文件名只存在数据库；导出件以“标题_时间戳.格式”命名，同名会因时间戳不同而共存，**不会自动清理**。

### 4.2 会话 token

- 数据库 `token` 表：令牌明文 + `user_id` + 创建时间，无过期字段。
- 浏览器 Cookie：`mauto_token`，`HttpOnly`，`SameSite`/`Secure`/`Domain` 由环境变量控制，`max_age=30 天`。
- 也支持 `Authorization: Bearer <token>`。
- 安全含义：恢复旧数据库会连带恢复旧登录态；如果要强制全员重新登录，恢复后执行 `DELETE FROM token;`。

### 4.3 缓存

| 缓存 | 位置 | 生命周期 | 说明 |
| --- | --- | --- | --- |
| 联网检索结果 | 进程内存 `websearch._CACHE` | 10 分钟 | 重启即失效；不落盘 |
| 资讯正文/摘要/AI 要点 | `news` 表 | 持久 | 抓取结果与 `ai_points_json` 都在库内，属于“数据库里的缓存” |
| 资讯同步状态 | `news_sync` 表 | 持久（单行覆盖） | 用于 10 分钟节流 |
| PPT 预览 PNG | 进程内存 `ppt_render._PREVIEW_CACHE`（LRU 320 条） | 进程生命周期 | 重启即失效 |
| PPT 远程图片 | `data/cache/pptimg_*.img` | 持久，无清理 | 只在生成内容含远程图片地址时产生 |
| 静态资源 | 浏览器 / 反向代理 | 由 `MAUTO_STATIC_CACHE_SECONDS` 控制 | 不是业务数据 |

### 4.4 日志

- 应用日志统一输出到 **stdout**（`config.configure_logging()`），没有写文件。
- 本地：日志留在启动终端；没有轮转。
- Docker：`json-file` 驱动，单文件 10MB、保留 5 个（`docker-compose.yml`）。
- systemd：由 journald 收集（`journalctl -u <服务名>`）。
- 访问日志：uvicorn `access_log=True`，同样走 stdout。
- 结论：**日志不在 `data/` 里**，备份数据目录不会备份日志；需要留档时单独收集 journald / Docker 日志。

### 4.5 配置与密钥

- `.env`（或 systemd `EnvironmentFile`、Docker 环境变量）：数据库路径、域名、Cookie 策略、`MAUTO_LLM_API_KEY` 等。
- `.env` 已在 `.gitignore` 中，不随代码走；**备份数据目录时不会包含它**，迁移时需单独复制或重新配置。
- `MAUTO_DATA_DIR` 一旦改变，数据库与文件路径随之改变；`stored_path` 不会自动跟着变。

### 4.6 不在本项目内的数据

- 真实大模型调用：请求发往 `MAUTO_LLM_BASE_URL`，平台不保存请求日志。
- 联网搜索与 RSS：结果落在内存缓存或 `news` 表，原始网页不归档。
- 邮件/微信通知：代码只写一条 `task_channel` 通知记录，**没有真实发送**。

---

## 5. 备份与迁移建议

### 5.1 备份范围

最小完整备份 = **整个数据目录**（因为只有它同时包含数据库和文件）：

```text
/opt/mauto-platform/data/          # 服务器
/Users/mairi/AI/MAuto/mauto-platform/data/   # 本地
/app/data/                         # 容器内（对应命名卷 mauto-data）
```

加上数据目录之外的 `.env`（或记录环境变量清单）。

不需要备份：`.venv/`、`__pycache__/`、`static/`、`src/`（可由 Git 恢复）、`data/*.lock`、`data/cache/`。

### 5.2 运行中备份：不要直接 `cp mauto.db`

当前本地服务正在运行（有进程持有 `data/mauto.db`），且 `mauto.db-wal` 有 2.4MB 未合并写入。此时只复制 `mauto.db` 会丢失最近事务；直接 `cp` 三个文件也可能拷到“跨事务的中间状态”。

推荐做法（在线、一致）：

```bash
# 方式一：SQLite 在线备份 API，生成一个已包含 WAL 内容的完整副本
sqlite3 /opt/mauto-platform/data/mauto.db ".backup '/backup/mauto.db'"

# 方式二：VACUUM INTO（同样得到单文件一致快照，顺便压缩；目标文件必须不存在）
sqlite3 /opt/mauto-platform/data/mauto.db \
  "VACUUM INTO '/backup/mauto.db'"

# 文件部分单独同步（文件写入是整文件覆盖，运行中同步风险较低）
rsync -a /opt/mauto-platform/data/uploads/ /backup/uploads/
rsync -a /opt/mauto-platform/data/exports/ /backup/exports/
```

如果环境里没有 `sqlite3` 命令行，可用 Python 标准库：

```bash
python3 - <<'PY'
import sqlite3
src = sqlite3.connect("/opt/mauto-platform/data/mauto.db")
dst = sqlite3.connect("/backup/mauto.db")
with dst:
    src.backup(dst)
dst.close(); src.close()
PY
```

Docker 中同理，在容器内执行 `python -c` 或 `sqlite3`（镜像若未装 sqlite3 CLI 就用 Python）：

```bash
docker compose exec mauto python - <<'PY'
import sqlite3
src = sqlite3.connect("/app/data/mauto.db")
dst = sqlite3.connect("/app/data/backup.db")
with dst:
    src.backup(dst)
PY
docker cp mauto-platform:/app/data/backup.db ./mauto-$(date +%F).db
```

### 5.3 停机备份（最稳妥）

```bash
# 裸机 / systemd
sudo systemctl stop mauto
tar czf /backup/mauto-data-$(date +%F).tar.gz -C /opt/mauto-platform data
sudo systemctl start mauto
```

```bash
# Docker
docker compose down
docker run --rm -v mauto-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/mauto-data-$(date +%F).tar.gz -C /data .
docker compose up -d
```

停机后 WAL 会在最后一个连接关闭时自动合并并删除（或保留为空），此时 `data/` 内是自洽快照。

### 5.4 恢复步骤

```bash
# 1. 停服务，确保没有进程占用数据库
sudo systemctl stop mauto

# 2. 备份当前现场（可选但强烈建议）
mv /opt/mauto-platform/data /opt/mauto-platform/data.bak.$(date +%F)

# 3. 解压备份（注意 tar 内是否带 data/ 前缀）
mkdir -p /opt/mauto-platform/data
tar xzf /backup/mauto-data-2026-12-13.tar.gz -C /opt/mauto-platform

# 4. 清掉遗留锁文件（这些只是进程锁，保留也无害，但删除更干净）
rm -f /opt/mauto-platform/data/*.lock

# 5. 修正属主与权限（服务以 mauto 用户运行时必须）
sudo chown -R mauto:mauto /opt/mauto-platform/data
chmod 700 /opt/mauto-platform/data

# 6. 启动并验证
sudo systemctl start mauto
curl -s http://127.0.0.1:8000/healthz
```

验证清单：

- `/healthz` 返回 `status: ok`、`db: ok`；
- 登录、会话列表、消息详情正常；
- 随机下载一个项目文件，确认 `stored_path` 指向的文件存在；
- `sqlite3 data/mauto.db "PRAGMA integrity_check;"` 返回 `ok`；
- 任务列表里 `next_run_at` 正常，调度器日志没有重复初始化报错。

### 5.5 迁移到另一台机器 / 本地到服务器

迁移 = 复制整个 `data/` + 处理绝对路径 + 处理环境配置。

#### 关键坑：`stored_path` 是绝对路径

只有两张表存磁盘路径，换目录后必须改写：

```sql
UPDATE attachment
SET stored_path = replace(stored_path,
  '/Users/mairi/AI/MAuto/mauto-platform/data',
  '/opt/mauto-platform/data');

UPDATE project_file
SET stored_path = replace(stored_path,
  '/Users/mairi/AI/MAuto/mauto-platform/data',
  '/opt/mauto-platform/data');
```

服务器 → 本地则把新旧前缀对调。改写前先确认：

```sql
SELECT stored_path FROM attachment;
SELECT stored_path FROM project_file;
```

如果保持绝对路径一致（例如服务器同样部署在 `/opt/mauto-platform`），可以不改写。若 `ppt_document.content_json` 中引用了本地绝对图片路径，也需要一并检查替换。

#### 推荐迁移流程

```bash
# 源端：在线拿到一致数据库 + 同步文件
sqlite3 data/mauto.db ".backup '/tmp/mauto.db'"
rsync -a data/uploads/ /tmp/mauto-data/uploads/
rsync -a data/exports/ /tmp/mauto-data/exports/   # 可选，体积大
cp /tmp/mauto.db /tmp/mauto-data/

# 目标端：放到目标绝对路径
sudo mkdir -p /opt/mauto-platform/data
sudo rsync -a /tmp/mauto-data/ /opt/mauto-platform/data/
sudo chown -R mauto:mauto /opt/mauto-platform/data

# 目标端：改写路径（如目标路径与源端不同）
sqlite3 /opt/mauto-platform/data/mauto.db < path-fix.sql
```

#### 版本兼容

- 新版本启动时 `init_db()` 会自动补列；**旧版本不认识新列，但 SQLite 允许忽略**，一般可回退旧代码。
- 反向（旧库 → 新代码）只需正常启动一次即可完成补列，无需手工执行 SQL。
- 由于没有迁移版本表，**不能自动删列/改类型**；如果未来出现破坏性结构变更，需要人工写迁移脚本并先备份。

### 5.6 常见坑清单

| 坑 | 后果 | 规避 |
| --- | --- | --- |
| 只拷 `mauto.db`，忽略 `-wal` | 丢失最近写入（当前约 2.4MB 未合并） | 用 `.backup` / `VACUUM INTO`，或停机拷贝 |
| 运行中 `cp mauto.db*` | 可能拷到事务中间态，恢复后 `database disk image is malformed` | 停服务，或用 SQLite 备份 API |
| 迁移后未改 `stored_path` | 附件/项目文件下载 404 或 500 | 按 5.5 改写两张表 |
| 未保留 `.env` | 域名、Cookie、模型 Key 丢失，服务行为变化 | 单独备份或记录环境变量 |
| 目录属主错误 | 启动时报 `attempt to write a readonly database` | `chown -R` 给运行用户，目录 700 |
| 遗留 `*.lock` | 通常无害（flock 随进程释放），但可能让新进程误判 | 恢复时删除 `data/*.lock` |
| 多 worker 同时启动 | 种子/资讯重复执行 | 代码已用文件锁串行；不要删除锁机制或改成 NFS 共享目录（flock 在 NFS 上不可靠） |
| 恢复旧库后旧令牌仍有效 | 已登出的设备重新获得访问权 | 恢复后 `DELETE FROM token;` 强制重登 |
| 只备份数据库、不备份 `uploads/` | 附件和知识库文件全部失效 | 整个 `data/` 一起备份 |
| `exports/` 无限增长 | 磁盘占用上升 | 定期按时间清理历史导出件 |
| `news` 不断增长 | 库体积变大（当前 3744 条、整库约 15MB） | 单次同步上限 240 条、保留 45 天；如需瘦身可先备份再删旧资讯，但会留下 `news_state` 孤儿 |
| Docker 用 bind mount 覆盖 `/app/data` | 首次启动目录为空导致重新抓取/种子 | 保持命名卷或确保挂载目录可写 |
| 把 `data/` 提交进 Git | 泄露用户数据、仓库膨胀 | `.gitignore` 已排除，勿手工 `git add -f` |

### 5.7 建议的备份策略

- 频率：每日一次在线 `.backup` + 每周一次完整 `data/` 打包。
- 保留：至少 7 个日备份、4 个周备份；`news` 可视为可重建数据，但收藏/已读状态不可重建，仍建议整库保留。
- 异地：备份文件与服务器分离存放，并定期做一次“恢复到临时目录 + `integrity_check` + 启动健康检查”的演练。
- 监控：关注 `data/mauto.db-wal` 体积，异常膨胀通常意味着长事务或频繁写入未 checkpoint。

---

## 6. 快速自查命令

```bash
# 表清单与行数
sqlite3 data/mauto.db ".tables"
sqlite3 data/mauto.db "SELECT name FROM sqlite_master WHERE type='table' ORDER BY name;"

# 某张表的完整结构（含迁移新增列）
sqlite3 data/mauto.db ".schema task"

# 外键与索引（会看到外键为空）
sqlite3 data/mauto.db "PRAGMA foreign_key_list(message);"
sqlite3 data/mauto.db "SELECT name, sql FROM sqlite_master WHERE type='index';"

# 完整性检查
sqlite3 data/mauto.db "PRAGMA quick_check;"

# WAL 状态与手动合并（仅在确认没有其他写入进程时执行）
sqlite3 data/mauto.db "PRAGMA wal_checkpoint(TRUNCATE);"

# 谁在占用数据库（macOS/Linux）
lsof data/mauto.db
```

以上结构均以 `src/mauto/schema.sql` 为准；若代码后续新增迁移列，以 `init_db()` 中的 `additions` 字典和实际 `PRAGMA table_info(<表>)` 输出为准。
