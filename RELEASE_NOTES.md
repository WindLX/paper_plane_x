# Paper Plane X 发布说明 / Release notes

## 0.3.1 — Zotero 11

### 中文

- 将插件兼容上限提高至 Zotero 11，保留原有最低版本。修复右键菜单显示后点击无响应的问题，涉及上传、刷新、关联项目、重新处理、解除项目关联，以及取消分类与项目的关联。
- 从 0.3.0 升级时，只需更新 Zotero 插件。后端、控制台和 CLI 可继续使用 0.3.0。

### English

- Extend plugin compatibility to Zotero 11 without raising the minimum version. Fix unresponsive context menu commands for uploading, refreshing, linking, reprocessing, and unlinking papers, as well as unlinking a collection from its projects.
- If you use PPX 0.3.0, update only the Zotero plugin. The backend, console, and CLI can stay on 0.3.0.

## 0.3.0 — Incremental WebDAV backups

### 中文

- 在控制台的「设置 → WebDAV 备份」中配置 HTTPS 目录并启动备份。上传时可查看实时进度或取消。后续备份复用未变更的论文和项目归档。
- 恢复时需要轻量快照及其引用的远端归档。请妥善保护含服务凭据的备份，停服后使用后端提供的 `ppx-backup` 恢复到空目录或新目录。详见[备份与恢复](docs/webdav-backup-design.md)。
- **升级时请同步更新后端、控制台和 CLI。** 独立 PDF 解析接口改为 `/api/v1/parse/tasks`，CLI 移除 `--submission-id`。任务结果仅在后端内存中保留 30 分钟，请及时用 `ppx pdf wait` 取回，重启后端前先保存结果。

### English

- Configure an HTTPS destination under **Settings → WebDAV Backup**. Track progress or cancel an upload from the console. Subsequent backups reuse unchanged paper and project archives.
- Restore requires both the snapshot and the remote archives it references. Protect backups containing service credentials. Stop the backend and use its `ppx-backup` command to restore into an empty or new directory. See [backup and recovery](docs/webdav-backup-design.md).
- **Upgrade the backend, console, and CLI together.** Standalone PDF parsing moves to `/api/v1/parse/tasks`, and the CLI drops `--submission-id`. Completed results stay in backend memory for 30 minutes. Retrieve them with `ppx pdf wait` before they expire or the backend restarts.

## 0.2.4 — Resumable PDF parsing

### 中文

- 独立 PDF 解析改为后台任务。CLI 支持 `ppx pdf parse --no-wait` 仅提交，超时或断线后用 `ppx pdf wait --task-id <id> --save-dir <dir>` 续等，无需重传。成功输出的 JSON 字段不变。
- 本地和云端解析统一使用 MinerU Tasks API；控制台的云端设置改为自动 OCR、原生 PDF 文本、强制 OCR 三种模式。
- 修复 Docker 挂载 `/app/data` 后遮住内置 Web 控制台的问题。

**升级：** 后端、CLI 和控制台请一同升级。已有 `app_settings.toml` 的部署先停服并[迁移设置](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_cloud_api.md)再启动（发布镜像已包含迁移脚本）。本地 MinerU 须使用支持 Tasks API 的服务（如 4.3.0）；直接调用旧 PDF 解析端点的客户端须切换到[任务端点](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_v4.md)。

### English

- Standalone PDF parsing now runs in the background. Submit with `ppx pdf parse --no-wait` or resume after a timeout or disconnect with `ppx pdf wait --task-id <id> --save-dir <dir>`. The success JSON fields are unchanged.
- Local and cloud parsing now use the MinerU Tasks API. The console offers automatic OCR, native PDF text, and forced OCR for Cloud MinerU.
- Fix the Docker data mount hiding the bundled Web console.

**Upgrade:** Update the backend, CLI, and console together. If you have an existing `app_settings.toml`, stop the backend and [migrate your settings](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_cloud_api.md) before restarting. The release image includes the migration script. Local deployments need a MinerU service that supports the Tasks API (such as 4.3.0), and direct callers of the legacy PDF endpoint must switch to the [task endpoints](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_v4.md).

## 0.2.3 — Project navigation and Zotero linking

### 中文

- 项目概览将热门标签和年份分布前置，紧随数量统计卡片；桌面并排显示，窄屏纵向排列。
- 项目名称右侧恢复项目 ID 的一键复制入口，切换标签页仍可使用。空间充足时显示完整 ID，名称与 ID 合计宽度不足时优先省略 ID，悬停查看和复制始终使用完整值，不额外增加顶部行高。
- Zotero 侧边栏关联项目复用条目区的项目选择弹窗，可按名称、描述或 ID 搜索；保留折叠的手动项目 ID 输入入口。
- 修复 Zotero 手动输入项目 ID 时侧边栏重绘导致折叠、失焦和光标位置丢失的问题。取消选择不修改关联；避免重复启动绑定，侧边栏失效或插件卸载后停止派发绑定请求。
- Backend、CLI、Frontend、Zotero 统一更新至 0.2.3。Backend 和 CLI 本次仅同步发布版本。

### English

- Move tags and year statistics immediately after the count cards in the project overview. Display the two sections side by side on desktop and vertically on narrow screens.
- Restore a one-click project ID beside the project name across all tabs. Show the full ID whenever space permits and truncate it first when the combined name and ID do not fit. Hover and copy retain the full value without adding a header row.
- Reuse the item-list project picker in the Zotero sidebar, with search by name, description, or ID. Keep manual project ID entry in a collapsible section.
- Preserve the manual entry section, input focus, and cursor selection during sidebar redraws. Cancellation leaves associations unchanged; prevent duplicate linking and stop dispatching when the sidebar becomes inactive or the plugin unloads.
- Coordinate Backend, CLI, Frontend, and Zotero at 0.2.3. Backend and CLI only receive version updates.

See [project page design](paper_plane_x_frontend/design-system/pages/projects.md) and [Zotero usage](paper_plane_x_zotero/README.md).

## 0.2.2 — Project workbench

### 中文

- 项目默认进入概览，固定提供概览、文献、文件、活动导航和可分享的深链接。概览展示当前处理状态、需要关注的论文、显式生成的研究摘要、最近记录、热门标签和年份统计；卡片与跳转提示统一样式。
- 项目活动持久保存，支持类别、结果、日期、关键词筛选与分页。任务完成后更新同一条活动；解除项目关联或删除任务记录后保留历史。活动页复用共享表格，类别和结果带图标，日期支持月份与年份跳转，每页可选择 10/20/50/100 条。
- 项目文件支持 PNG、JPEG、WebP、GIF 和静态自包含 SVG；校验实际内容，保留原字节下载。Markdown 按文件目录解析项目内配图，DOCX/PDF/HTML 转换包含图片；缺失、越界或外链资源明确阻止转换。
- ZIP 导出改为可恢复查看的后台作业，提供真实文件计数、下载进度、取消和再次下载。成品保留 24 小时；后端重启不自动续跑未完成作业。原同步 API 保留。
- 文件树默认展开，宽度可拖拽、键盘调整和双击复位；合并面包屑与操作栏，移除重复标题和无用侧栏按钮。修复菜单事件、PDF 获取焦点打断拖拽和窄屏空状态不可见的问题。
- Agent 配置使用单次总 Token 预算，默认 240000，后端自动计算输入及剩余输出空间；不再要求用户配置旧 `max_tokens` 或 tokenizer model。调整预算表单对齐。
- 逐记录与逐流式 chunk 日志使用 VERBOSE；高频读取和 MinerU 轮询使用 DEBUG，关键业务结果与异常保留可见等级。
- CLI 保持现有命令，上传支持图片原字节；更新按需读取的高级 Skill 参考和操作说明。
- Backend、CLI、Frontend、Zotero 统一更新至 0.2.2。Zotero 本次仅同步发布版本。

### English

- Open projects on an overview with fixed Overview, Papers, Files, and Activity navigation and shareable deep links. Present current processing status, attention items, explicitly generated research summaries, recent records, tags, and year statistics with consistent cards and navigation cues.
- Persist project activities across paper unlinking and task-record deletion. Update one activity per processing run and filter by category, result, date, and keyword. Reuse the table shell, add category/result icons, support month/year navigation, and select 10/20/50/100 rows per page.
- Upload PNG, JPEG, WebP, GIF, and static self-contained SVG project images with content validation and original-byte downloads. Resolve local Markdown image paths and include images in DOCX/PDF/HTML exports; report missing, external, or escaping resources before conversion.
- Track background ZIP export jobs with real file counts, transfer progress, cancellation, and repeat downloads. Retain results for 24 hours, fail interrupted jobs on restart, and preserve the synchronous API.
- Expand directories by default, resize the file tree by pointer or keyboard, merge breadcrumbs and file actions, and remove duplicate headers. Fix menu events, PDF focus interrupting resize gestures, and off-screen empty states on narrow tables.
- Configure a total token budget per request, defaulting to 240000. Calculate input usage and remaining output room in the backend without requiring legacy `max_tokens` or a tokenizer-model setting. Align the budget form.
- Move per-record and per-stream-chunk diagnostics to VERBOSE and frequent reads and MinerU polling to DEBUG; retain meaningful business results and failures at visible levels.
- Preserve CLI commands, send uploaded image bytes unchanged, and update the progressively disclosed advanced Skill reference.
- Coordinate Backend, CLI, Frontend, and Zotero at 0.2.2. Zotero only receives the version update in this release.

See [workbench behavior](docs/project-workbench.md), [project files](paper_plane_x_frontend/docs/project-files.md), [activity history ADR](docs/adr/0001-project-activity-history.md), and [logging conventions](paper_plane_x_backend/docs/logging_conventions.md).

## 0.2.1 — Research workspace improvements

### 中文

- 项目文件采用文件树与单文件内容视图；超长 JSON 等文本软换行，Markdown 代码、宽表格和公式局部滚动，避免挤压右侧栏。
- 项目文本文件增加多文件上传、同名覆盖／跳过、原文件下载和明确删除入口；切换文件或离开编辑时保护未保存内容。
- 任务支持批量取消、重试与删除记录；文献库支持批量项目关联、解除关联和删除论文；项目内支持批量移除关联。跨页保留勾选，逐项报告成功、失败与跳过原因。
- 批量 checkbox 与按钮图标对齐现有 UI，操作条仅在选中后出现在通用表格标题栏，标题栏保持 52px 高度。
- 左侧导航、右侧详情和 PDF 支持拖拽与键盘调整；左右栏宽度持久保存，展开或收起 PDF 保留详情宽度。中间画布至少为 960px，空间不足时横向滚动；右栏保持在屏幕内，长 DOI 等元数据按容器宽度换行。
- 修复项目文件中的论文链接打开详情后无法阅读 PDF 的问题。
- Zotero 增加批量重新处理与解除项目关联，按论文 ID 合并重复请求；批量刷新使用分块 batch-get，单项失败隔离，关闭发起窗口或卸载插件后停止派发后续操作。
- Researcher Skill 优先呈现检索、查询规则、字段矩阵、笔记与全文资源；项目文件操作迁入按需读取的 `advanced-topics.md`。CLI 命令保持现有范围。
- Skill 安装与卸载默认使用通用目录 `~/.agents/skills`；需要其他位置时显式指定 `--target-dir`。
- Backend、CLI、Frontend 和 Zotero 统一为 0.2.1。本轮不处理浏览器最小化问题。

### English

- Browse project files with a file tree and single-file preview/editor. Wrap long JSON and text lines, while code, wide tables, and formulas scroll locally.
- Upload multiple project text files, choose overwrite or skip for existing names, download original bytes, and delete files or empty directories. Protect unsaved edits during navigation.
- Run bulk task cancellation, retry, and record deletion; manage project associations or delete papers from the library; remove selected associations within a project. Keep selection across pages and report each outcome.
- Style selection checkboxes and action icons consistently. Show bulk controls only when rows are selected in the shared table header, preserving its 52px height.
- Resize navigation, details, and PDF panes by dragging or keyboard. Persist sidebar widths and preserve detail width when toggling the PDF. Keep a 960px research canvas with horizontal scrolling when needed, contain the right pane within the viewport, and wrap long DOI and other metadata by container width.
- Fix PDF reading from paper links in project files.
- Reprocess or unlink selected Zotero items in batches, merge duplicate paper IDs, refresh details through chunked batch-get, isolate item failures, and stop further dispatch when the owning window closes or the plugin unloads.
- Prioritize research commands in the Researcher Skill and disclose project-file commands through `advanced-topics.md` only when needed. Preserve the existing CLI command surface.
- Install and uninstall Skills in the generic `~/.agents/skills` directory by default; select other locations explicitly with `--target-dir`.
- Update Backend, CLI, Frontend, and Zotero to 0.2.1. Browser minimization investigation is deferred.

See [project-file behavior](paper_plane_x_frontend/docs/project-files.md), [domain vocabulary](CONTEXT.md), and [advanced Skill reference](paper_plane_x_cli/skills/ppx-researcher/references/advanced-topics.md).

## 0.2.0 — MinerU 4 migration

### 中文

- 本地 PDF 解析迁移至 MinerU 4.x V1：校验和上传、异步任务轮询、Markdown 与图片产物下载，默认 standard 质量和全部页面。
- 保留 PPX `/api/v1/parse/pdf`、论文处理流程及 CLI JSON 输出契约；旧 MinerU `/file_parse` 服务需先迁移。
- CLI `ppx pdf parse` 新增 `--timeout`，默认 1800 秒，适应按需部署的首次启动和长论文；同步 bundled PDF skill。
- 提供 systemd 按需启动和闲置超过一小时停止模板，停止前保护传输及后台解析任务。
- 本地 `output_dir` 表示 PPX 的产物目录，不再发送到 MinerU 主机。云端解析器不受此次本地协议迁移影响。

### English

- Migrate local PDF parsing to MinerU 4.x V1 uploads, asynchronous parse jobs, and artifact downloads, using Standard quality and all pages.
- Preserve the PPX public PDF API, paper processing workflow, and CLI JSON output. Upgrade legacy MinerU deployments before running this release.
- Add `ppx pdf parse --timeout` with a 1800-second default and update the bundled PDF skill for cold startup and long documents.
- Include systemd deployment templates for on-demand workers and shutdown after one idle hour, protecting active transfers and parse jobs.
- Treat local `output_dir` as the PPX artifact directory; cloud parsing continues to use its separate protocol.

See [deployment and migration](paper_plane_x_backend/docs/mineru_v4.md).
