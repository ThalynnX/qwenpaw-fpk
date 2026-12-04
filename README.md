# QwenPaw fpk 自动打包工程（com.thalynnx.qwenpaw）

将 [ThalynnX/qwenpaw](https://github.com/ThalynnX/qwenpaw) 源码自动编译为飞牛 fnOS 原生应用安装包 `com.thalynnx.qwenpaw.fpk`，并上传到 GitHub Release 下载页。同一流水线还产出 Docker 多架构镜像、通用 Linux tar.gz 与 Debian 包。

## 📖 部署文档（先看这个）

| 文档 | 内容 |
| --- | --- |
| [docs/README.md](docs/README.md) | 总览与三分钟选型 |
| [01-环境要求](docs/01-环境要求.md) | 硬件规格、系统矩阵、端口、依赖版本、权限 |
| [02-飞牛fnOS安装](docs/02-飞牛fnOS安装.md) | FPK 4 步向导逐项说明、目录结构、升级卸载 |
| [03-Docker部署](docs/03-Docker部署.md) | `docker run` / compose 逐参数、群晖/威联通/Unraid |
| [04-Linux裸机与deb](docs/04-Linux裸机与deb.md) | tar.gz 一键脚本、deb、systemd、离线 wheels |
| [05-客户端选型](docs/05-客户端选型.md) | Web / 桌面端 / 手机 / 聊天通道该用哪个 |
| [06-服务器与桌面配置](docs/06-服务器与桌面配置.md) | 反代 HTTPS、模型接入、备份、资源限制、客户端连接 |
| [07-源码编译与CI](docs/07-源码编译与CI.md) | 本地编译、fnpack、buildx、deb、Actions 与同步修复说明 |
| [08-故障排查](docs/08-故障排查.md) | 按症状索引的排障手册 |

**统一约定**：端口 `19091` · 程序目录 `/opt/qwenpaw` · 数据目录 `/var/lib/qwenpaw/.qwenpaw`（同级 `.qwenpaw.secret`、`.qwenpaw.backups`）· 服务名 `qwenpaw`。

## 成品特征（对齐商店成品版）

- **打包完整源码**：安装时无需联网拉源码，从本地 `app.tgz` 内的 `qwenpaw/code` 源码建虚拟环境并安装依赖。
- **依赖飞牛应用商店运行时**：`install_dep_apps = nodejs_v24:python312`，安装时自动安装 Node.js v24 与 Python 3.12。
- **4 步安装向导**：欢迎说明 → 安装注意事项 → PyPI 源选择 → 日志级别。
- **双桌面入口**：Web 控制台（http://NAS:19091）+ 应用信息页（CGI）。
- **生命周期完整**：启动/停止/状态、安装、配置、升级、卸载回调齐全。

## 目录结构

```
├── manifest                 # 应用元信息（version/checksum 由 CI 自动更新）
├── cmd/                     # 生命周期脚本（main / install / config / upgrade / uninstall）
├── config/                  # privilege + resource
├── wizard/                  # install / config / uninstall / upgrade 向导
├── app/
│   ├── config/              # 打包进 app.tgz 的应用配置
│   ├── qwenpaw/code/        # 【CI 生成】QwenPaw 源码（克隆自 ThalynnX/qwenpaw）
│   ├── ui/                  # 桌面 UI 入口（config / index.cgi / images）
│   └── www/                 # 应用信息页
├── docs/                    # 【部署文档】环境/安装/客户端/配置/编译/排障
├── ICON.PNG / ICON_256.PNG
└── LICENSE                  # Apache-2.0
```

## 自动编译

GitHub Actions 工作流 `.github/workflows/build-fpk.yml` 在以下时机触发：

1. **每日 03:00 UTC**（北京时间 11:00）定时拉取 ThalynnX/qwenpaw 最新源码自动编译；
2. **上游同步完成**（`repository_dispatch: upstream-synced`，由 qwenpaw 的同步工作流在成功对齐上游后触发，需在 qwenpaw 仓库配置 Secret `PAT`）；
3. **手动触发**（Actions → Build QwenPaw (all platforms) → Run workflow）；
4. **推送本仓库 main/stable 分支**（`manifest` / `cmd` / `wizard` / `config` / `app` / `Dockerfile` / `docker/**` / `packaging/**` / 图标变更）。

> 改 `docs/**` 或 `README.md` **不会**触发重新编译，放心改文档。

每次构建流程：

1. 克隆 `ThalynnX/qwenpaw` 最新源码 → `app/qwenpaw/code`；
2. 读取源码 `__version__` 更新 manifest 的 `version`；
3. 打包 `app.tgz`（源码 + ui + www）；
4. 用 fnpack 生成 `com.thalynnx.qwenpaw.fpk`；
5. 上传构建产物到 GitHub Actions artifact，并创建/更新 `v<版本>` Release 供下载。

## 本地构建

```bash
git clone --depth 1 https://github.com/ThalynnX/qwenpaw.git app/qwenpaw/code
rm -rf app/qwenpaw/code/.git
tar -czf app.tgz -C app .
curl -sL https://static2.fnnas.com/fnpack/fnpack-1.2.3-linux-amd64 -o fnpack && chmod +x fnpack
./fnpack build
# 输出：com.thalynnx.qwenpaw.fpk
```

## 版本

- 应用标识：`com.thalynnx.qwenpaw`（独立应用，不影响社区包）
- 版本号：随 ThalynnX/qwenpaw 源码 `__version__` 自动更新
- 发布者：ThalynnX

## 全平台产物矩阵（每日 03:00 UTC 自动编译）

| 平台 | 产物 | 架构 |
| --- | --- | --- |
| 飞牛 fnOS | `com.thalynnx.qwenpaw-<日期>-x86_64.fpk` / `-arm64.fpk` | x86_64、ARM64（RK3566 / N1 等） |
| Docker | `ghcr.io/thalynnx/qwenpaw:<版本>` 与 `:latest` | linux/amd64、linux/arm64 |
| 通用 Linux | `qwenpaw-<版本>-linux-amd64.tar.gz` / `-arm64.tar.gz` | x86_64、ARM64（解压后 `sudo bash install.sh`） |
| Debian | `qwenpaw_<版本>_amd64.deb` / `_arm64.deb` | amd64、arm64（`sudo apt install ./*.deb`） |

群晖 DSM、威联通 QTS 走 Docker 镜像部署（两家原生 SPK / QPKG 需要厂商 SDK 工具链，暂未纳入 CI）。

## 上游同步机制

`ThalynnX/qwenpaw` 的 `sync-upstream.yml` 每日 02:00 UTC 执行：

- `main`：merge 上游 `main`，并在提交前**无条件还原 `.github/workflows`**（否则 Actions 默认 `GITHUB_TOKEN` 无 `workflows` 权限会被拒 push）；
- `stable`：对齐上游最新**非 beta** 正式 tag，并做端口改写 `8088 → 19091`；
- 成功后通过 `repository_dispatch` 触发本仓库重新编译各平台产物。

详细原理与修复记录见 [docs/07-源码编译与CI.md](docs/07-源码编译与CI.md)。
