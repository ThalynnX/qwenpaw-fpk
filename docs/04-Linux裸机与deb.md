# 04 · Linux 裸机（tar.gz）与 Debian 包

适合 Debian/Ubuntu/Armbian/CentOS/树莓派/软路由小主机。两条路：`tar.gz` 一键脚本（最灵活）或 `.deb`（apt 系最省事）。

## 1. 通用 Linux tar.gz

### 1.1 下载与解包

```bash
cd /tmp
# amd64 机器
wget https://github.com/ThalynnX/qwenpaw-fpk/releases/latest/download/qwenpaw-2.3.0.post1-linux-amd64.tar.gz
# arm64 机器（aarch64 / 树莓派 4B+ 64 位系统）
# wget https://github.com/ThalynnX/qwenpaw-fpk/releases/latest/download/qwenpaw-2.3.0.post1-linux-arm64.tar.gz

tar -xzf qwenpaw-*.tar.gz
cd qwenpaw-*
ls
# 期望看到：code/  console/  install.sh  uninstall.sh
```

> 文件名里的版本号随发布变化，实际以 Release 页为准；`latest/download/` 链接会自动指向最新一版。

`uname -m` 判断架构：`x86_64` → amd64，`aarch64` → arm64。

### 1.2 装依赖

```bash
# Debian / Ubuntu / Armbian
sudo apt update && sudo apt install -y python3 python3-venv python3-pip curl
# CentOS / Rocky / AlmaLinux
sudo dnf install -y python3 python3-pip
```

要点：**`python3-venv` 必须装**（Debian 系默认缺失，脚本会因为建不了虚拟环境直接退出）。

确认版本：

```bash
python3 -V   # 必须 3.11 ~ 3.13
```

### 1.3 执行安装

```bash
sudo bash install.sh
```

脚本按顺序做了这些事（出问题就按这个顺序查）：

1. 检查 root 与 `python3` 是否存在；
2. 建系统用户 `qwenpaw`（`--system`，`/usr/sbin/nologin`，home 指向数据目录）；
3. 把 `code/` 复制到 `/opt/qwenpaw`，`console/` 复制到 `/opt/qwenpaw/console`；
4. `python3 -m venv /opt/qwenpaw/venv` 并升级 pip；
5. 装依赖：有 `wheels/` 就 `--no-index --find-links wheels` 离线装，否则走 PyPI；
6. 写 `/etc/systemd/system/qwenpaw.service`；
7. `systemctl enable --now qwenpaw`。

全部装完约 5~15 分钟，取决于网络。

### 1.4 自定义参数

三个环境变量可改，**在 `bash` 前用前缀给**：

```bash
sudo PORT=19092 DATA_DIR=/data/qwenpaw PREFIX=/opt/qwenpaw bash install.sh
```

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `PREFIX` | `/opt/qwenpaw` | 程序目录（含 venv） |
| `DATA_DIR` | `/var/lib/qwenpaw` | 数据目录，三个 `.qwenpaw*` 都在里面 |
| `PORT` | `19091` | 监听端口 |

改过端口记得同步防火墙与反代。

### 1.5 验证

```bash
systemctl status qwenpaw --no-pager
journalctl -u qwenpaw -n 50 --no-pager
curl -I http://127.0.0.1:19091
ls -a /var/lib/qwenpaw
# 期望：.qwenpaw  .qwenpaw.secret  .qwenpaw.backups
```

浏览器打开 `http://服务器IP:19091`，注册管理员账号。

### 1.6 升级

保留数据目录，直接覆盖程序：

```bash
sudo systemctl stop qwenpaw
sudo tar -xzf qwenpaw-新版本-linux-amd64.tar.gz -C /tmp
sudo bash /tmp/qwenpaw-新版本/install.sh     # 复用同一 PREFIX/DATA_DIR
sudo systemctl restart qwenpaw
```

`install.sh` 不删数据目录，只会刷新 `/opt/qwenpaw` 里的代码和 venv。**注意**：`PREFIX` 里的 `venv` 会保留，若要彻底重建 venv，先 `rm -rf /opt/qwenpaw/venv`。

### 1.7 卸载

```bash
# 只停服务、删 unit、删用户，保留程序与数据
sudo bash /opt/qwenpaw/uninstall.sh

# 彻底删除
sudo rm -rf /opt/qwenpaw /var/lib/qwenpaw
```

数据是 `/var/lib/qwenpaw` 下的三个 `.qwenpaw*` 目录，删之前先备份。

## 2. Debian / Ubuntu 的 .deb

### 2.1 安装

```bash
sudo dpkg -i qwenpaw_2.3.0.post1_amd64.deb
# 缺依赖时
sudo apt --fix-broken install -y
```

`postinst` 自动完成：建 `qwenpaw` 系统用户 → 建 `/var/lib/qwenpaw/.qwenpaw` → 建 venv → `pip install /opt/qwenpaw` → 启用并启动 systemd 服务。

**注意**：deb 的 `postinst` 里 pip 安装是"失败也继续"（`|| true`），所以 `dpkg -i` 返回成功不代表依赖装好了。装完必须自己验一遍：

```bash
systemctl status qwenpaw --no-pager
journalctl -u qwenpaw -n 80 --no-pager
```

日志里出现 `ModuleNotFoundError` 就是依赖没装上，手动补：

```bash
sudo /opt/qwenpaw/venv/bin/pip install /opt/qwenpaw
sudo systemctl restart qwenpaw
```

### 2.2 deb 装的目录与命令

| 路径 / 命令 | 说明 |
| --- | --- |
| `/opt/qwenpaw` | 程序 + `venv` |
| `/usr/bin/qwenpaw` | 包装脚本，等价 `/opt/qwenpaw/venv/bin/python -m qwenpaw` |
| `/var/lib/qwenpaw/.qwenpaw*` | 数据三件套 |
| `/lib/systemd/system/qwenpaw.service` | 服务单元 |
| `qwenpaw doctor` | 自检命令，排障第一招 |

```bash
qwenpaw doctor          # 体检：Python 版本、依赖、端口、数据目录、模型连通性
qwenpaw --help
```

### 2.3 卸载

```bash
sudo dpkg -r qwenpaw     # 停服务、禁自启，保留数据
sudo dpkg -P qwenpaw     # 连用户一起删（数据目录仍保留，脚本不碰）
```

数据要靠自己 `rm -rf /var/lib/qwenpaw` 才删得干净——这是故意的设计，防止误删记忆库。

## 3. CentOS / Rocky 等非 deb 系的坑

- 没有 `dpkg`，只用 `tar.gz` 那条路。
- 默认 `python3` 可能是 3.9，必须装 3.11+：`dnf install python3.12` 然后用 `python3.12` 建 venv（`install.sh` 里用的是 `python3`，可先 `alternatives` 指过去，或手工：

```bash
python3.12 -m venv /opt/qwenpaw/venv
/opt/qwenpaw/venv/bin/pip install /opt/qwenpaw
```

- SELinux 开启时 `systemctl start` 可能被拦，`journalctl -u qwenpaw` 会看到 permission denied，临时验证：`setenforce 0`；长期方案给 `/opt/qwenpaw` 打 `httpd_sys_content_t` 或用 `semanage` 放行。

## 4. 离线安装（内网 / 无外网）

官方 tar 包默认走 PyPI。离线环境这样做：

```bash
# 在一台同架构、同 Python 版本的联网机器上
python3 -m venv /tmp/w
/tmp/w/bin/pip download -d wheels/ /opt/qwenpaw      # 或 pip wheel
```

把 `wheels/` 目录放到解包后的 `qwenpaw-*/` 同级（与 `install.sh` 并列），`install.sh` 会自动检测并 `--no-index` 离线安装。

`wheels/` 里的包必须与目标机 **架构一致、Python 小版本一致**（3.12 的包不能给 3.11 用），否则会回落到联网并失败。

## 5. 装完的下一步

- 想挂域名、上 HTTPS → [06-服务器与桌面配置](06-服务器与桌面配置.md)
- 想选桌面端还是浏览器 → [05-客户端选型](05-客户端选型.md)
- 起不来 → [08-故障排查](08-故障排查.md)
