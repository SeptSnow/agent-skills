---
name: portfwd
description: |
  使用 portfwd 进行用户态 L4 端口转发，把本地监听的 TCP/UDP 地址转发到目标地址，支持多规则、优雅关闭、结构化日志与统计。
  用于本地端口转发、端口映射、临时暴露服务、把容器或内网服务映射到本机、排查 TCP/UDP 连通性、编写校验 portfwd 配置、启动或停止转发进程。
  自动检查安装与端口占用，生成 YAML 配置，启动并验证转发，按需使用后台进程或 Docker。
argument-hint: "[listen] [target] [--udp] [--config <path>] [--background] [--docker]"
---

# portfwd 端口转发

## 约束

- 仅做 L4 TCP/UDP 转发，不做 TLS 终止、PROXY protocol、访问控制、热加载或应用层代理；需要这些能力时明确说明并换用其他方案
- 监听地址默认 `127.0.0.1`；只有用户明确要求时才使用 `0.0.0.0`、`::` 或其他对外地址，不擅自修改防火墙、NAT 或路由
- 不覆盖已有配置文件或 `/etc/portfwd/config.yaml`；临时任务使用 `-c` 指向专用配置
- 安装 portfwd、写入系统目录、绑定 1024 以下端口、启动常驻后台进程或容器前须征得用户同意；不自行提权
- 后台进程或容器仅在任务需要时保留；临时转发结束时默认停止并清理自建文件，用户要求持久运行时保留并给出 PID / 容器名与停止命令
- 目标与监听范围以用户请求为准，不把转发器用于访问未授权目标
- 生成的配置注释只说明规则或约束，短句直陈，不与用户对话

## 参考文件

- `references/templates.md`：配置模板、字段参考、命令速查、后台/Systemd/Docker 运行方式、验证命令、日志与统计字段、故障排查

## Step 1: 收集转发需求

| 参数 | 默认值 |
|------|--------|
| 目标地址 | 必填，`host:port`；缺失或含义不明确时询问 |
| 协议 | `tcp`；目标为 UDP 服务或用户要求时使用 `udp` |
| 监听地址 | `127.0.0.1:<port>`；用户要求对外时使用 `0.0.0.0` 或指定地址 |
| 监听端口 | 优先与目标端口相同；不可用时选 1024–65535 的空闲端口并明确报告 |
| 规则名 | 语义化短名，如 `web`、`dns`；同一配置内唯一 |
| 配置文件 | 临时任务用 `/tmp/portfwd-<task>.yaml`；`/etc/portfwd/config.yaml` 仅用于系统常驻配置 |
| 运行方式 | 前台、后台进程或 Docker；Agent 需要继续验证或用户要求后台时使用后台 |
| 超时 | TCP `dial_timeout` 默认 `5s`；UDP `session_timeout` 默认 `60s`；`shutdown_timeout` 默认 `10s` |

- 多个转发目标写入同一份配置，不为每条规则启动独立进程
- `protocol + listen` 必须唯一；TCP 与 UDP 可共用同一个端口
- `:8080` 表示监听所有地址；用户只说“转发到本机”时使用 `127.0.0.1`
- 目标只存在于其他主机、容器命名空间或内网时，先确认 portfwd 应运行在哪台机器或使用哪种网络模式；未经要求不自行 SSH 或进入容器
- 只缺少端口、规则名等细节时按默认策略补齐并在汇报中说明；目标地址、协议或是否对外暴露不明确时先询问

## Step 2: 检查环境

```bash
command -v portfwd || true
portfwd --version 2>/dev/null || true
uname -s
uname -m
ss -ltn 2>/dev/null
ss -lun 2>/dev/null
```

- 未安装 portfwd 时，先给出安装方式并征得同意：
  - Linux x86_64：运行官方 `install.sh`（会安装 `/usr/local/bin/portfwd` 并创建未配置的默认模板 `/etc/portfwd/config.yaml`）
  - Windows x86_64：从 GitHub Releases 下载 `portfwd-<tag>-windows-x86_64.zip`，使用时显式传 `-c`
  - 其他环境或需要最新源码：克隆仓库后用 Go 1.22+ 执行 `go build -o portfwd ./cmd/portfwd`
  - 容器场景可使用仓库内的 `Dockerfile` 与 `compose.yaml`
- 检查监听端口：TCP 查 `ss -ltn`，UDP 查 `ss -lun`；端口被占用时不要结束现有进程，改用空闲端口或询问用户
- 1024 以下端口需要 root 或 `CAP_NET_BIND_SERVICE`；不要静默 sudo，优先换用 1024 以上端口，或说明需求后由用户决定
- TCP 目标可用 `nc -z -w 2 <host> <port>` 或 bash `/dev/tcp` 预检；不可达时说明可能是目标未启动、端口错误或防火墙拦截，不宣称转发可用
- UDP 无法通过连接测试判断可达性，只在启动后用真实请求验证
- TCP 目标域名在每次拨号时解析；UDP 目标域名在启动时解析一次，域名变化需重启 portfwd

## Step 3: 生成并校验配置

读取 `references/templates.md` 选择模板。最小 TCP 示例：

```yaml
log:
  level: info
  format: json
rules:
  - name: web
    protocol: tcp
    listen: 127.0.0.1:18080
    target: 127.0.0.1:8000
    dial_timeout: 5s
```

- 目标为 UDP 时使用 `protocol: udp` 与 `session_timeout`，不写 `dial_timeout`；TCP 规则不写 `session_timeout`
- 需要观测流量时设置 `stats_interval`（如 `30s`）；不设置时默认关闭周期统计，关闭时仍会输出 `shutdown stats`
- 普通配置文件权限建议 `0600`；需要挂载进 Docker 时确保容器用户可读（通常 `0644`）
- 已有配置文件需要追加规则时，先读取并保留原有内容，不整文件重写；用户自己的 `/etc/portfwd/config.yaml` 不擅自修改
- 安装脚本生成的 `/etc/portfwd/config.yaml` 是无启用规则的模板，必须取消注释并编辑至少一条规则后才能启动
- 运行 `portfwd -l -c <config>` 校验并查看规则表；`-l` 不绑定端口。省略 `-c` 时读取 `/etc/portfwd/config.yaml`
- 配置错误会按行号提示（未知字段、非法时长、规则缺少字段等）；修复并重新通过 `-l` 后才进入启动步骤

## Step 4: 启动

- 需要观察日志或用户要求前台运行时直接执行：

```bash
portfwd -c <config>
```

- Agent 需要继续验证、或用户要求后台运行时，优先使用执行环境自带的后台运行能力；否则使用 `nohup` 与 PID 文件：

```bash
nohup portfwd -c <config> > <log> 2>&1 &
echo $! > <pidfile>
```

- 启动成功的判据：进程仍存活、日志出现 `forwarder started`、监听端口出现在 `ss` 输出中；任一不满足都读取日志定位原因，不继续声称已启动
- 绑定端口失败、目标域名解析失败等发生在启动阶段，以结构化日志 `start failed` 输出并以非零状态退出
- Docker / Compose 方式见 `references/templates.md`，注意 `network_mode: host`、配置挂载路径 `/etc/portfwd/config.yaml` 与低端口权限

## Step 5: 验证与观测

- TCP 必须做端到端验证：HTTP 目标用 `curl`，回显或自定义协议用对应客户端。`ss` 看到监听或 `nc -z` 连上只说明监听存在，portfwd 接受连接后仍可能拨号失败
- 检查日志中是否出现 `connection opened`，没有 `dial target failed`；关闭连接后应出现 `connection closed` 及 `bytes_in`、`bytes_out`
- UDP 必须发送真实请求并收到响应才算验证通过；发送成功不代表目标可达。日志应出现 `udp session created`，结束时出现 `udp session closed`
- 默认 `info` 级别已包含连接与会话生命周期日志；排查细节时将 `log.level` 设为 `debug`，高流量场景使用 `warn` 避免刷屏
- 设置 `stats_interval` 后日志中周期性出现 `stats`；停止后 `shutdown stats` 给出最终计数
- 验证失败时读取日志并对照 `references/templates.md` 的故障排查，不跳过失败或虚报成功

## Step 6: 停止、清理与汇报

- 优雅停止使用 `SIGTERM` 或 `SIGINT`；TCP 已有连接继续传输到关闭或 `shutdown_timeout` 到期，随后强制关闭；UDP 会话立即关闭
- 等待进程退出后再清理 PID 文件；日志出现 `shutdown complete` 表示完成；超时后再次发送终止信号会立即退出，不建议直接使用 `kill -9`
- Docker 使用 `docker stop -t <大于 shutdown_timeout 的秒数>` 或 `docker compose stop`
- 临时任务结束后停止进程并删除自建的临时配置、PID 文件；日志按用户需要保留或清理
- 汇报内容：
  - 配置文件路径与规则列表（协议、监听地址、目标地址）
  - 运行方式（前台 / 后台 PID / 容器名）
  - 验证结果与实际使用的验证命令
  - 日志与统计位置及关键计数
  - 停止命令
  - 是否仍在运行，以及域名解析、低端口、对外暴露等注意事项
