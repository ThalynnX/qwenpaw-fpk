# 02 · 飞牛 fnOS 安装（FPK 原生直装）

适用：飞牛 fnOS **0.9.21 及以上**。这是最省事的一条路——不用 Docker，不用自己装 Python，装完直接有桌面图标。

## 1. 下载

打开 <https://github.com/ThalynnX/qwenpaw-fpk/releases>，进最新版本，按 NAS 的 CPU 架构选：

| NAS 架构 | 选这个文件 |
| --- | --- |
| Intel / AMD（绝大多数成品 NAS、N100、J4125） | `com.thalynnx.qwenpaw-<日期>-x86_64.fpk` |
| ARM（如 RK3588 机型） | `com.thalynnx.qwenpaw-<日期>-arm64.fpk` |
| 不想区分架构 | `com.thalynnx.qwenpaw-<日期>.fpk`（通用包） |

架构查法：fnOS → 设置 → 系统信息，看"处理器"一栏；或 SSH 登录执行 `uname -m`（`x86_64` / `aarch64`）。

## 2. 安装前置检查（30 秒）

1. **系统版本 ≥ 0.9.21**：设置 → 系统信息 → 系统版本。低于此版本装不上（`os_min_version` 卡住）。
2. **剩余空间 ≥ 10 GB**：应用商店装依赖 + 源码约 1 GB，加上 venv 与依赖实际占 2~3 GB，另留数据空间。
3. **能连外网**：安装要从 PyPI 拉约 1 GB 依赖，装不上多半是网络。
4. **19091 端口空闲**：`ss -lntp | grep 19091`。
5. **Ollama 需要的话先装**：应用商店搜 Ollama 装上并拉一个模型（如 `qwen2.5:7b`），QwenPaw 只是对接方。

## 3. 安装：应用中心 → 手动安装

1. fnOS 桌面打开「**应用中心**」。
2. 右上角「**…**」或「设置」→「**手动安装应用**」。
3. 选择下载好的 `.fpk` 文件 → 确认。
4. 进入 **4 步安装向导**，逐项如下：

### 第 1 步 · 欢迎使用 QwenPaw
纯说明页，读完点下一步即可。这里说明的三件事值得记住：数据全在本地、支持多通道、可完全离线对接 Ollama。

### 第 2 步 · 安装注意事项
**这一页最重要**，重点三条：

- 本包是**原生直装**（不是 Docker），安装时现场建 Python venv 并装依赖。
- 依赖应用商店的 **Node.js v24** 与 **Python 3.12** 运行时，缺了会自动装（会额外花时间）。
- **耗时 10~30 分钟属正常**。约 1 GB 依赖（含 onnxruntime / transformers / modelscope），进度看日志：应用 var 目录下的 `qwenpaw-install.log`，是实时写入的，不是卡死。

> 如果这一步 40 分钟还没结束，先看日志最后几行在干什么，再判断是不是真卡住。见 [08-故障排查](08-故障排查.md)。

### 第 3 步 · 安装源设置
选择 PyPI 源，默认 **清华源**：

| 选项 | 什么时候选 |
| --- | --- |
| 清华源（默认） | 国内网络，绝大多数情况 |
| 阿里云源 | 清华源偶发 5xx 时换它 |
| 中科大源 | 前面两个都慢时 |
| PyPI 官方源 | 有海外线路或公司统一出口 |

### 第 4 步 · 日志级别
默认 `info` 就够。只有在排查问题、需要给维护者贴日志时才选 `debug`（日志会明显变大，且读写更频繁）。

5. 点「安装」，**让它自己跑，别中途点取消**。中途取消会留下半装的 venv，重装前需清掉 `target` 目录。

## 4. 安装完成后怎么用

fnOS 桌面会出现两个入口：

| 入口 | 作用 |
| --- | --- |
| **QwenPaw**（Web 控制台） | 打开 `http://NAS_IP:19091`，日常对话与配置都在这里 |
| **应用信息页** | 状态查看、重置密码、重启服务、看日志的独立管理控制台（CGI） |

第一次打开控制台会要求**注册管理员账号**（因为包里固定 `QWENPAW_AUTH_ENABLED=true`）。用户名密码自己定，忘密码用应用信息页的「重置密码」，或 SSH 执行：

```bash
sudo -u <应用用户> /var/apps/com.thalynnx.qwenpaw/target/venv/bin/python -m qwenpaw auth reset-password
```

## 5. 目录结构（排障必备）

| 路径 | 内容 |
| --- | --- |
| `/var/apps/com.thalynnx.qwenpaw/target` | 程序与 venv（`target/venv/bin/python`） |
| `/var/apps/com.thalynnx.qwenpaw/var` | `qwenpaw.log`（运行日志）、`qwenpaw.pid`、`qwenpaw-install.log` |
| `/var/apps/com.thalynnx.qwenpaw/etc` | `HOME` 指向，配置缓存 |
| 授权数据目录 `/.qwenpaw` | 会话、记忆、技能、Agent 配置 |
| 同级 `.qwenpaw.secret` | 密钥与模型 API Key |
| 同级 `.qwenpaw.backups` | 自动备份 |

进程启动方式（等价于手动拉起）：

```bash
export QWENPAW_WORKING_DIR="<数据目录>/.qwenpaw"
export QWENPAW_AUTH_ENABLED=true
export PATH="/var/apps/nodejs_v24/target/bin:$PATH"
source /var/apps/com.thalynnx.qwenpaw/target/venv/bin/activate
python3 -m qwenpaw app --host 0.0.0.0 --port 19091
```

## 6. 常用运维命令

```bash
# 看实时日志
tail -f /var/apps/com.thalynnx.qwenpaw/var/qwenpaw.log

# 看安装日志（装依赖阶段）
tail -f /var/apps/com.thalynnx.qwenpaw/var/qwenpaw-install.log

# 端口是否在听
ss -lntp | grep 19091

# 本机自测（不做反代时）
curl -I http://127.0.0.1:19091
```

启停优先用「应用中心」里的按钮或应用信息页的「重启服务」，不要直接 `pkill python`——PID 文件会残留，下次启动判定为"已在运行"而不启动。

## 7. 升级

1. 下载新版本 `.fpk`；
2. 应用中心 → 手动安装 → 选新包 → 走「升级」向导（不删数据）；
3. 升级脚本会保留授权数据目录下 `.qwenpaw*` 三个目录，只会重建 venv / 更新代码。

升级后如果控制台打不开，先看 `qwenpaw.log` 尾部是否有依赖报错，多数是 venv 重建时网络中断，重装一次即可。

## 8. 卸载

- **卸载**（保留数据）：应用中心卸载 → 数据目录 `.qwenpaw*` 保留，重装即恢复。
- **彻底清空**：卸载后手动删授权数据目录下的 `.qwenpaw`、`.qwenpaw.secret`、`.qwenpaw.backups`。删之前建议先备份 `.qwenpaw`（记忆和会话都在里面）。

## 9. 这个包和社区包的区别

| 项目 | 说明 |
| --- | --- |
| 应用标识 | `com.thalynnx.qwenpaw`，**独立应用**，不和社区包冲突，可共存 |
| 端口 | 19091（上游默认 8088，构建时已全局改写，避免和常见 Web 服务打架） |
| 源码 | 克隆自 `ThalynnX/qwenpaw` 的 `stable` 分支，该分支每日自动对齐上游最新正式 tag |
| 额外能力 | 独立管理控制台（重置密码 / 重启 / 看日志）、4 步安装向导、双桌面入口 |
| 发布方式 | GitHub Actions 每日 11:00（北京时间）自动构建并发布到 Release |
