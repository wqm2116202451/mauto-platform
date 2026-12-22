# MAuto 智能助手平台 · HTTP 接口清单

> 依据：`src/mauto/app.py` 中 `app.include_router(...)` 的实际注册结果（FastAPI 0.163.1），逐个核对 `src/mauto/api/*.py` 的路由装饰器与函数签名，并已用 `app.openapi()` 导出路由表交叉验证。
>
> 统计：业务接口 **96** 个（全部挂在 `/api/v1` 前缀下）+ 非业务路由（健康检查、静态资源、SPA 回退、OpenAPI 文档）。

## 统一约定

| 项目 | 说明 |
| --- | --- |
| 前缀 | 除特别标注外，路径均以 `/api/v1` 开头 |
| 成功响应 | `{"code": 0, "message": "ok", "data": ...}`（`deps.ok`） |
| 失败响应 | `{"code": <int>, "message": "...", "data": null}`，HTTP 状态为 400/401/403/404/422/500 |
| 认证 | `Authorization: Bearer <token>` 或 Cookie `mauto_token`（`deps.current_user`），令牌有效期 30 天 |
| 分页 | 统一返回 `{"list": [...], "page": n, "page_size": n, "total": n}`（`deps.paginate`） |
| 缓存头 | `/api/*`、`/healthz`、`/readyz` → `no-store`；`/static/*` → 生产环境长缓存 immutable；其余（含 SPA 回退）→ `no-cache` |

---

## 1. 认证与账号

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/v1/auth/register` | 注册并自动登录 | 否（公开） | `email`（须含 `@` 且长度 ≥5）、`password`（≥6 位）、`nickname`（可选，默认取邮箱前缀，截断 32 字） | `token`、`user`（public_user）；同时下发 `mauto_token` Cookie，并写入一条欢迎通知 |
| POST | `/api/v1/auth/login` | 邮箱密码登录 | 否（公开） | `email`、`password` | `token`、`user`；下发 `mauto_token` Cookie；账号非 active 返回 403 |
| POST | `/api/v1/auth/logout` | 退出登录 | 是 | 无业务参数（签名里残留一个 `authorization` 查询参数，见「核对结论」） | 清除 Cookie，`{"logged_out": true}` |
| GET | `/api/v1/auth/me` | 当前用户信息 + 统计 | 是 | 无 | public_user + `stats`：conversations/tasks/projects/ppts/unread |
| PATCH | `/api/v1/users/me` | 修改个人资料 | 是 | `nickname`（1~32 字，非空）、`avatar`、`prefs`（与已有偏好浅合并） | 更新后的 public_user |
| POST | `/api/v1/users/me/password` | 修改密码 | 是 | `old_password`（须匹配）、`new_password`（≥6 位） | `{"updated": true}`；重新生成 salt |

## 2. 系统与元数据

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/health` | 服务健康（业务侧） | 否（公开） | 无 | `status/service/version/llm`（`remote` 或 `builtin-demo-engine`） |
| GET | `/api/v1/meta/config` | 前端初始化配置 | 否（公开） | 无 | 模型列表、env、base_url、推荐问题、资讯行业、任务模板、插件/PPT 分类与风格、版本号、可埋点事件名 |

## 3. 数据管理

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/data/export` | 导出本人全部数据 | 是 | 无 | `user`、`conversations`、`messages`、`tasks`、`projects`、`exported_at` |
| POST | `/api/v1/data/clear-conversations` | 清空本人全部会话 | 是 | 无 | 先删消息再删会话，返回 `{"deleted": n}` |

## 4. 会话与消息

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/conversations` | 会话列表 | 是 | `page`(≥1)、`page_size`(1~100)、`q`（标题或消息内容模糊匹配）、`archived`(0/1)、`recent_only`(1 时固定取 15 条且忽略分页) | 分页列表 + `groups`（今天/昨天/近 7 天/更早，>10 条时返回） |
| POST | `/api/v1/conversations` | 新建会话 | 是 | `title`、`project_id`、`model`（默认 `MAuto-Air`） | 会话对象 |
| GET | `/api/v1/conversations/{conv_id}` | 会话详情 | 是（仅本人） | 路径参数 `conv_id` | 会话字段 + `messages` + `project`（id/name） |
| PATCH | `/api/v1/conversations/{conv_id}` | 改名/置顶/归档 | 是（仅本人） | `title`（去空白后非空，截断 60 字）、`is_pinned`、`is_archived` | 更新后的会话 |
| DELETE | `/api/v1/conversations/{conv_id}` | 删除会话 | 是（仅本人） | 无 | 级联删除消息，`{"deleted": true}` |
| POST | `/api/v1/messages/{msg_id}/feedback` | 消息点赞/点踩 | 是（消息所属会话须为本人） | `feedback`（int，默认 0） | `{"feedback": n}` |
| POST | `/api/v1/chat/stop` | 停止当前会话的生成 | 是（仅本人） | `conversation_id` | 置停止标志，`{"stopped": true}` |
| POST | `/api/v1/chat/completions` | **SSE 流式对话** | 是 | `conversation_id`（可选，缺省则新建）、`content`、`model`、`web_search`、`deep_think`、`plugin_ids`（最多取 3 个，且须为本人已启用插件）、`attachments`、`regenerate`、`message_id`、`edit_message_id`、`project_id` | `text/event-stream`，事件：`meta`→`plugin`→`progress`→`reasoning`→`delta`→`citation`→`done`，异常时 `error`；内容为空且非重生成/编辑时返回 400 |
| GET | `/api/v1/conversations/{conv_id}/export` | 导出会话 | 是（仅本人） | Query `format`：`md`（默认）/`docx` | 文件流（`text/markdown` 或 docx MIME） |

## 5. 文件（对话附件）

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| POST | `/api/v1/files` | 上传对话附件 | 是 | multipart `file`；扩展名白名单 `pdf/docx/xlsx/pptx/txt/md/png/jpg/jpeg`；单文件 ≤50MB | 附件 id、文件名、大小、`parse_status`、正文摘要前 400 字 |
| GET | `/api/v1/files/{fid}` | 下载对话附件 | 是（仅上传者） | 路径参数 `fid` | 原始文件流 |

## 6. 任务（自动化任务）

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/task-templates` | 任务模板 | 是 | 无 | `scheduler.TASK_TEMPLATES` |
| GET | `/api/v1/tasks` | 任务列表 | 是 | `status`（enabled/paused）、`page`、`page_size`(1~100) | 分页列表 + `enabled_count`、`max_enabled`(=20) |
| POST | `/api/v1/tasks` | 创建任务 | 是（每人最多 20 个启用中任务） | `name`(1~30)、`prompt`(≤2000)、`freq_type`(daily/workdays/weekly/monthly)、`freq_value`（weekly 必填；monthly 须 1~28）、`run_time`(HH:MM)、`timezone`、`notify_types`（至少含 inbox/email/wechat 之一）、`output_format` | 任务对象（含 `next_run_at`）；同 名+频率+时间 判重 |
| PATCH | `/api/v1/tasks/{task_id}` | 修改/启停任务 | 是（仅本人） | 上述字段 + `status`(enabled/paused)；启用名额上限 20；改频率/时间重算 `next_run_at` | 更新后的任务 |
| DELETE | `/api/v1/tasks/{task_id}` | 删除任务 | 是（仅本人） | 无 | 级联删除执行记录，`{"deleted": true}` |
| POST | `/api/v1/tasks/{task_id}/run` | 手动立即执行 | 是（仅本人） | 无 | 执行结果（`status` 等） |
| GET | `/api/v1/tasks/{task_id}/runs` | 执行历史 | 是（仅本人） | `page`、`page_size`(1~50) | 分页：run_at/status/duration_ms/result_content/summary/conversation_id/message_id/error_msg/attempt |

## 7. 资讯

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/news/categories` | 行业分类 + 数量 | 是 | 无 | `items`（含全部/各行业及 count）、`subscriptions` |
| GET | `/api/v1/news` | 资讯列表 | 是 | `industry`(默认 all)、`sort`(recommend/latest/hot)、`page`、`page_size`(1~50)、`q`、`time_range`(today/3d/7d/30d)、`source`、`only_unread`(0/1) | 分页列表 + `sources`（来源列表）+ `sync`（抓取状态）；recommend 按行业交错 |
| POST | `/api/v1/news/refresh` | 手动抓取真实 RSS | 是 | 无 | `newssource.sync(force=True)` 的同步结果 |
| GET | `/api/v1/news/status` | 抓取状态 | 是 | 无 | `newssource.status()` |
| GET | `/api/v1/news/{news_id}` | 资讯详情 | 是 | 路径参数 `news_id` | 详情 + `ai` 要点 + `related`（同行业 5 条）；正文过短时抓原网页补全；**副作用**：read_count+1、标记已读 |
| POST | `/api/v1/news/{news_id}/favorite` | 收藏/取消收藏 | 是 | 无 | `{"is_favorite": bool}`（切换语义） |
| GET | `/api/v1/news/favorites/mine` | 我的收藏 | 是 | `page`、`page_size`(1~50) | 分页列表 |
| POST | `/api/v1/news/{news_id}/read` | 标记已读/未读 | 是 | `is_read`（默认 true） | `{"is_read": bool}` |
| GET | `/api/v1/news-subscriptions` | 我的订阅 | 是 | 无 | 订阅记录数组 |
| POST | `/api/v1/news-subscriptions` | 新增订阅 | 是 | `type`(industry/keyword)、`target_id`（industry 必填）、`keyword`（keyword 必填）；同条件去重直接返回已有记录 | 订阅记录 |
| DELETE | `/api/v1/news-subscriptions/{sub_id}` | 删除订阅 | 是（仅本人） | 路径参数 `sub_id` | `{"deleted": true}` |

## 8. 插件

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/plugin-categories` | 插件分类 | 否（公开） | 无 | 分类字符串数组 |
| GET | `/api/v1/plugins` | 插件市场 | 是 | `q`、`category`(默认 全部)、`sort`(hot/rating/new)、`page`、`page_size`(1~60)、`scope`(all/mine) | 分页列表（含 installed/installed_status/is_default/authorized/is_mine）+ `installed_count` |
| GET | `/api/v1/plugins/mine` | 我的插件 | 是 | 无 | `installed`（已安装）、`created`（自建） |
| GET | `/api/v1/plugin-calls` | 调用记录 | 是 | `page`、`page_size`(1~50) | 分页调用日志（关联插件名/图标） |
| GET | `/api/v1/plugins/{plugin_id}` | 插件详情 | 是；未上架插件仅作者可看（否则 403） | 路径参数 | 详情 + 本人最近 5 条调用记录 |
| POST | `/api/v1/plugins/{plugin_id}/install` | 安装插件 | 是；须已上架或本人自建 | 无 | `{"installed": true, "need_authorize": bool}`（有权限声明时需授权） |
| DELETE | `/api/v1/plugins/{plugin_id}/install` | 卸载插件 | 是 | 无 | `{"installed": false}`，安装数 -1 |
| PATCH | `/api/v1/plugins/{plugin_id}/install` | 安装态设置 | 是（须已安装，否则 400） | `status`(enabled/disabled)、`is_default`（置默认时先清空其他默认）、`authorized` | `status/is_default/authorized` |
| POST | `/api/v1/plugins` | 创建自建插件 | 是 | `name`（必填，≤20 字）、`icon`、`description`、`detail`、`category`、`auth_type`、`api_url`、`params`、`examples`、`permissions` | 新建插件（状态 draft） |
| PATCH | `/api/v1/plugins/{plugin_id}` | 编辑自建插件 | 是（仅作者，否则 404） | 同创建字段；若原状态为 rejected 则回到 draft | 更新后的插件 |
| POST | `/api/v1/plugins/{plugin_id}/debug` | 在线调试 | 是 | `params`（按插件参数定义校验必填项） | `output`、`duration_ms`、`status`、`endpoint`；写入 plugin_call |
| POST | `/api/v1/plugins/{plugin_id}/publish` | 提交审核 | 是（仅作者） | 无；`description` 为空时拒绝 | `{"status": "pending"}` |
| POST | `/api/v1/plugins/{plugin_id}/review` | 审核动作（演示用） | 是（**未校验管理员身份**） | `action`(approve/其他=驳回)、`reason`（驳回原因） | 最新 `status`，并给作者发通知 |

## 9. PPT

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/ppt/templates` | 模板列表 | 否（公开） | `category`、`style`、`q`、`page`、`page_size`(1~60) | 分页模板 + `categories`、`styles`；每项含 design_key/layout_desc/thumb/strip/page_types |
| GET | `/api/v1/ppt/templates/{tpl_id}/preview` | 模板版式预览图 | 否（公开） | Query `page`（cover/bullets/metrics/chart 等）、`width`(240~2000，默认 640) | PNG，`Cache-Control: public, max-age=600` |
| GET | `/api/v1/ppt/templates/{tpl_id}` | 模板详情 | 否（公开） | 路径参数 | 模板 + 各版式 previews + 8 页示例；**副作用**：use_count+1 |
| GET | `/api/v1/ppt/quota` | 本月生成配额 | 是 | 无 | `used/limit(=20)/remaining` |
| POST | `/api/v1/ppt/preview` | 当前编辑内容实时渲染单页 | 是 | `slides`（非空且 ≤60 页）、`template_id`、`ratio`、`index`、`width`、`accent` | PNG，`Cache-Control: no-store` |
| POST | `/api/v1/ppt/outline` | 生成大纲 | 是 | `topic`（必填）、`pages`(5~30)、`template_id`、`source_text` | `topic/pages/slides` |
| POST | `/api/v1/ppt/generate` | 提交异步生成任务 | 是；受每月 20 次配额限制 | `topic`（必填）、`pages`(5~30)、`template_id`（须存在）、`outline`、`ratio` | `{"job_id", "status": "running"}` |
| GET | `/api/v1/ppt/jobs/{job_id}` | 查询生成进度 | 是（仅本人） | 路径参数 | `job_id/status/progress/message/doc_id` |
| GET | `/api/v1/ppt/documents` | 我的演示文稿 | 是 | `page`、`page_size`(1~50)、`q` | 分页（不含 slides）+ `quota` |
| POST | `/api/v1/ppt/documents` | 新建空白文稿 | 是 | `title`(默认 未命名演示文稿)、`ratio`(16:9)、`template_id` | 文稿（含 3 页默认 slides） |
| GET | `/api/v1/ppt/documents/{doc_id}` | 文稿详情 | 是（仅本人） | 路径参数 | 文稿 + `slides` + `template` |
| PATCH | `/api/v1/ppt/documents/{doc_id}` | 保存编辑 | 是（仅本人） | `title`（截断 60 字）、`slides`（至少 1 页，version+1 并保留最近 10 个版本）、`cover_color`、`template_id`（同步 style/ratio） | 更新后的文稿 |
| POST | `/api/v1/ppt/documents/{doc_id}/duplicate` | 复制文稿 | 是（仅本人） | 无 | 新文稿（标题加「副本」） |
| DELETE | `/api/v1/ppt/documents/{doc_id}` | 删除文稿 | 是（仅本人） | 无 | 级联删除版本，`{"deleted": true}` |
| GET | `/api/v1/ppt/documents/{doc_id}/versions` | 版本列表 | 是（仅本人） | 路径参数 | 最近 10 个版本（id/version/created_at） |
| POST | `/api/v1/ppt/documents/{doc_id}/rollback/{version_id}` | 回滚到指定版本 | 是（仅本人） | 路径参数 | 回滚后的文稿（version+1） |
| GET | `/api/v1/ppt/documents/{doc_id}/export` | 导出文稿 | 是（仅本人） | Query `format`：`pptx`(默认)/`pdf`/`png`，其他返回 400 | 文件流（对应 MIME） |

## 10. 项目空间

> 权限模型：`owner` / `editor` / `viewer`。读接口要求项目成员，写接口要求非 viewer，成员管理与删除/恢复仅 owner。

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/projects` | 项目列表 | 是（本人拥有或作为成员） | `archived`(0/1)、`q`、`sort`(recent/created)、`page`、`page_size`(1~60) | 分页项目（含 files/conversations 计数、owner、members、role） |
| POST | `/api/v1/projects` | 创建项目 | 是 | `name`(1~50)、`description`(≤200)、`icon`、`color`、`visibility`(private/team)、`instructions` | 项目对象（自动写入 owner 成员） |
| GET | `/api/v1/projects/trash` | 回收站 | 是（仅 owner） | 无 | 已删除项目数组，含 `days_left`(=30) |
| GET | `/api/v1/projects/{project_id}` | 项目详情 | 是（项目成员） | 路径参数 | 项目 + `files` + `folders` + `conversations` |
| PATCH | `/api/v1/projects/{project_id}` | 修改项目 | 是（非 viewer） | `name`(1~50)、`description`(≤200)、`icon`、`color`、`visibility`、`instructions`、`is_archived` | 更新后的项目 |
| DELETE | `/api/v1/projects/{project_id}` | 删除项目（软删） | 是（**仅 owner**） | Query `confirm_name` 必须与项目名完全一致 | `{"deleted": true, "restore_days": 30}` |
| POST | `/api/v1/projects/{project_id}/restore` | 从回收站恢复 | 是（仅 owner） | 无 | `{"restored": true}` |
| GET | `/api/v1/projects/{project_id}/files` | 项目文件列表 | 是（项目成员） | Query `folder`（可选筛选） | 文件数组 |
| POST | `/api/v1/projects/{project_id}/files` | 上传项目文件 | 是（非 viewer）；单项目 ≤500 个，单文件 ≤100MB，扩展名白名单同对话附件 | multipart `file` + Form `folder`（默认「根目录」） | 文件对象（含解析状态、字数、摘要） |
| PATCH | `/api/v1/projects/{project_id}/files/{file_id}` | 重命名/移动文件 | 是（非 viewer） | `file_name`（只取 basename）、`folder` | 更新后的文件 |
| POST | `/api/v1/projects/{project_id}/files/{file_id}/reparse` | 重新解析文件 | 是（非 viewer） | 无 | 更新后的文件 |
| DELETE | `/api/v1/projects/{project_id}/files/{file_id}` | 删除文件 | 是（非 viewer） | 无 | `{"deleted": true}` |
| GET | `/api/v1/project-files/{file_id}` | 下载项目文件 | 是（须为所属项目成员，否则 403） | 路径参数 | 原始文件流 |
| GET | `/api/v1/projects/{project_id}/members` | 成员列表 | 是（项目成员） | 无 | 成员数组（含 user 信息与 role） |
| POST | `/api/v1/projects/{project_id}/members` | 邀请成员 | 是（**仅 owner**） | `email`（须已注册）、`role`(editor/viewer)；已在项目中则更新角色 | `{"added": true, "user": {...}}` |
| PATCH | `/api/v1/projects/{project_id}/members/{member_id}` | 修改成员角色 | 是（**仅 owner**） | `role`；owner 记录不可修改 | `{"updated": true}` |
| DELETE | `/api/v1/projects/{project_id}/members/{member_id}` | 移除成员 | 是（**仅 owner**） | 无；owner 不可移除 | `{"removed": true}` |
| GET | `/api/v1/projects/{project_id}/conversations` | 项目内会话 | 是（项目成员） | 无 | 会话数组 |
| POST | `/api/v1/projects/{project_id}/conversations` | 在项目内新建会话 | 是（非 viewer） | 无 | 会话对象（标题为「项目名 · 新会话」） |

## 11. 全局搜索 / 通知 / 设置 / 埋点

| 方法 | 路径 | 用途 | 登录/权限 | 关键参数 / Body | 返回要点 |
| --- | --- | --- | --- | --- | --- |
| GET | `/api/v1/search` | 全局搜索 | 是 | `q`；空关键字直接返回空结果 | `q`、`groups`（会话/任务/资讯/插件/PPT/项目，各最多 5~8 条，带前端 route）、`total` |
| GET | `/api/v1/notifications` | 通知列表 | 是 | `page`(≥1)、`page_size`(1~50)、`unread_only`(0/1) | 分页列表 + `unread` 总数 |
| GET | `/api/v1/notifications/unread-count` | 未读数 | 是 | 无 | `{"unread": n}` |
| POST | `/api/v1/notifications/read-all` | 全部已读 | 是 | 无 | `{"unread": 0}` |
| POST | `/api/v1/notifications/{notif_id}/read` | 单条已读/未读 | 是（仅本人） | `is_read`（默认 true） | `{"ok": true}` |
| GET | `/api/v1/settings` | 读取偏好设置 | 是 | 无 | `prefs` + `user` |
| PATCH | `/api/v1/settings` | 更新偏好设置 | 是 | 任意 dict，仅白名单生效：`model`、`web_search`、`deep_think`、`theme`、`language`、`sidebar_collapsed` | `{"prefs": {...}}` |
| POST | `/api/v1/events` | 前端埋点 | 是 | `event`（截断 40 字，空则忽略）、`payload` | `{"tracked": true}` |

---

## 12. 非业务路由

| 方法 | 路径 | 用途 | 说明 |
| --- | --- | --- | --- |
| GET | `/healthz` | 容器/负载均衡健康检查 | 不在 OpenAPI schema 中；检查进程存活 + `SELECT 1`，正常 200、数据库异常 503；返回 `status/service/version/env/base_url/db/time` |
| GET | `/api/docs` | Swagger UI | `docs_url="/api/docs"`，无登录保护 |
| GET | `/openapi.json` | OpenAPI 描述 | FastAPI 默认地址，无登录保护 |
| GET | `/docs/oauth2-redirect` | Swagger OAuth 回调页 | FastAPI 内置，无登录保护 |
| GET | `/` | 首页 | 返回 `static/index.html` |
| GET | `/favicon.svg` | 站点图标 | 返回 `static/favicon.svg` |
| GET | `/static/*` | 静态资源 | `StaticFiles` 挂载 `static/` 目录；生产环境长缓存 immutable，开发环境 no-cache |
| GET | `/{full_path:path}` | SPA 回退 | 若 `static/` 下存在同名文件则返回该文件，否则返回 `index.html`；注册在所有 API 路由之后 |

---

## 13. 核对结论与问题标注

### 13.1 路径重复 / 方法不一致
- **未发现**「同方法 + 同路径」的重复注册（已按模块逐一展开 router 校验，96 条业务路由唯一）。
- **未发现**前端调用方法与后端注册方法不一致（已把 `static/js/api.js` 及各 view 的 `api()/download()` 调用与路由表逐条比对）。
- 存在多个「同路径不同方法」的正常组合，不属冲突：
  - `/conversations/{conv_id}`：GET / PATCH / DELETE
  - `/plugins/{plugin_id}`：GET / PATCH
  - `/plugins/{plugin_id}/install`：POST / PATCH / DELETE
  - `/ppt/documents/{doc_id}`：GET / PATCH / DELETE
  - `/projects/{project_id}`：GET / PATCH / DELETE
  - `/projects/{project_id}/files`：GET / POST
  - `/projects/{project_id}/files/{file_id}`：PATCH / DELETE
  - `/projects/{project_id}/members`：GET / POST
  - `/projects/{project_id}/members/{member_id}`：PATCH / DELETE
  - `/projects/{project_id}/conversations`：GET / POST
  - `/tasks/{task_id}`：PATCH / DELETE
  - `/settings`：GET / PATCH
  - `/news-subscriptions`：GET / POST

### 13.2 前端从未调用的路由（后端已实现但无使用方，建议确认是否保留）
| 方法 | 路径 | 备注 |
| --- | --- | --- |
| GET | `/api/v1/health` | 与 `/healthz` 语义重叠，前端与探针均未使用 |
| POST | `/api/v1/auth/logout` | 前端「退出登录」只清本地 token，不调用该接口，Cookie 不会被服务端清除 |
| GET | `/api/v1/files/{fid}` | 对话附件无下载入口 |
| GET | `/api/v1/settings` | 前端通过 `/auth/me` 取 prefs |
| GET | `/api/v1/news/status` | 列表接口的 `sync` 字段已覆盖 |
| POST | `/api/v1/news/{news_id}/read` | 详情接口会自动标记已读，前端不单独调用 |
| GET | `/api/v1/news-subscriptions` | 订阅列表由 `/news/categories` 的 `subscriptions` 返回 |
| DELETE | `/api/v1/news-subscriptions/{sub_id}` | 前端无取消订阅入口 |
| POST | `/api/v1/notifications/{notif_id}/read` | 前端只用「全部已读」 |
| GET | `/api/v1/plugins/{plugin_id}` | 详情页使用列表数据渲染，未单独拉详情 |
| GET | `/api/v1/projects/{project_id}/files` | 文件列表由项目详情接口一并返回 |
| GET | `/api/v1/projects/{project_id}/members` | 成员列表由项目详情接口一并返回 |
| GET | `/api/v1/projects/{project_id}/conversations` | 会话由项目详情接口一并返回 |

### 13.3 其他需要注意的问题
1. **未匹配的 `/api/v1/*` 会落到 SPA 回退**：`GET /{full_path:path}` 注册在全部 API 路由之后，访问不存在的 API 路径会返回 `index.html`（HTTP 200、`text/html`），而不是 404 JSON。排查接口拼写错误时容易被误判为成功。
2. **`POST /api/v1/auth/logout` 有残留参数**：函数签名 `authorization: str = ""` 未使用 `Header(...)` 声明，FastAPI 会把它当作 **query 参数** `authorization` 暴露在文档里，且不参与鉴权（真正鉴权靠 `Depends(current_user)`）。
3. **公开（免登录）接口范围**：`/api/v1/health`、`/api/v1/meta/config`、`/api/v1/auth/register`、`/api/v1/auth/login`、`/api/v1/plugin-categories`、`/api/v1/ppt/templates`、`/api/v1/ppt/templates/{tpl_id}`、`/api/v1/ppt/templates/{tpl_id}/preview`。其中 PPT 模板详情与预览会公开暴露模板库并累加 `use_count`。
4. **GET 带副作用**：`GET /api/v1/news/{news_id}` 会自增阅读数并写已读状态；`GET /api/v1/ppt/templates/{tpl_id}` 会自增模板使用量。若加 CDN/缓存需注意。
5. **`POST /api/v1/plugins/{plugin_id}/review` 未做管理员校验**：任意登录用户都能审核通过任意插件（代码注释已标注为演示实现）。
6. **`GET /api/v1/conversations` 的 `recent_only=1`** 会强制 `limit=15, offset=0`，此时返回的 `page/page_size/total` 与实际条目不严格对应。
7. **路径顺序安全**：`/news/refresh`、`/news/status`、`/news/categories` 均注册在 `/news/{news_id}` 之前；`/plugins/mine` 在 `/plugins/{plugin_id}` 之前；`/projects/trash` 在 `/projects/{project_id}` 之前。当前无静态段被动态段吞掉的问题，后续新增静态子路径时仍需保持注册顺序。
8. **文件类型白名单**：对话附件 ≤50MB / 扩展名 `pdf,docx,xlsx,pptx,txt,md,png,jpg,jpeg`；项目文件 ≤100MB / 单项目 ≤500 个，白名单相同。
