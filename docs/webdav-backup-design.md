# WebDAV 增量数据备份与恢复

在 PPX Settings 配置自建 WebDAV 目录后，点击「立即备份」即可执行增量备份；完成后在同一页查看和下载轻量快照归档（`.tar.gz`），并通过配套的离线 CLI `ppx-backup` 将远端快照完整还原到空目录或新目录。暂不提供自动定时轮转或远端删除。

## Settings：配置、备份、取消与下载

沿用[现有 Settings 页面](../paper_plane_x_frontend/src/views/SettingsPage.vue)中的「WebDAV 备份」卡片：

- **配置项**：WebDAV 目录 HTTPS 地址、账号、密码和上传并发数（`1–8`，默认 `3`）。密码只写不读，留空保留已存密码；更换地址或账号时需重新输入密码。配置持久化在 `data/app_settings.toml` 的 `[backup]` 段。
- **实时进度与取消**：点击「立即备份」后，前端通过 WebSocket（`type: "backup_update"`）实时接收阶段推进与进度：
  1. `capturing`（步骤 1/3）：采集数据库与文件清单，暂缓写入；
  2. `uploading_files`（步骤 2/3）：并发增量同步变更的论文与项目归档，此时已恢复写入；
  3. `uploading_snapshot`（步骤 3/3）：上传轻量快照归档；
  4. 终态：`completed`、`failed` 或 `canceled`。
- **取消任务**：备份进行中可点击「取消备份」（`POST /api/v1/settings/backup/cancel`）立即中断当前流式上传并取消未开始的并发任务，清理本地临时工作目录且不发布半成品。离开页面不会取消任务；同一实例同一时间只允许一个备份任务。
- **快照列表与下载**：备份完成后自动刷新快照列表，按修改时间倒序展示 `snapshots/` 下的 `.tar.gz` 文件名、修改时间、大小与下载链接；下载走后端流式转发，上传中的 `.partial` 临时文件不会出现在列表中。

传输层由后端使用 `httpx` 与标准库 `xml.etree.ElementTree` 实现，默认信任系统 CA 证书（`ssl.create_default_context()`，支持已安装到系统信任库的自签名证书），并对 `423`/`429`/`5xx` 及瞬时网络错误做指数退避重试。现有 PPX 不内建管理员鉴权，Settings 和备份接口应仅通过可信网络或已鉴权的反向代理访问。

## 备份范围与远端目录结构

备份固定纳入正式数据，不包含日志、Web Console 构建产物、到期可重建的项目导出包、独立 PDF 解析临时目录、本地哈希缓存（`data/.backup-index.json`）和临时工作目录（`data/.backup-work/`）。

远端 WebDAV 目录采用**按实体分包 + 轻量快照**的增量结构（manifest version 2）：

| 远端路径 | 内容与机制 |
| --- | --- |
| `papers/<paper_id>-<hash16>.tar` | 单篇论文目录的不可变 `.tar` 包（原始 PDF、解析 Markdown、图片等），文件名自带内容哈希前 16 位；远端已存在时自动跳过上传。 |
| `projects/<project_id>-<hash16>.tar` | 单个项目目录的不可变 `.tar` 包（笔记、草稿、上传文件等），同样按内容哈希增量去重。 |
| `snapshots/ppx-<UTC>-<8hex>.tar.gz` | 轻量时间点快照，仅包含一致性 `app.db`、`app_settings.toml` 和 `manifest.json`（记录所有论文与项目实体包名）。 |

- **本地哈希缓存**：`data/.backup-index.json` 持久缓存 `相对路径 -> [size, mtime_ns, sha256]`，用于后续备份快速跳过未变更文件；该文件不参与备份，手动删除后下次备份会自动重建。
- **安全提示**：`app_settings.toml` 包含模型、解析服务与 WebDAV 等运行时凭据，快照包与远端 WebDAV 目录均须严格限制访问权限。

## 网页备份：服务保持运行，只在采集阶段暂停写入

备份面向单个 PPX 后端独占数据目录的部署，由进程内写闸门（`write_gate`）协调短暂停写窗口：

1. 若已有 HTTP 业务写请求、数据处理 worker 或更新数据库的导出任务在运行，启动备份返回 `409 backup_busy`，不排队也不中断现有任务。
2. 拿到停写窗口后，后端暂缓新的写入请求与后台写任务（读取、`GET /health`、下载、`POST /settings/backup/run` 与 `POST /settings/backup/cancel` 仍可响应）。
3. 在窗口内使用 SQLite Backup API 生成 `app.db` 的一致性副本，并通过硬链接（`os.link`，跨设备时回退复制）将 `papers/` 与 `projects/` 快速固定到 `data/.backup-work/<job_id>/` 中，随后立即释放停写窗口。
4. 后续的 `.tar` 打包、并发 WebDAV 上传和快照发布均只读取临时工作目录，不再阻塞正常使用。无论成功、失败还是取消，停写窗口都会确保释放。

## 归档发布与失败处理

- 实体 `.tar` 包内容不可变，按配置并发度（`1–8`）直接 `PUT` 到 `papers/` 或 `projects/`；目录创建（`MKCOL`）串行加锁，避免并发触发 WebDAV `423 Locked`。
- 轻量快照先上传为 `snapshots/.<filename>.partial`，传输完成后通过同目录 `MOVE` 原子发布为正式 `.tar.gz`，不覆盖已有快照。
- 发布成功或任务被取消后，自动清理 `data/.backup-work/<job_id>/`；若快照上传或发布失败，本地保留该快照归档以便排查，远端列表不暴露半成品。

## 离线恢复 CLI（`ppx-backup`）

`paper_plane_x_backend` 随包提供 Typer 命令行工具 `ppx-backup`，用于在后端停止时查看和恢复远端增量快照。凭据按「命令行参数 → 环境变量（`PPX_BACKUP_URL` / `PPX_BACKUP_USERNAME` / `PPX_BACKUP_PASSWORD`）→ `data/app_settings.toml`」顺序解析，缺省密码时交互式输入。

```bash
# 列出远端 snapshots/ 中可恢复的快照
uv run ppx-backup list

# 恢复最新快照到空目录或新目录（可指定 --concurrency 1..8）
uv run ppx-backup restore --latest --target ./data-restored --concurrency 4

# 或指定具体快照文件名
uv run ppx-backup restore ppx-20261206T121500Z-27330678.tar.gz --target ./data-restored
```

为避免误覆盖线上数据，`ppx-backup restore` 要求 `--target` 目录不存在或为空；所有 tar 成员解压前均做路径穿越校验。恢复完成后，先停止现有后端，再将恢复目录切换为 `data/` 启动服务。
