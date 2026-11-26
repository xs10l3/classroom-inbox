# Classroom Inbox 直接 HTTP 部署

当前原应用项目的 `compose.yaml` 和 `compose.http.yaml` 已实际改为同一部署方式：只运行 app，以 `0.0.0.0:8080:3000` 直接对外服务。两份文件都不定义 Caddy，不使用反向代理，不申请证书。

- 公网访问：`http://113.44.1.240:8080`。
- 容器监听：`0.0.0.0:3000`。
- `build: .` 使用此应用源码目录中的 Dockerfile，适用于 `/opt/classroom-inbox`；不要从独立代理项目目录构建本应用。
- Compose 明确覆盖 `APP_URL=http://113.44.1.240:8080`、`TRUST_PROXY=false`，并沿用原 HTTP 模式的 `COOKIE_SECURE=false`。原 `.env` 中的密钥、OBS 和其他业务参数不改。
- 业务卷为 external `classroom-inbox_classroom_data`，仍挂载 `/app/.data`；卷缺失时停止，不自动创建空卷。
- 原证书卷不由本应用 Compose 管理，也不会删除；独立 Caddy 项目复用它们。

## 已有服务器首次迁移

服务器尚未实际切换。推荐先使用独立项目 `/opt/edge-proxy-infra` 中的 `scripts/migrate.sh prepare` 和 `deploy` 完成带备份的切换。该脚本读取旧部署做差异校验，**首次执行 prepare 前，不要先用新版源码覆盖服务器旧的 Compose 文件**；旧应用文件应由 deploy 阶段在备份后替换。

```bash
# 在 Ubuntu 服务器的独立 Caddy 项目目录执行
cd /opt/edge-proxy-infra
sudo bash scripts/migrate.sh prepare
# 检查 prepare 输出后执行
sudo bash scripts/migrate.sh deploy
sudo bash scripts/migrate.sh verify
```

该过程先备份当前 Compose、应用环境和数据库，在 8080 验证 app 健康后，才停止原 `classroom-inbox-caddy-1`，备份证书卷并启动独立 Caddy。旧代理容器保留用于回滚。

仅从 Compose 删除 caddy 服务不会自动停止已经运行的旧代理。迁移脚本会显式停止它；不要通过 `--remove-orphans` 删除它。

## 迁移后的应用维护

下列命令只用于首次迁移已完成后。明确选择应用目录、项目名与 Compose 文件；后续更新源码时，两份 Compose 都保持 app 直连模式。

```bash
cd /opt/classroom-inbox
sudo docker compose -p classroom-inbox -f compose.http.yaml config --quiet
sudo docker compose -p classroom-inbox -f compose.http.yaml build app
sudo docker compose -p classroom-inbox -f compose.http.yaml up -d --no-deps app
sudo docker compose -p classroom-inbox -f compose.http.yaml ps
sudo docker compose -p classroom-inbox -f compose.http.yaml logs --tail=100 app
curl -fsS http://127.0.0.1:8080/api/health
```

本应用更新不启动或重启独立 Caddy。数据库备份继续使用原有 `bun scripts/backup.ts` 在线一致性备份机制，不直接复制活动 SQLite 数据库文件。

在 Mac 或其他公网机器检查：

```bash
curl --noproxy '*' --connect-timeout 10 --max-time 20 \
  -fsS http://113.44.1.240:8080/api/health
```

浏览器还需验证管理员登录、提交、上传、原有数据和分享链接。原不带 8080 的分享地址需要重新分享。

## 回滚

首次迁移后的即时回滚由独立项目脚本执行，恢复原 Compose 和 HTTP 80 路由，不回滚数据库，不覆盖新证书状态：

```bash
cd /opt/edge-proxy-infra
sudo bash scripts/migrate.sh rollback
```

不要执行 `down -v`、prune 或删除数据卷、证书卷、旧代理容器。8080 必须在云安全组及需要时的公网 DNAT 中放行；容器 3000 不需要单独发布。
