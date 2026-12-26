# portfwd 模板与参考

## 配置模板

### 最小 TCP 规则

```yaml
log:
  level: info
  format: json
rules:
  - name: web
    protocol: tcp
    listen: 127.0.0.1:18080
    target: 127.0.0.1:8000
```

### 最小 UDP 规则

```yaml
rules:
  - name: dns
    protocol: udp
    listen: 127.0.0.1:15353
    target: 1.1.1.1:53
    session_timeout: 30s
```

### 多规则 + 统计 + 关闭宽限

```yaml
log:
  level: info
  format: json

shutdown_timeout: 10s
stats_interval: 30s

rules:
  - name: web
    protocol: tcp
    listen: 127.0.0.1:18080
    target: 127.0.0.1:8000
    dial_timeout: 5s

  - name: api
    protocol: tcp
    listen: 127.0.0.1:18443
    target: api.internal:8443
    dial_timeout: 3s

  - name: dns
    protocol: udp
    listen: 127.0.0.1:15353
    target: 1.1.1.1:53
    session_timeout: 30s
```

UDP 目标若使用域名，只在启动时解析一次；TCP 目标在每次连接时解析。

### 对外暴露（仅在用户明确要求时使用）

```yaml
rules:
  - name: public-web
    protocol: tcp
    listen: 0.0.0.0:8080
    target: 127.0.0.1:8000
```

`0.0.0.0` / `:8080` 会监听所有网卡，portfwd 本身不提供认证与访问控制；启用前确认防火墙与暴露范围。

### 排查问题时的日志配置

```yaml
log:
  level: debug
  format: json
```

默认 JSON 格式便于 `jq` 和 `grep`；需要人工阅读时可改为 `format: text`。

## 字段参考

| 字段 | 作用域 | 默认值 | 说明 |
|------|--------|--------|------|
| `log.level` | 全局 | `info` | `debug`、`info`、`warn` 或 `error` |
| `log.format` | 全局 | `json` | `json` 或 `text` |
| `shutdown_timeout` | 全局 | `10s` | 优雅关闭宽限期；TCP 连接最多等待这么久，UDP 会话立即关闭 |
| `stats_interval` | 全局 | `0s` | 周期输出 `stats` 日志的间隔；`0s` 关闭周期统计 |
| `rules[].name` | 规则 | `<protocol> <listen>-><target>` | 规则名，用于日志与统计区分，所有规则必须唯一 |
| `rules[].protocol` | 规则 | `tcp` | `tcp` 或 `udp`，不区分大小写 |
| `rules[].listen` | 规则 | 必填 | 监听地址 `host:port`；主机可省略（如 `:8080`） |
| `rules[].target` | 规则 | 必填 | 目标地址 `host:port`；主机不能省略 |
| `rules[].dial_timeout` | TCP 规则 | `5s` | 连接目标超时；仅 TCP 可用 |
| `rules[].session_timeout` | UDP 规则 | `60s` | 会话双向无流量后的空闲超时；仅 UDP 可用 |

约定：

- 时长使用 Go duration 语法并带单位：`500ms`、`5s`、`1m30s`
- 端口为 `1`–`65535` 的整数；IPv6 地址加方括号，如 `[::1]:8080`
- 未知字段、多个 YAML 文档、重复的 `protocol + listen` 会被拒绝；TCP 与 UDP 可共用端口
- 空配置或 `rules` 下没有启用的规则会拒绝启动
- `-l` 只做语法与字段校验，不解析目标域名、不绑定端口

## 命令与安装速查

```text
Usage: portfwd [flags]

Flags:
  -c, --config string
        path to YAML configuration file (default "/etc/portfwd/config.yaml")
  -h, --help
        print help and exit
  -l, --list
        list configured rules and exit
  -v, --version
        print version and exit
```

- 不带参数时加载 `/etc/portfwd/config.yaml` 并启动
- `-c` / `--config` 指定配置文件；`-l` / `--list` 只输出规则表：

```text
NAME  PROTOCOL  LISTEN           TARGET          TIMEOUT
web   tcp       127.0.0.1:18080  127.0.0.1:8000  dial=5s
dns   udp       127.0.0.1:15353  1.1.1.1:53      session=30s
```

- Go 的 `flag` 同时接受单横线长参数，如 `-config`、`-list`

安装与卸载：

```bash
# Linux x86_64 安装最新版本
curl -fsSL https://raw.githubusercontent.com/SeptSnow/portfwd/refs/heads/master/install.sh | sh

# 安装指定版本
curl -fsSL https://raw.githubusercontent.com/SeptSnow/portfwd/refs/heads/master/install.sh | sh -s -- v0.2.0

# 卸载（删除 /usr/local/bin/portfwd 与 /etc/portfwd/config.yaml）
curl -fsSL https://raw.githubusercontent.com/SeptSnow/portfwd/refs/heads/master/uninstall.sh | sh
```

- 安装脚本把 `portfwd` 放到 `/usr/local/bin/portfwd`，并创建 `/etc/portfwd/config.yaml` 模板；重新安装不会覆盖已有配置
- 模板中的规则全部被注释，没有启用任何规则；直接运行会报 `no rules configured; add at least one rule under "rules"`，取消注释并编辑至少一条规则后才能启动
- Release 产物：`portfwd-<tag>-linux-x86_64.tar.gz`、`portfwd-<tag>-windows-x86_64.zip`
- Windows 下默认路径按当前盘符解析 `/etc/portfwd/config.yaml`，应显式传入 `-c C:\path\config.yaml`
- 从源码构建需要 Go 1.22+：

```bash
git clone https://github.com/SeptSnow/portfwd.git
cd portfwd
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o portfwd ./cmd/portfwd
```

## 启动与停止

### 前台运行

```bash
portfwd -c /tmp/portfwd-web.yaml
```

日志写入标准输出；配置文件缺失、权限不足、YAML 解析错误等启动前错误写入标准错误；绑定失败、目标解析失败等发生在日志初始化后的错误以 `start failed` 写入标准输出并以非零状态退出。

### 后台运行（Agent 常用）

```bash
config=/tmp/portfwd-web.yaml
log=/tmp/portfwd-web.log
pidfile=/tmp/portfwd-web.pid

nohup portfwd -c "$config" >"$log" 2>&1 &
echo $! >"$pidfile"

ready=0
for _ in $(seq 1 50); do
    if grep -q '"msg":"forwarder started"' "$log" 2>/dev/null; then
        ready=1
        break
    fi
    if ! kill -0 "$(cat "$pidfile")" 2>/dev/null; then
        break
    fi
    sleep 0.1
done
if [ "$ready" -ne 1 ]; then
    cat "$log" >&2
    exit 1
fi
```

日志格式为 `text` 时，把匹配串换成 `msg="forwarder started"`。执行环境若自带后台运行能力，优先使用环境能力而不是 `nohup`。

### 优雅停止

```bash
pid="$(cat /tmp/portfwd-web.pid)"
kill -TERM "$pid"
for _ in $(seq 1 150); do
    kill -0 "$pid" 2>/dev/null || break
    sleep 0.1
done
if kill -0 "$pid" 2>/dev/null; then
    echo "portfwd still running (pid $pid)"
else
    rm -f /tmp/portfwd-web.pid
fi
```

- 等待时长应大于 `shutdown_timeout`（默认 10s）；`SIGINT` 与 `SIGTERM` 行为相同
- 关闭日志顺序：`shutdown started` → UDP `udp session closed`（`reason: shutdown`）→ `shutdown stats` → `shutdown complete`
- 宽限期结束时仍有 TCP 连接会记录 `graceful shutdown timed out, closing active connections`，随后强制关闭
- 关闭期间再次发送终止信号会立即退出；不要用 `kill -9` 代替正常停止，除非进程已无响应并向用户说明

### systemd（用户要求常驻时）

```ini
[Unit]
Description=portfwd L4 port forwarder
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/portfwd -c /etc/portfwd/config.yaml
Restart=on-failure
RestartSec=2
# User=portfwd
# AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

- 保存为 `/etc/systemd/system/portfwd.service` 后执行 `systemctl daemon-reload && systemctl enable --now portfwd`
- 仅当监听 1024 以下端口时需要 `AmbientCapabilities=CAP_NET_BIND_SERVICE`
- 使用 `User=` 时确保配置文件对该用户可读并且包含启用规则；查看日志用 `journalctl -u portfwd -f`

## Docker 与 Compose

镜像为 `scratch` + 静态二进制；`network_mode: host` 让规则直接绑定宿主机端口，不需要 `-p` 映射。

```bash
git clone https://github.com/SeptSnow/portfwd.git
cd portfwd
docker build -t portfwd:latest .
```

### docker run（端口 >= 1024）

```bash
docker run -d \
  --name portfwd-web \
  --network host \
  --restart unless-stopped \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  -v /tmp/portfwd-web.yaml:/etc/portfwd/config.yaml:ro \
  portfwd:latest

docker logs -f portfwd-web
docker stop -t 15 portfwd-web
docker rm portfwd-web
```

- 镜像默认以 UID/GID `65532` 运行，配置文件需对该用户可读（通常 `chmod 644`）
- 在 host 网络下绑定 1024 以下端口时，非 root 用户即使加 capability 也无法绑定；追加 `--user 0:0 --cap-add NET_BIND_SERVICE`，同时保留 `--cap-drop ALL`、只读根文件系统与 `no-new-privileges`
- `docker stop -t` 应大于 `shutdown_timeout`
- host 网络是 Linux 原生能力

### Compose

仓库的 `compose.yaml` 使用 `network_mode: host`、默认挂载 `/etc/portfwd/config.yaml`、`stop_grace_period: 15s`，并以 root + 仅 `NET_BIND_SERVICE` 运行以支持低端口：

```bash
PORTFWD_CONFIG=/abs/path/portfwd-web.yaml docker compose up --build -d
docker compose logs -f portfwd
docker compose stop
docker compose down
```

独立 Compose 模板（端口均 >= 1024 时可删除 `user` 与 `cap_add`）：

```yaml
services:
  portfwd:
    build:
      context: .
    image: portfwd:latest
    restart: unless-stopped
    command: ["-c", "/etc/portfwd/config.yaml"]
    volumes:
      - /abs/path/portfwd-web.yaml:/etc/portfwd/config.yaml:ro
    network_mode: host
    user: "0:0"
    read_only: true
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
    security_opt:
      - no-new-privileges:true
    stop_grace_period: 15s
```

## 验证命令

### 监听确认

```bash
ss -ltn | grep ':18080' || true
ss -lun | grep ':15353' || true
```

### TCP 端到端

```bash
# HTTP / HTTPS 目标
curl -fsS -m 5 http://127.0.0.1:18080/ >/dev/null && echo ok

# 通用连接探测
nc -z -w 2 127.0.0.1 18080 && echo ok

# 没有 nc 时（bash）
(exec 3<>/dev/tcp/127.0.0.1/18080) && echo ok
```

`nc -z` 或 `/dev/tcp` 成功只说明监听端口可连接，portfwd 在接受连接后才拨号目标；必须结合日志中的 `connection opened`（无 `dial target failed`）或真实协议请求判断转发是否成功。

### UDP 端到端

```bash
# 以 DNS 转发为例（需要目标为 UDP DNS）
dig @127.0.0.1 -p 15353 example.com +time=2 +tries=1

# 目标会回显报文时
python3 - <<'PY'
import socket

s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(2)
s.sendto(b"ping", ("127.0.0.1", 15353))
print(s.recvfrom(65535)[0])
PY
```

UDP 没有连接握手，发送成功不能证明目标可达；必须收到目标响应，并检查日志中的 `udp session created` 与 `udp session closed`。

### 日志检查

```bash
tail -n 30 /tmp/portfwd-web.log

grep -E '"msg":"(forwarder started|connection (opened|closed)|udp session (created|closed)|dial target failed|stats|shutdown stats|shutdown complete)"' /tmp/portfwd-web.log
```

## 日志与统计速查

| 级别 | `msg` | 关键字段 | 说明 |
|------|-------|----------|------|
| INFO | `rule started` | `rule`、`protocol`、`listen`、`target`、`bound` | 规则开始监听 |
| INFO | `forwarder started` | `rules` | 全部规则启动 |
| INFO | `connection opened` | `conn_id`、`client`、`backend` | TCP 已连上目标 |
| INFO | `connection closed` | `conn_id`、`client`、`bytes_in`、`bytes_out`、`duration` | TCP 连接结束 |
| INFO | `udp session created` | `session_id`、`client` | 新 UDP 会话 |
| INFO | `udp session closed` | `session_id`、`client`、`reason`、`datagrams_in`、`datagrams_out`、`bytes_in`、`bytes_out`、`duration` | UDP 会话结束 |
| INFO | `stats` | 各协议计数 | 周期统计，需设置 `stats_interval` |
| INFO | `shutdown stats` | 各协议计数 | 关闭后最终统计，始终输出 |
| INFO | `shutdown started` | `timeout` | 收到终止信号 |
| INFO | `shutdown complete` | `duration` | 关闭完成 |
| WARN | `dial target failed` | `conn_id`、`client`、`error` | TCP 连接目标失败 |
| WARN | `accept failed` | `error` | TCP accept 异常，自动退避重试 |
| WARN | `udp read failed` | `error` | UDP 监听读取异常，自动退避重试 |
| WARN | `udp session dial failed` | `client`、`error` | 创建 UDP 会话失败 |
| WARN | `graceful shutdown timed out, closing active connections` | `active` | 宽限期结束，强制关闭 TCP 连接 |
| WARN | `shutdown timed out while closing udp sessions` | 无 | UDP 会话清理超时 |
| DEBUG | `connection accepted` | `conn_id`、`client` | 接受 TCP 连接，尚未拨号 |
| DEBUG | `dial canceled` | `conn_id`、`client` | 关闭期间取消拨号 |
| DEBUG | `stream copy failed` | `conn_id`、`client`、`direction`、`error` | TCP 任一方向复制失败 |
| DEBUG | `udp send failed` | `session_id`、`client`、`error` | 发往目标失败 |
| DEBUG | `udp receive failed` | `session_id`、`client`、`error` | 读取目标响应失败 |
| DEBUG | `udp reply failed` | `session_id`、`client`、`error` | 回写客户端失败 |
| DEBUG | `udp sessions closed` | `count` | 关闭时清理的 UDP 会话数 |
| DEBUG | `rule stopped` | 规则字段 | 规则停止 |

- 规则相关日志都带 `rule`、`protocol`、`listen`、`target`
- TCP 连接日志带 `conn_id` 与 `client`；UDP 会话日志带 `session_id` 与 `client`
- `udp session closed` 的 `reason`：`idle_timeout`、`backend_error`、`shutdown`
- `bytes_in` 为客户端到目标，`bytes_out` 为目标到客户端；`direction` 为 `client_to_target` 或 `target_to_client`
- 配置解析错误为纯文本：`portfwd: invalid configuration: <path>`，下一行给出 `line N: ...` 或校验原因
- 绑定端口与解析目标失败发生在日志初始化后，检查 JSON 中的 `"msg":"start failed"` 与 `error`

### 统计字段

TCP：

| 字段 | 含义 |
|------|------|
| `active_connections` | 当前已建立并转发的连接数 |
| `total_connections` | 已接受的客户端连接总数（含拨号失败） |
| `dial_failures` | 非关闭原因的目标拨号失败次数 |
| `bytes_in` / `bytes_out` | 已关闭连接累计的入向 / 出向字节数 |

UDP：

| 字段 | 含义 |
|------|------|
| `active_sessions` | 当前活跃会话数 |
| `total_sessions` | 累计创建的会话数 |
| `datagrams_in` / `datagrams_out` | 成功转发到目标 / 成功回写给客户端的报文数 |
| `bytes_in` / `bytes_out` | 对应的字节数 |

语义：

- TCP 字节数在连接关闭时累计；长连接未关闭前不会出现在周期统计中
- UDP 报文与字节计数在每次成功转发或回写后更新
- 统计使用原子计数，不阻塞转发路径；不需要统计时将 `stats_interval` 设为 `0s`（默认）

## 故障排查

### 配置与启动

- `portfwd: configuration file not found: /etc/portfwd/config.yaml`
  - 原因：默认配置不存在
  - 处理：运行安装脚本创建模板，或用 `-c <file>` 指定配置文件
- `no rules configured; add at least one rule under "rules"`
  - 原因：配置文件为空，或仍是安装脚本生成的未修改模板
  - 处理：取消注释并编辑至少一条规则，或使用专用配置文件
- `invalid configuration: <path>` 后跟 `line N: unknown field "x" in a rule`
  - 原因：字段名拼写错误或把字段放在错误层级
  - 处理：对照字段参考修正；`dial_timeout` 只用于 TCP，`session_timeout` 只用于 UDP
- `line N: invalid duration "x" (use a value with a unit, such as 5s or 1m)`
  - 原因：时长缺少单位或格式错误
  - 处理：改为 `500ms`、`5s`、`1m30s` 等
- `rules must be a list` / `each rule must be a YAML mapping`
  - 原因：YAML 结构错误
  - 处理：`rules:` 下使用 `- key: value` 列表项
- `cannot read configuration file: <path>` + `permission denied` 或 `path is a directory`
  - 原因：路径不可读或指向目录
  - 处理：修正路径或文件权限；Docker 挂载时确保容器用户可读（`0644`）
- 日志出现 `start failed` 且 `bind: address already in use`
  - 原因：监听端口已被占用
  - 处理：换端口或确认占用进程；不要直接结束未知进程
- 日志出现 `start failed` 且 `bind: permission denied`
  - 原因：绑定 1024 以下端口但无权限
  - 处理：改用 1024 以上端口，或在用户同意后使用 root / `CAP_NET_BIND_SERVICE` / systemd `AmbientCapabilities`
- 日志出现 `start failed` 且 `resolve target ...`
  - 原因：UDP 目标域名在启动时解析失败
  - 处理：检查域名与 DNS；UDP 目标只在启动时解析一次

### 转发不通

- 日志出现 `dial target failed`
  - 原因：目标未监听、地址/端口错误或网络不通
  - 处理：在运行 portfwd 的机器上直接访问目标确认；TCP 规则每次连接都会重新拨号
- TCP 端口能连上，但没有业务响应
  - 原因：`nc -z` 只验证监听；拨号目标可能失败，或目标服务本身未响应
  - 处理：查看 `connection opened`、`dial target failed` 与 `stream copy failed`；用真实协议客户端验证
- UDP 已发送但无响应
  - 原因：目标不可达、协议不匹配、防火墙或目标不响应
  - 处理：把 `log.level` 设为 `debug` 查看 `udp send failed`、`udp receive failed`、`udp session closed` 的 `reason`；UDP 无握手，必须以真实响应为准
- UDP 会话很快消失
  - 原因：`session_timeout` 超时，或收到目标异常后会话关闭
  - 处理：查看 `udp session closed` 的 `reason`；必要时增大 `session_timeout`
- 修改了 UDP 目标域名对应的 IP 后仍访问旧地址
  - 原因：UDP 目标域名只在启动时解析
  - 处理：重启 portfwd
- 容器内配置文件读取失败
  - 原因：挂载文件对容器用户不可读
  - 处理：宿主机配置文件 `chmod 644`；低端口场景确认容器以 root 且只保留 `NET_BIND_SERVICE`
- 关闭很慢或出现 `graceful shutdown timed out, closing active connections`
  - 原因：TCP 长连接未在 `shutdown_timeout` 内结束
  - 处理：属于预期保护；需要更快退出可减小 `shutdown_timeout`，或让客户端/服务端关闭连接
- 高流量下日志过多
  - 原因：`info` 级别会记录每条 TCP 连接与 UDP 会话的生命周期
  - 处理：把 `log.level` 设为 `warn`，用 `stats_interval` 查看汇总计数
