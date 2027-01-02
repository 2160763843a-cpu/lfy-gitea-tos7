# Gitea（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-gitea`，发布者：`LFY`）由第三方开发者基于开源项目 **Gitea**（MIT 许可证）打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source Gitea project, MIT License）。
>
> - 上游开源仓库：<https://github.com/go-gitea/gitea>（MIT License）
> - 上游官方文档：<https://docs.gitea.com>（Rootless Docker 指南：<https://docs.gitea.com/installation/install-with-docker-rootless>）
> - 官方容器镜像：`gitea/gitea:29.0.0-rootless`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`，原生非 root `1000:1000`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方无根镜像 `gitea/gitea:29.0.0-rootless`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中 `version` 按 TOS 7 §4.2.1 纯数字版本号规范填写为 `29.0.0`（镜像标签中的 `-rootless` 为上游官方无根变体后缀）。

## 简介

Gitea 是一款轻量级、跨平台、开箱即用的自托管 Git 代码托管与 DevOps 协作服务，所有代码仓库、工单、软件包与数据库均保存在您的本地 TerraMaster NAS 中：

- 完整的 Git 仓库托管（支持 HTTP/HTTPS 与内置 Go SSH 服务、Git LFS、仓库镜像与迁移）
- 代码评审与协作：工单（Issues）、拉取请求（Pull Requests）、里程碑、看板与 Wiki
- 内置 Gitea Actions（CI/CD）与多生态软件包仓库（npm、Docker、Maven、PyPI、Cargo 等）
- 组织、团队权限管理、Webhook 与 REST API
- 默认开箱即用内置 SQLite 数据库（初始化向导中亦可按需连接外部 PostgreSQL / MySQL）

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **Gitea（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-gitea-x86_64.tar.gz` / `lfy-gitea-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方无根镜像 `gitea/gitea:29.0.0-rootless`、创建 `./data` 与 `./config` 两个持久化目录并将属主设置为 `1000:1000`，随后启动容器。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-gitea/data` 与配置目录 `/Volume<N>/DockerAppData/lfy-gitea/config`（含 `app.ini` 与已生成的密钥）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-gitea-x86_64.tar.gz` 与 `lfy-gitea-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## 首次初始化与使用说明

1. **访问 Web 界面与完成初始化安装向导**：
   - 安装启动后，点击桌面图标或访问 `http://<您的NAS局域网IP>:13000`（新标签页打开）。
   - 本应用采用端口映射模式与 Gitea 独立账号认证机制，不经过 TOS 网关统一登录；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。
   - 首次打开将进入 Gitea Web 初始化安装向导：
     - **数据库设置**：默认预选 **SQLite3**（路径 `/var/lib/gitea/data/gitea.db`，由 `DB_TYPE=sqlite3` 预设；如需外部 PostgreSQL/MySQL 亦可在向导中自由切换）。
     - **基本设置**：按实际访问方式填写站点标题、服务器域名（`DOMAIN`）与 Gitea 基础 URL（如 `http://<您的NAS局域网IP>:13000/` 或反代后的 HTTPS 地址）。
     - **管理员账号与注册安全**：建议在向导底部的“管理员账号设置”中直接创建首个管理员账号（或安装完成后注册首个账号自动成为管理员）；如用于私有/团队 NAS，建议勾选**禁止用户自主注册**（`DISABLE_REGISTRATION = true`）以防未经授权注册。
   - **零硬编码凭据**：本打包配置不包含任何硬编码密码或密钥；初始化完成时，Gitea 将自动生成独立的 `SECRET_KEY`、`INTERNAL_TOKEN` 与 `JWT_SECRET` 并持久化写入 `/etc/gitea/app.ini`。
2. **Git SSH 访问（端口 `12222`）**：
   - 无根镜像内置 Go SSH 服务（`START_SSH_SERVER = true`），容器内监听 `2222` 端口并映射至宿主机 `12222` 端口。
   - `docker-compose.yml` 已同时配置 `GITEA__server__SSH_PORT=12222`（Web 界面展示的对外 SSH 端口）与 `GITEA__server__SSH_LISTEN_PORT=2222`（确保容器内 SSH 服务持续监听 `2222` 端口，避免 Gitea 默认将监听端口跟随 `SSH_PORT` 变更而导致 `12222:2222` 端口映射失效）。
   - 在 Gitea Web 界面 **设置 -> SSH / GPG 密钥** 中添加您的公钥后，即可使用以下地址克隆与推送代码：
     ```bash
     git clone ssh://git@<您的NAS局域网IP>:12222/<用户名>/<仓库名>.git
     ```
3. **公网访问与 HTTPS 反向代理建议**：
   - 如需公网访问，强烈建议通过 **HTTPS 反向代理**（TOS 反向代理 / Nginx / Caddy / Traefik 等）反代至 `http://<您的NAS局域网IP>:13000`，透传 `X-Real-IP`、`X-Forwarded-For`、`X-Forwarded-Proto` 头，并放宽大仓库 HTTP 推送的请求体大小限制（如 Nginx 配置 `client_max_body_size 0;`）。
   - 配置反代后，请同步修改 `/Volume<N>/DockerAppData/lfy-gitea/config/app.ini` 中 `[server]` 节下的 `DOMAIN = <您的域名>` 与 `ROOT_URL = https://<您的域名>/`（如同时暴露 SSH，建议设置 `SSH_DOMAIN = <您的域名>`）并重启容器。
4. **数据备份**：
   - 请同时定期备份 `/Volume<N>/DockerAppData/lfy-gitea/data` 与 `/Volume<N>/DockerAppData/lfy-gitea/config` 两个目录（或在容器内运行 `gitea dump` 导出完整归档）。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `13000` | `3000` | TCP (HTTP) | Gitea Web UI、HTTP/HTTPS Git 克隆推送、REST API 与健康检查入口（公网访问建议前置 HTTPS 反向代理） |
| `12222` | `2222` | TCP (SSH) | Gitea 内置 Go SSH 服务，用于 Git SSH 克隆与推送（可选，`ssh://git@<NAS-IP>:12222/...`） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `13000`、`12222` | 分别提供 Gitea Web/HTTP Git 服务（`13000:3000`）与内置 Git SSH 服务（`12222:2222`）；采用桥接网络端口映射，未使用 `network_mode: host` |
| 文件系统：`/Volume<N>/DockerAppData/lfy-gitea/data` | 挂载至容器内 `/var/lib/gitea`（`./data:/var/lib/gitea`），持久化保存 Git 仓库、SQLite 数据库、LFS、附件、SSH 主机密钥、搜索索引与临时目录 |
| 文件系统：`/Volume<N>/DockerAppData/lfy-gitea/config` | 挂载至容器内 `/etc/gitea`（`./config:/etc/gitea`），持久化保存主配置文件 `app.ini`（避免 Docker 生成匿名卷，确保重建与重装保留初始化状态与密钥） |
| 用户：`lfy-gitea`（TOS 平台用户）/ `1000:1000`（容器内无根 UID:GID `git:git`） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动对 `./data` 与 `./config` 执行 `1000:1000` 属主授权 |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有持久化与临时运行时文件均严格写入 `/Volume<N>/DockerAppData/lfy-gitea/config`（容器内 `/etc/gitea`）与 `/Volume<N>/DockerAppData/lfy-gitea/data`（容器内 `/var/lib/gitea`）。本应用通过环境变量显式指定 `GITEA_TEMP=/var/lib/gitea/tmp` 与 `TMPDIR=/var/lib/gitea/tmp`，**不向共享系统 `/tmp` 或宿主机 `/etc`、`/usr` 等系统目录写入任何文件**：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-gitea/`） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `config/app.ini` | Gitea 主配置文件（`GITEA_APP_INI=/etc/gitea/app.ini`，保存 `INSTALL_LOCK`、`SECRET_KEY`、`INTERNAL_TOKEN`、`JWT_SECRET` 及站点设置） | INI | 首次启动自动生成，初始化向导与启动时环境变量同步更新 | < 1 MB（含安全密钥，请纳入备份） | 持久化：重启与重装均保留 |
| `data/data/gitea.db`（及 `-wal` / `-shm`） | Gitea 主 SQLite 数据库及可选 WAL/SHM 运行文件 | SQLite3 / 二进制 | 初始化完成后创建 | 随用户、工单与元数据增长，建议定期备份；WAL/SHM 自动回收 | 持久化：重启与重装均保留 |
| `data/git/repositories/` | 托管的 Bare Git 代码仓库目录 | Git 对象文件 | 创建首个仓库时生成 | 随代码提交历史增长，支持 Gitea 内置 `git gc` 清理 | 持久化：重启与重装均保留 |
| `data/git/lfs/` | Git LFS 大文件对象存储 | 二进制对象 | 推送 LFS 对象时按需创建 | 随 LFS 上传增长，可于管理后台清理孤立对象 | 持久化：重启与重装均保留 |
| `data/git/` | 容器 `git` 用户 `HOME` 目录（含 `.gitconfig` 与 SSH 运行状态） | 文本 / 配置 | 容器启动时创建（`0700`） | < 1 MB | 持久化：重启与重装均保留 |
| `data/ssh/gitea.rsa`（或 `gitea.ed25519` 等） | 内置 Go SSH 服务主机密钥 | PEM / OpenSSH 密钥 | 首次启动自动生成 | 固定约 2–4 KB（保留可避免客户端提示主机指纹变更） | 持久化：重启与重装均保留 |
| `data/data/attachments/` | 工单、PR 与 Release 附件文件 | 原始二进制文件 | 上传附件时按需创建 | 随附件增长，删除对应条目或后台清理时回收 | 持久化：重启与重装均保留 |
| `data/data/avatars/`、`data/data/repo-avatars/` | 用户与仓库头像图片 | 图片文件 | 上传头像时按需创建 | 较小，覆盖上传自动替换 | 持久化：重启与重装均保留 |
| `data/data/sessions/` | 基于文件的用户登录会话存储 | 二进制 / 文本 | 用户登录时按需创建 | Gitea 后台定时清理过期会话 | 临时运行时文件：可再生 |
| `data/indexers/issues.bleve/`、`data/indexers/repos.bleve/` | Bleve 全文搜索索引（工单与代码检索） | Bleve 索引文件 | 运行与索引更新时创建 | 随工单与代码量增长，可在管理后台重建 | 可再生缓存：删除后可自动重建 |
| `data/queues/common/` | LevelDB 持久化异步任务队列 | LevelDB | 启动运行时创建 | 任务消费后自动回收并压缩 | 可再生运行时队列 |
| `data/packages/`、`data/actions_log/`、`data/actions_artifacts/`、`data/repo-archive/` | 软件包仓库存储、Actions 执行日志/制品与仓库归档下载缓存 | 压缩包 / 日志 / 二进制 | 启用对应功能或下载归档时按需创建 | 后台定时任务按保留策略清理过期归档与制品 | 持久化（`repo-archive` 为可再生缓存） |
| `data/custom/` | 用户自定义模板与静态资源目录（`GITEA_CUSTOM=/var/lib/gitea/custom`） | 文本 / 静态文件 | 启动时创建（`0700`） | 由用户自定义内容决定 | 持久化：重启与重装均保留 |
| `data/tmp/` | 应用专属临时目录（`GITEA_TEMP=/var/lib/gitea/tmp`、`TMPDIR=/var/lib/gitea/tmp`，含 `local-repo/`、`uploads/`） | 临时文件 | 启动时创建（`0700`） | 操作完成或后台定时任务自动清理，不占用系统 `/tmp` | 临时文件：自动清理 |
| `data/data/log/`（可选） | 文件日志目录（仅当用户主动开启文件日志模式时生成；默认输出至控制台） | 文本日志 | 仅在开启文件日志时创建 | 按 `app.ini` `[log]` 轮转策略管理 | 可选持久化日志 |
| 容器标准输出日志（Docker 日志驱动托管） | 服务启动、HTTP/SSH 访问与运行日志（默认输出至 stdout/stderr） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-gitea` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖；Gitea Go 二进制内置 `timetzdata`）
  - `DB_TYPE=sqlite3`：初始化向导默认使用 SQLite3（仍允许在首次向导中自由选择其他数据库）
  - `GITEA__server__SSH_PORT=12222`：Web UI 对外展示的 Git SSH 克隆端口
  - `GITEA__server__SSH_LISTEN_PORT=2222`：内置 Go SSH 服务在容器内的实际监听端口
  - `GITEA_TEMP=/var/lib/gitea/tmp` 与 `TMPDIR=/var/lib/gitea/tmp`：将所有临时文件约束在应用数据目录内
- **健康检查**：每 `30s` 通过 `curl -fsS http://127.0.0.1:3000/api/healthz` 检查服务状态（`timeout: 10s`、`retries: 3`、`start_period: 30s`）；该端点在首次安装向导前与完成安装后均返回 HTTP `200 OK`（`{"status":"pass"}`），并在初始化完成后自动校验数据库与缓存健康度。
- **应用元数据**：通过 `x-app-meta.web` 仅声明 Web 访问入口（`port: 13000`，`protocol: http`）。

## 本地构建

在 `lfy-gitea/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-gitea
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-gitea.lang`、`lfy-gitea.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-gitea-x86_64.tar.gz`
- `dist/lfy-gitea-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-gitea-tos7/issues>
- 上游官方文档：<https://docs.gitea.com>
- 上游项目仓库：<https://github.com/go-gitea/gitea>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 Gitea 功能本身相关的问题请反馈至上游仓库或社区。

## 更新日志

### 29.0.0
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构无根镜像 `gitea/gitea:29.0.0-rootless`
- 配置非 root 运行用户（`1000:1000`）、Web `13000:3000` + 内置 SSH `12222:2222` 端口映射、双目录持久化挂载（`./data:/var/lib/gitea` 与 `./config:/etc/gitea`）、应用专属临时目录 `./data/tmp`、`/api/healthz` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-gitea.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Gitea**（<https://github.com/go-gitea/gitea>，Copyright (c) 2016 The Gitea Authors / Copyright (c) 2015 The Gogs Authors）采用 **MIT License** 开源，完整未删节的上游 MIT 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `gitea/gitea:29.0.0-rootless` 镜像，未修改或重新编译任何上游 Gitea 源码或二进制文件。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-gitea-tos7/blob/main/PRIVACY.md

Third-party API disclosure: No third-party APIs are called by default. Git push/pull/mirror operations connect only to remotes you configure.

## 审核整改说明（清单 TOS-APP-CL-20261231-01）

2027-01-01 收到 x86_64 有条件批准（已上架）审核结果，整改项 C10/C2/C3–C6/S11，另注手动安装未完成（在线安装与启动正常）。逐项说明：

- C10/C2：源码仓库公开，README 完整；上游 MIT 许可证全文见 LICENSE，应用名为 Gitea (Community)，图标自绘，与上游无隶属关系。
- C3/C4/C5/C6：隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-gitea-tos7/blob/main/PRIVACY.md），覆盖保存期、用户权利、安全措施、第三方共享与删除渠道；默认不向第三方上传数据，Git push/pull/镜像仅连接用户自行配置的远端，实际行为与声明一致。
- S11：容器以非 root `1000:1000` 运行（官方 rootless 镜像），无 privileged、无 host 网络，数据目录为相对 bind mount 并归该用户所有。
- 手动安装：在线安装与启动已由审核确认正常；打开路径为 `http://${ip}:13000` 根路径（Gitea Web UI / 首次安装向导）。下一版本提交时将复查手动安装路径并在提交备注中说明；如手动安装仍受验证工具影响，请以在线安装结果为准。

### aarch64 审核整改说明（清单 TOS-APP-CL-20270101-01）

2027-01-02 aarch64 版有条件批准上架，整改项 C10/C3（无 T1）：C10 源码仓库公开、README 完整；C3 隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-gitea-tos7/blob/main/PRIVACY.md）。下个版本提交时将引用本清单号复核。
