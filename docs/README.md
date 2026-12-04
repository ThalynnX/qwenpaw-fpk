# QwenPaw 全平台部署文档（ThalynnX 编译版）

本目录是 [ThalynnX/qwenpaw-fpk](https://github.com/ThalynnX/qwenpaw-fpk) 的完整部署手册：从**环境要求**到**颗粒化安装**，再到**客户端选型**、**服务器与桌面配置**、**源码编译与 CI**、**故障排查**。

源码来源：`ThalynnX/qwenpaw` 的 `stable` 分支（自动对齐上游 `agentscope-ai/QwenPaw` 最新正式 tag，并把默认端口 `8088` 改写为 `19091`）。
打包工程：`ThalynnX/qwenpaw-fpk`（飞牛 FPK / Docker 多架构 / 通用 Linux tar.gz / Debian 包四路产物）。

## 文档索引

| 文档 | 内容 | 适合谁 |
| --- | --- | --- |
| [01-环境要求](01-环境要求.md) | 硬件规格、操作系统矩阵、端口、依赖版本、网络与权限 | 所有人，装之前必看 |
| [02-飞牛fnOS安装](02-飞牛fnOS安装.md) | FPK 安装向导 4 步逐项说明、目录结构、升级与卸载 | 飞牛 NAS 用户 |
| [03-Docker部署](03-Docker部署.md) | `docker run` / `docker compose` 逐参数说明、群晖/威联通/Unraid | 服务器、NAS 用户 |
| [04-Linux裸机与deb](04-Linux裸机与deb.md) | tar.gz 一键脚本、deb 安装、systemd 管理、离线 wheels | Debian/Ubuntu/Armbian/CentOS |
| [05-客户端选型](05-客户端选型.md) | Web 控制台 / 桌面端 / 手机 / 聊天通道，该用哪个 | 决定"装哪个客户端" |
| [06-服务器与桌面配置](06-服务器与桌面配置.md) | 反向代理 + HTTPS、鉴权、模型接入、备份、资源限制、客户端连接 | 上线前配置 |
| [07-源码编译与CI](07-源码编译与CI.md) | 本地编译、fnpack、buildx、deb 打包、Actions 触发与同步修复 | 想自己出包 / 改代码 |
| [08-故障排查](08-故障排查.md) | 端口、权限、pip、控制台白屏、同步失败等 | 出问题时 |

## 三分钟选型

1. **有飞牛 fnOS（0.9.21+）** → 装 `com.thalynnx.qwenpaw.fpk`，原生直装、桌面双入口，最省事。见 [02](02-飞牛fnOS安装.md)。
2. **有群晖 / 威联通 / Unraid / 任意云主机** → 用 Docker 镜像 `ghcr.io/thalynnx/qwenpaw:latest`，多架构（amd64/arm64）。见 [03](03-Docker部署.md)。
3. **纯 Debian/Ubuntu 物理机、树莓派、Armbian 盒子** → `tar.gz` 一键脚本或 `dpkg -i`。见 [04](04-Linux裸机与deb.md)。
4. **只是想在本机试用** → 直接用上游安装脚本或 `pip install qwenpaw`，不必用本仓库产物。

## 你需要准备什么（最小集）

- 一台能 7×24 开机的机器：**2 核 / 4 GB 内存 / 20 GB 可用空间**起步（不吃本地模型的最低配）。
- Python 3.11 ~ 3.13（`3.14` 不支持），或交给 Docker / fnOS 运行时。
- 一个能访问 PyPI（或内网镜像）的网络环境用于首次装依赖；想离线就带 `wheels/` 目录。
- 一个模型来源二选一：云端 API Key（通义/OpenAI/DeepSeek 等 14+ 家），或本地 Ollama / LM Studio / 内置 QwenPaw Local。
- 端口 **19091/TCP**（仅内网使用时不必映射到公网）。

## 版本与产物

当前 `stable` 分支：**2.3.0.post1**（对齐上游正式 tag `v2.3.0.post1`）；`main` 分支跟随上游主干（开发版，不建议生产）。

| 产物 | 文件名 | 适用 |
| --- | --- | --- |
| 飞牛 FPK | `com.thalynnx.qwenpaw-<日期>-x86_64.fpk` / `-arm64.fpk` | fnOS 0.9.21+ |
| Docker | `ghcr.io/thalynnx/qwenpaw:<版本>`、`:latest` | amd64 / arm64 |
| 通用 Linux | `qwenpaw-<版本>-linux-amd64.tar.gz` / `-arm64.tar.gz` | 任意发行版 |
| Debian | `qwenpaw_<版本>_amd64.deb` / `_arm64.deb` | Debian/Ubuntu 系 |

下载地址：<https://github.com/ThalynnX/qwenpaw-fpk/releases>

## 许可

QwenPaw 本体 Apache-2.0；本仓库仅做编译与平台适配。上游：<https://github.com/agentscope-ai/QwenPaw>
