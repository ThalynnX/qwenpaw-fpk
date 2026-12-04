# 03 · Docker 部署（群晖 / 威联通 / Unraid / 云主机）

Docker 这条路最通用：镜像 `ghcr.io/thalynnx/qwenpaw` 支持 **amd64 + arm64**，容器内端口 **19091**，数据全部落在 `/data`。

## 1. 镜像与标签

| 标签 | 含义 |
| --- | --- |
| `ghcr.io/thalynnx/qwenpaw:latest` | 最近一次构建的 stable（推荐日常用） |
| `ghcr.io/thalynnx/qwenpaw:<版本>` | 固定版本，如 `:2.3.0.post1`（生产建议锁版本） |

镜像基座：`python:3.12-slim-bookworm`；内置环境变量 `QWENPAW_WORKING_DIR=/data/.qwenpaw`、`QWENPAW_AUTH_ENABLED=true`、`TZ=Asia/Shanghai`。

拉取：

```bash
docker pull ghcr.io/thalynnx/qwenpaw:latest
```

> 国内拉 ghcr.io 慢的话，在群晖/威联通里给 Docker 配个加速，或先在能出海的机器 `docker pull` 后 `docker save` / `docker load`。镜像约 1.5 GB。

## 2. 最小可用：docker run

```bash
docker run -d \
  --name qwenpaw \
  --restart unless-stopped \
  -p 19091:19091 \
  -v /volume1/docker/qwenpaw:/data \
  -e TZ=Asia/Shanghai \
  ghcr.io/thalynnx/qwenpaw:latest
```

参数逐个解释：

| 参数 | 作用 | 注意 |
| --- | --- | --- |
| `--name qwenpaw` | 容器名 | 后面所有命令都用它 |
| `--restart unless-stopped` | 开机自启 + 崩溃自拉 | 生产必备 |
| `-p 19091:19091` | 宿主 19091 → 容器 19091 | 只想内网访问可写 `-p 127.0.0.1:19091:19091` |
| `-v ...:/data` | **数据卷，唯一必须挂的** | 会话/密钥/备份三个目录都在 `/data` 下，挂一个够 |
| `-e TZ=Asia/Shanghai` | 时区 | 影响定时任务触发时间 |

首次启动不会立刻可用：容器内要跑一次 `pip install`（镜像里已装好，正常 10~30 秒起服务）。看日志：

```bash
docker logs -f qwenpaw
```

出现监听 19091 的日志后，浏览器打开 `http://NAS_IP:19091`，注册管理员账号。

## 3. 推荐：docker compose

`docker-compose.yml`（放 `/volume1/docker/qwenpaw/` 下）：

```yaml
services:
  qwenpaw:
    image: ghcr.io/thalynnx/qwenpaw:latest
    container_name: qwenpaw
    restart: unless-stopped
    ports:
      - "19091:19091"
    volumes:
      - ./data:/data
    environment:
      TZ: Asia/Shanghai
      QWENPAW_WORKING_DIR: /data/.qwenpaw
      QWENPAW_AUTH_ENABLED: "true"
    # 可选：给容器一个明确的内存上限，防止把 NAS 拖死
    mem_limit: 4g
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

启动 / 更新：

```bash
docker compose up -d          # 首次
docker compose pull && docker compose up -d   # 更新到新版本
docker compose logs -f        # 看日志
```

`logging` 那两行别省：QwenPaw 日志量大，不限制会把 NAS 的系统盘写满。

## 4. 对接宿主机 Ollama

容器里的 `localhost` 是容器自己。要用宿主机上的 Ollama，加一条 hosts 映射，然后在控制台把 Ollama 地址填 `http://host.docker.internal:11434`：

```bash
docker run -d --name qwenpaw --restart unless-stopped \
  -p 19091:19091 \
  -v /volume1/docker/qwenpaw:/data \
  --add-host=host.docker.internal:host-gateway \
  ghcr.io/thalynnx/qwenpaw:latest
```

compose 写法：

```yaml
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

Linux 下若 `host-gateway` 不被支持（老版本 Docker），改用宿主机内网 IP，如 `http://192.168.1.10:11434`，并确认 Ollama 监听 `0.0.0.0`（`OLLAMA_HOST=0.0.0.0`）。

## 5. 云端模型 API Key

两种给法，选一种：

```bash
# 方式 A：环境变量（推荐，便于 compose 管理，值不要提交进 Git）
-e DASHSCOPE_API_KEY=sk-xxxx

# 方式 B：env 文件
--env-file /volume1/docker/qwenpaw/.env
```

`.env` 示例：

```dotenv
DASHSCOPE_API_KEY=sk-xxxx
OPENAI_API_KEY=sk-xxxx
```

也可以在控制台「设置 → 模型」里填 Key，那样会写进 `/data/.qwenpaw.secret`，**跟着数据卷走**，换机器不用重新填。

## 6. 各平台操作路径

### 群晖 DSM 7
1. Container Manager → 项目 → 新增 → 粘贴上面的 compose → 路径选 `/volume1/docker/qwenpaw`。
2. 或用「映像」拉 `ghcr.io/thalynnx/qwenpaw:latest` → 启动 → 端口 19091、卷 `/volume1/docker/qwenpaw → /data`。
3. 群晖防火墙放行 19091（仅内网访问则不必）。

### 威联通 QTS / QuTS hero
1. Container Station → 应用程序 → 建立 → 粘贴 compose。
2. 共享文件夹路径用 `/share/Container/qwenpaw`。

### Unraid
1. Docker 页 → Add Container，Repository 填 `ghcr.io/thalynnx/qwenpaw:latest`。
2. 端口 `19091:19091`，路径 `/mnt/user/appdata/qwenpaw → /data`。
3. 直接照抄上面 compose 的 `restart` / `logging` 设置。

### 纯命令行云主机
```bash
mkdir -p /opt/qwenpaw/data
cd /opt/qwenpaw
# 写入上面的 docker-compose.yml
docker compose up -d
```
云主机记得安全组只放行你需要的来源 IP，不要 19091 裸奔公网（要公网访问请走 [06](06-服务器与桌面配置.md) 的反代 + HTTPS）。

## 7. 备份与迁移

```bash
# 备份（停容器再打包，保证一致）
docker stop qwenpaw
tar -czf qwenpaw-data-$(date +%F).tar.gz -C /volume1/docker/qwenpaw data
docker start qwenpaw
```

迁移到新机器：装好 Docker → 解包到同一路径 → `docker compose up -d` → 用原账号密码登录，会话和记忆都在。

**只备份 `/data` 就够**，模型 Key 在 `.qwenpaw.secret`、备份归档在 `.qwenpaw.backups`，三者都在里面。

## 8. 升级与回滚

```bash
# 升级
docker compose pull && docker compose up -d

# 回滚到固定版本
sed -i 's#:latest#:2.3.0.post1#' docker-compose.yml && docker compose up -d
```

升级前建议先做一次第 7 节的备份。QwenPaw 数据格式大体向后兼容，但跨大版本（2.2 → 2.3）回滚时，用旧镜像读新数据可能报错，此时只能回滚数据。

## 9. 健康检查

```bash
# 容器是否在跑
docker ps --filter name=qwenpaw

# 服务是否响应
curl -I http://127.0.0.1:19091

# 数据目录是否正常生成
docker exec qwenpaw ls -a /data
# 应看到 .qwenpaw  .qwenpaw.secret  .qwenpaw.backups
```

三项都过，才算部署完成。缺 `.qwenpaw.secret` 通常意味着容器没有权限写 `/data`（群晖常见于 ACL 问题），修法见 [08](08-故障排查.md)。
