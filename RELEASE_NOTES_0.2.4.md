# Paper Plane X 0.2.4 — Resumable PDF parsing

## 中文

- 独立 PDF 解析改为后台任务。CLI 支持 `ppx pdf parse --no-wait` 仅提交，超时或断线后用 `ppx pdf wait --task-id <id> --save-dir <dir>` 续等，无需重传。成功输出的 JSON 字段不变。
- 本地和云端解析统一使用 MinerU Tasks API；控制台的云端设置改为自动 OCR、原生 PDF 文本、强制 OCR 三种模式。
- 修复 Docker 挂载 `/app/data` 后遮住内置 Web 控制台的问题。

**升级：** 后端、CLI 和控制台请一同升级。已有 `app_settings.toml` 的部署先停服并[迁移设置](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_cloud_api.md)再启动（发布镜像已包含迁移脚本）。本地 MinerU 须使用支持 Tasks API 的服务（如 4.3.0）；直接调用旧 PDF 解析端点的客户端须切换到[任务端点](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_v4.md)。

## English

- Standalone PDF parsing now runs in the background. Submit with `ppx pdf parse --no-wait` or resume after a timeout or disconnect with `ppx pdf wait --task-id <id> --save-dir <dir>`. The success JSON fields are unchanged.
- Local and cloud parsing now use the MinerU Tasks API. The console offers automatic OCR, native PDF text, and forced OCR for Cloud MinerU.
- Fix the Docker data mount hiding the bundled Web console.

**Upgrade:** Update the backend, CLI, and console together. If you have an existing `app_settings.toml`, stop the backend and [migrate your settings](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_cloud_api.md) before restarting. The release image includes the migration script. Local deployments need a MinerU service that supports the Tasks API (such as 4.3.0), and direct callers of the legacy PDF endpoint must switch to the [task endpoints](https://github.com/WindLX/paper_plane_x_backend/blob/main/docs/mineru_v4.md).
