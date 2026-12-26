# Linux VPS 新手运维速查（中文）

从买到机器、第一次登录，到防火墙、SSH、网站上线和数据库，把新手最常用的命令按顺序放在一起。每节末尾附 [VPS录](https://vpslu.com/) 的完整教程，命令以 Ubuntu / Debian 为主，AlmaLinux 等系统在防火墙一节单独说明。

这份速查是资料整理，命令来自各篇教程引用的官方文档和软件包说明，不是某一台机器的实测记录。发行版版本不同，命令输出和默认值可能不一样，动手前先看当前系统的提示。

## 目录

- [一、上线前：先确认 SSH 端口和备用入口](#一上线前先确认-ssh-端口和备用入口)
- [二、防火墙：ufw 与 firewalld](#二防火墙ufw-与-firewalld)
- [三、SSH 密钥登录与 fail2ban](#三ssh-密钥登录与-fail2ban)
- [四、端口不通：ss、curl、dig、mtr](#四端口不通sscurldigmtr)
- [五、Nginx 反向代理与免费 HTTPS](#五nginx-反向代理与免费-https)
- [六、Docker 与 Docker Compose](#六docker-与-docker-compose)
- [七、Tailscale 组网](#七tailscale-组网)
- [八、MariaDB、PostgreSQL 与 Redis 安全初始化](#八mariadbpostgresql-与-redis-安全初始化)
- [九、Cloudflare 隐藏源站 IP](#九cloudflare-隐藏源站-ip)
- [十、定时任务、后台常驻与 Swap](#十定时任务后台常驻与-swap)
- [十一、异地备份与换机迁移](#十一异地备份与换机迁移)
- [十二、选机避坑与免费资源](#十二选机避坑与免费资源)

## 一、上线前：先确认 SSH 端口和备用入口

改防火墙或 SSH 配置之前，先确认自己现在用哪个端口登录，并留好服务商控制台（VNC / 网页终端）。一旦规则写错，还能从控制台进去改回来。

```bash
# 看当前监听的端口和进程
sudo ss -tulpn

# 看 SSH 服务实际生效的端口
sudo sshd -T | grep -i '^port '
```

如果 SSH 不是 22 端口，后面放行时要把端口号换成你自己的。

## 二、防火墙：ufw 与 firewalld

顺序很重要：**先放行 SSH，再启用防火墙**。反过来做，当前连接可能立刻断开。

### Ubuntu / Debian：ufw

```bash
sudo ufw status verbose

# SSH 是默认 22 端口时
sudo ufw allow ssh
# SSH 改过端口时，例如 2222
sudo ufw allow 2222/tcp

sudo ufw default deny incoming
sudo ufw default allow outgoing

# 要对外提供网站时再放行
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# 启用前再看一遍将要生效的规则
sudo ufw show added
sudo ufw enable
sudo ufw status verbose
```

只允许自己的 IP 连接 SSH：

```bash
sudo ufw allow proto tcp from 你的公网IP to any port 22
```

家庭宽带的公网 IP 可能会变。限制来源之前，确认自己 IP 变了以后还能从控制台登录。

### AlmaLinux 等系统：firewalld

```bash
sudo firewall-cmd --list-all
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

### 用了 Docker 要多留意

Docker 发布端口时可能绕过 ufw 的规则。写下 `-p 8080:8080` 时，Docker 默认在所有网卡上发布端口，并在流量进入 ufw 主要使用的 INPUT 链之前，经 FORWARD 链转发进容器。所以 `ufw deny 8080` 往往挡不住已经发布出去的容器端口。

常见处理按场景选：

- 前面有 Nginx 或 Caddy 时，把端口绑到本机：`"127.0.0.1:8080:80"`。公网只走 80/443。
- 数据库和 Redis 这类只给同机应用用的容器，可以不写 `ports`，放在同一个自定义网络里用服务名互访。
- 确实必须对公网暴露非 HTTP 端口、又只允许指定来源时，再在 Docker 预留的 `DOCKER-USER` 链里按来源限制。

不要为了省事在 `/etc/docker/daemon.json` 里加 `"iptables": false`。Docker 官方文档不推荐这样做，容器联网和端口转发容易一起坏掉。

延伸阅读：

- [VPS 防火墙入门：ufw 和 firewalld 怎么配置，先放行 SSH 再启用](https://vpslu.com/reviews/vps-firewall-ufw-firewalld-guide-2026-12.html)
- [Docker 暴露端口绕过 UFW 怎么办：127.0.0.1 绑定、DOCKER-USER 链与容器网络安全实战](https://vpslu.com/reviews/vps-docker-ufw-port-security-guide-2026-12.html)

## 三、SSH 密钥登录与 fail2ban

### 换成 Ed25519 密钥，再关密码登录

在自己的电脑上生成密钥，不要在不信任的机器上生成：

```bash
ssh-keygen -t ed25519 -C "my-vps-2026"
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@你的服务器IP
```

服务器上的权限不对时，密钥登录会失败：

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**先开一个新窗口**，确认密钥能登录，原来的窗口不要关：

```bash
ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes root@你的服务器IP
```

确认之后，再用单独的配置文件关闭密码登录：

```bash
cat <<'EOF' | sudo tee /etc/ssh/sshd_config.d/01-key-only.conf
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
EOF

sudo sshd -t
sudo sshd -T | grep -E "^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) "
sudo systemctl reload ssh 2>/dev/null || sudo systemctl reload sshd
```

重载后再开一个新窗口测试。新窗口登录失败时，用还没断开的旧窗口把配置改回去。

延伸阅读：[VPS 配置 SSH 密钥登录教程：Ed25519 密钥、禁用密码与 sshd -t 验证防锁死](https://vpslu.com/reviews/vps-ssh-key-login-security-guide-2026-12.html)

### fail2ban：减少 SSH 暴力尝试

fail2ban 是加分项，不能代替密钥登录。不要直接改 `jail.conf`，用单独的文件覆盖：

```bash
sudo apt update
sudo apt install -y fail2ban python3-systemd

cat <<'EOF' | sudo tee /etc/fail2ban/jail.d/sshd.local
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1
bantime = 1h
findtime = 10m
maxretry = 5

[sshd]
enabled = true
backend = systemd
EOF

sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

自己被误封时，从服务商控制台登录，再用 `fail2ban-client` 解封对应 IP。

延伸阅读：[VPS 配置 Fail2ban 防 SSH 暴力破解教程](https://vpslu.com/reviews/vps-fail2ban-ssh-protection-guide-2026-12.html)

## 四、端口不通：ss、curl、dig、mtr

由内向外查：先看进程有没有在听，再看本机能否访问，然后看公网和 DNS，最后才看路上的丢包。

```bash
# 1. 进程有没有监听，绑在哪个地址
sudo ss -tulpn
sudo ss -tulpn | grep -E ':80\b|:443\b|:8080\b'

# 2. 在 VPS 本机测回环
curl -Iv http://127.0.0.1:8080

# 带 Host 头，排查 Nginx 虚拟主机
curl -Iv -H "Host: example.com" http://127.0.0.1:80

# 绕过本地 DNS，把域名指到指定公网 IP，测 HTTPS 和证书
curl -Iv --resolve example.com:443:你的公网IP https://example.com

# 3. 域名解析有没有指对
dig +short example.com A
dig +short example.com AAAA
dig @1.1.1.1 example.com A +noall +answer

# 4. 看路由。中间某一跳丢包、但最后一跳正常，不一定是故障
mtr -rwc 20 你的VPS公网IP
sudo mtr -rwc 20 -T -P 443 你的VPS公网IP
```

本机 `curl` 通、公网不通，优先查防火墙和监听地址是不是只绑了 `127.0.0.1`。进程监听在 `127.0.0.1` 时，外网本来就连不进来。

延伸阅读：[VPS 端口不通怎么排查：ss、curl、dig 与 mtr](https://vpslu.com/reviews/vps-network-port-troubleshooting-guide-2026-12.html)

测速、回程路由和 IP 质量不是同一件事。常用脚本和各自看什么，见 [VPS 测速、回程路由与 IP 质量检测常用脚本速查：NextTrace、YABS、融合怪和 IPQuality](https://vpslu.com/reviews/vps-speedtest-route-ip-quality-scripts-2026-12.html)。

## 五、Nginx 反向代理与免费 HTTPS

动手前确认三件事：域名已经解析到这台 VPS，80 / 443 已放行，后端程序在本机端口上运行。

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3001;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/app.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

sudo apt update
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d app.example.com

# 确认自动续期
sudo systemctl status certbot.timer
sudo certbot renew --dry-run
```

`nginx -t` 不通过时不要 reload。证书大约 90 天有效，续期检查失败要尽早处理。

延伸阅读：

- [VPS Nginx 反向代理教程：配置域名代理本机端口与 Certbot 申请免费 HTTPS](https://vpslu.com/reviews/vps-nginx-reverse-proxy-https-guide-2026-12.html)
- [域名怎么解析到 VPS，并配好 HTTPS](https://vpslu.com/reviews/domain-to-vps-dns-https-guide-2026-12.html)
- [Caddy 反向代理与自动 HTTPS 入门：Caddyfile 转到本机端口，证书自动申请和续期](https://vpslu.com/reviews/vps-caddy-reverse-proxy-https-guide-2026-12.html)

### 多个二级域名时：acme.sh 用 DNS 验证签泛域名证书

HTTP 验证不能签发 `*.example.com`，而且要求 80 端口能被证书机构访问。一台机器挂了多个二级域名，或者服务没有开放 80 端口时，可以用 acme.sh 配合 Cloudflare DNS API 做 DNS 验证。

Cloudflare 里不要用 Global API Key。建一个只允许编辑指定域名 DNS 的 API Token。如果这个 Token 只授权了单个域名、又没有 Zone Read 权限，还要记下该域名的 Zone ID。

```bash
curl https://get.acme.sh | sh -s email=你的邮箱@example.com
~/.acme.sh/acme.sh --set-default-ca --server letsencrypt

export CF_Token="你的Cloudflare_API_Token"
# 仅授权单域名且没有 Zone Read 时再导出：
# export CF_Zone_ID="你的Zone_ID"

~/.acme.sh/acme.sh --issue --dns dns_cf -d example.com -d '*.example.com'
```

`*.example.com` 只覆盖一级子域名，例如 `api.example.com`，不能覆盖 `a.b.example.com`，也不自动包含根域名 `example.com`，所以两个名字要一起写。

不要让 Nginx 直接引用 `~/.acme.sh/` 里的内部文件。用 `--install-cert` 复制到固定目录，并写上续期后的重载命令：

```bash
sudo mkdir -p /etc/nginx/ssl/example.com
~/.acme.sh/acme.sh --install-cert -d example.com --ecc \
  --key-file /etc/nginx/ssl/example.com/privkey.pem \
  --fullchain-file /etc/nginx/ssl/example.com/fullchain.pem \
  --reloadcmd "systemctl reload nginx"
```

之后在站点配置里指向这两个文件。用 `crontab -l` 确认有每天运行的 `acme.sh --cron`。如果 acme.sh 装在普通用户下，重载 Nginx 需要相应权限，否则续期成功了证书也不会被加载。

延伸阅读：[acme.sh 申请免费泛域名 HTTPS 证书指南：Cloudflare DNS API 自动验证与续期](https://vpslu.com/reviews/vps-acmesh-wildcard-ssl-dns-guide-2026-12.html)

## 六、Docker 与 Docker Compose

先确认虚拟化类型。部分容器型 VPS 不适合再跑 Docker。

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
docker compose version
```

安装后马上配置日志轮转，避免容器日志把磁盘写满：

```bash
cat <<'EOF' | sudo tee /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF
sudo systemctl restart docker
```

小内存机器给容器加上限，并且只把端口发布到本机：

```yaml
services:
  app:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:80"
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 256M
```

延伸阅读：

- [VPS 安装 Docker 与 Docker Compose 教程：日志轮转、内存限制与小内存避坑](https://vpslu.com/reviews/vps-docker-compose-beginner-guide-2026-12.html)
- [VPS 磁盘满了怎么清理](https://vpslu.com/reviews/vps-disk-full-cleanup-guide-2026-12.html)

## 七、Tailscale 组网

把电脑、手机和 VPS 放进同一个私有网络后，管理后台和数据库可以不暴露到公网。

```bash
# 安装完成后登录
sudo tailscale up

tailscale ip
tailscale status

# 用 Tailscale 地址登录，不必把 SSH 对公网敞开
ssh root@VPS的Tailscale地址
```

服务器上的节点密钥如果会过期，到期后这台机器会掉线。需要长期在线时，在管理后台关闭这台机器的密钥过期，或按官方说明处理。

子网路由和出口节点按需再开：

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

# 示例网段，换成 VPS 所在的实际私有网段
sudo tailscale set --advertise-routes=192.0.2.0/24
sudo tailscale set --advertise-exit-node
```

宣告路由之后，还要在 Tailscale 管理后台批准这条路由，其他设备才能用。

延伸阅读：[VPS 用 Tailscale 组网入门：安装登录、MagicDNS、子网路由与出口节点](https://vpslu.com/reviews/vps-tailscale-mesh-vpn-guide-2026-12.html)

## 八、MariaDB、PostgreSQL 与 Redis 安全初始化

两套数据库都一样：网站程序用单独的业务用户，不要把超级用户交给程序；只给本机程序用时，不要把数据库端口放到公网。

### MariaDB

```bash
sudo apt update
sudo apt install mariadb-server
sudo systemctl status mariadb

# 默认 root 走 unix_socket，本机用系统 root 进入时通常不用数据库密码
sudo mariadb
sudo mariadb-secure-installation
```

安全初始化会逐项询问：是否设置 root 密码、删除可从外部访问的 root、删除匿名用户、删除 test 库。按提示阅读后再回答。

很多软件包默认把 `bind-address` 设为 `127.0.0.1`。只给本机用时保持这样，不要把 3306 对所有地址放行。

```sql
CREATE DATABASE appdb CHARACTER SET utf8mb4;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY '换成你自己的强密码';
GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
```

```bash
mariadb -u appuser -p appdb
sudo mariadb-dump --all-databases > all_databases.sql
```

延伸阅读：[VPS 安装 MariaDB 教程：安全初始化、本机监听、建库用户与备份](https://vpslu.com/reviews/vps-mariadb-install-secure-guide-2026-12.html)

### PostgreSQL

```bash
sudo apt update
sudo apt install postgresql
sudo systemctl status postgresql

# 用 postgres 系统用户进入，本机 peer 认证通常不需要先设数据库密码
sudo -u postgres psql
```

`listen_addresses` 默认是 `localhost`，只接受本机连接，默认端口 5432。确实需要远程连接时，再改监听地址，并同时限制 `pg_hba.conf` 和防火墙来源。

```sql
CREATE ROLE appuser WITH LOGIN PASSWORD '换成你自己的强密码';
CREATE DATABASE appdb OWNER appuser;
```

```bash
sudo -u postgres pg_dump appdb > appdb.sql
sudo -u postgres psql -X appdb < appdb.sql
```

改库之前先导出一份。密码认证优先用 `scram-sha-256`，不要再依赖已弃用的 MD5。

延伸阅读：[VPS 安装 PostgreSQL 教程：sudo -u postgres psql、listen_addresses、建库用户与 pg_dump 备份](https://vpslu.com/reviews/vps-postgresql-install-secure-guide-2026-12.html)

### Redis

Redis 同样优先只给本机用：保持监听本机地址，不要关闭保护模式，需要认证时再设置密码，避免 6379 对公网开放。

延伸阅读：[VPS 安装 Redis 与安全加固入门：只监听本机，保持保护模式并设置密码](https://vpslu.com/reviews/vps-redis-install-secure-guide-2026-12.html)

## 九、Cloudflare 隐藏源站 IP

把网站的 DNS 记录设为代理（橙色云朵）后，访客看到的是 Cloudflare 的地址。源站如果仍然接受任意来源的访问，别人知道真实 IP 后仍可绕过 Cloudflare 直连。

按这个顺序检查：

1. 网站相关记录保持代理状态。仅 DNS 的记录不会隐藏里面的地址。
2. 检查 SPF、TXT、未开代理的子域名。邮件和网站在同一台机器时，退信可能暴露邮件服务器 IP。接入前的历史解析里也可能还留着旧 IP。
3. 源站防火墙只对 80 和 443 放行 [Cloudflare 官方 IP 段](https://www.cloudflare.com/ips/)，IPv6 同样处理。先确认 SSH 已放行。Cloudflare 的 IP 段由多个客户共用，只按来源 IP 过滤属于中等强度。
4. 用 Origin CA 证书加密 Cloudflare 到源站，并配合 Full (strict)。Origin CA 不会发到期通知，长期证书要自己记下到期时间。
5. 需要确认请求来自 Cloudflare 时，再配置 Authenticated Origin Pulls，或改用 Cloudflare Tunnel。只在 Cloudflare 一侧打开 Authenticated Origin Pulls，源站不会自动开始校验证书。

收紧之后，从自己的电脑检查能否直连源站：

```bash
curl -I --resolve example.com:443:你的源站IP https://example.com
```

如果仍然返回网站内容，说明源站还接受直连。

延伸阅读：[Cloudflare 隐藏源站 IP 防打实操：DNS 代理、只放行 Cloudflare IP、Origin CA 与防直连检查](https://vpslu.com/reviews/cloudflare-hide-origin-ip-guide-2026-12.html)

## 十、定时任务、后台常驻与 Swap

### 定时任务：crontab 与 systemd Timer

定时脚本如果跑得比间隔还久，下一次又会叠上来。用 `flock -n` 拿不到锁就直接退出，并记下日志：

```bash
30 3 * * * /usr/bin/flock -n /tmp/site-backup.lock /opt/scripts/backup.sh >> /var/log/site-backup.log 2>&1
```

需要错过时间后补跑、或要看每次执行结果时，systemd Timer 更清楚。服务和定时器分开写：

```ini
# /etc/systemd/system/site-backup.service
[Unit]
Description=Daily site backup

[Service]
Type=oneshot
ExecStart=/opt/scripts/backup.sh
```

```ini
# /etc/systemd/system/site-backup.timer
[Unit]
Description=Run daily site backup at 03:30

[Timer]
OnCalendar=*-*-* 03:30:00
Persistent=true
RandomizedDelaySec=120

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now site-backup.timer
systemctl list-timers --all
```

延伸阅读：[VPS 定时任务教程：Crontab 语法与 systemd Timer 对比、flock 防重入与日志重定向](https://vpslu.com/reviews/vps-cron-systemd-timer-guide-2026-12.html)

### 让程序在后台常驻

自己写的网站或脚本，用 systemd Service 托管，退出后按策略拉起，不要只靠 `nohup` 挂在终端里。

```ini
[Unit]
Description=My Web App Service
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=www-data
Group=www-data
WorkingDirectory=/opt/myapp
EnvironmentFile=-/opt/myapp/.env
ExecStart=/opt/myapp/myapp --port 8080
Restart=on-failure
RestartSec=5
StartLimitIntervalSec=60
StartLimitBurst=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp.service
sudo systemctl status myapp.service

sudo journalctl -u myapp.service -n 100 --no-pager
sudo journalctl -u myapp.service --since "1 hour ago" -p err
```

延伸阅读：[VPS 后台运行教程：systemd Service 单元配置、Restart=on-failure 自动重启与 journalctl 查日志](https://vpslu.com/reviews/vps-systemd-service-daemon-guide-2026-12.html)

### 内存不够时加 Swap

Swap 只能当缓冲，不能代替加内存。先看现在有没有：

```bash
free -h
swapon --show
```

没有的话，可以加一个 Swap 文件（示例为 1 GiB，按磁盘余量调整）：

```bash
sudo dd if=/dev/zero of=/swapfile bs=1MiB count=1024
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

要开机后仍然生效，在 `/etc/fstab` 加一行。改之前先备份原文件，写错可能影响开机：

```
/swapfile none swap sw 0 0
```

`swappiness` 的常见默认值是 60。一般用途的 VPS 保持默认即可，没有一个对所有机器都最优的数字。

延伸阅读：[VPS 内存不够怎么办：Swap 是什么、怎么添加 Swap 文件与 swappiness 说明](https://vpslu.com/reviews/vps-swap-memory-guide-2026-12.html)

## 十一、异地备份与换机迁移

快照和备份不是一回事。快照多半留在同一台机器或同一存储上，备份应按计划另存一份到别处。比较稳妥的是：改配置前打快照，日常再用异地备份兜底。

延伸阅读：

- [VPS 快照和备份有什么区别：保留时间、单文件恢复与异地备份怎么选](https://vpslu.com/reviews/vps-snapshot-vs-backup-guide-2026-12.html)
- [VPS 有自动备份吗？共享主机与 VPS 备份责任区别](https://vpslu.com/reviews/vps-backup-responsibility-guide-2026-12.html)

### rclone 同步到对象存储

`copy` 只复制，不会删目标端多出来的文件；`sync` 会让目标端和源端一致，目标端多出来的文件会被删掉。用 `sync` 时加上 `--backup-dir`，被覆盖或删除的文件先挪到归档目录。正式跑之前先 `--dry-run`。

```bash
rclone lsd r2:

rclone sync /var/www/uploads r2:vps-backups/uploads-current \
  --backup-dir "r2:vps-backups/uploads-archive/$(date +%F)" \
  --dry-run -v
```

确认列表无误后，再去掉 `--dry-run`。对象存储凭证按最小权限配置，不要把能删整个账号的密钥放进定时任务。

延伸阅读：[VPS 异地备份教程：rclone copy 与 sync 区别、Cloudflare R2 对象存储对接及 --backup-dir 防误删](https://vpslu.com/reviews/vps-rclone-offsite-backup-guide-2026-12.html)

### restic：客户端加密的增量备份

rclone 适合把已经打包好的文件同步到对象存储。如果还希望备份在客户端加密、按数据块增量去重，并按天、周、月清理旧快照，可以用 restic。它能直接对接 S3 兼容接口，例如 Cloudflare R2 或 Backblaze B2。

仓库密码就是解密密钥。丢了以后，对象存储里的文件还在也恢复不了，要另外存进密码管理器。密钥和仓库密码不要明文写进 crontab，放进仅 root 可读的环境文件，权限设为 600。

```bash
sudo apt update && sudo apt install -y restic
sudo chmod 600 /root/.restic-env
```

环境文件里放 `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`RESTIC_REPOSITORY` 和 `RESTIC_PASSWORD`。R2 的仓库地址形如 `s3:https://你的ACCOUNT_ID.r2.cloudflarestorage.com/你的BUCKET名`。

```bash
source /root/.restic-env
restic init

# 数据库先导出，再和网站目录、配置一起备份
restic backup /var/www /etc/nginx /var/backups/db.sql --exclude="*.log"

restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 3 --prune
restic restore latest --target /tmp/restore-test --include /etc/nginx
```

只备份不清理，历史快照会把免费存储额度慢慢用完。定时任务用 `flock` 防止上一次还没结束又叠跑一次。备份做完后，至少恢复一次到临时目录，确认密码和流程都可用。

延伸阅读：[VPS 用 restic 自动加密增量备份到 Cloudflare R2 / Backblaze B2 指南](https://vpslu.com/reviews/vps-restic-encrypted-backup-r2-b2-2026-12.html)

### 用 rsync 换机

提前把域名 DNS 的 TTL 调低。新机先装好同样的运行环境，并配好到旧机的 SSH。业务还在跑时先做一次全量预同步，停写之后再做最终增量。带 `--delete` 之前，先用 `-n`（`--dry-run`）看会删哪些文件。

```bash
rsync -avzP --bwlimit=5000 -e "ssh -p 22" \
  root@旧机IP:/opt/apps/ /opt/apps/

rsync -avzPn --delete -e "ssh -p 22" \
  root@旧机IP:/opt/apps/ /opt/apps/
```

切换 DNS 之后，旧机保留 3～7 天再退订或重装，方便回退。

延伸阅读：[VPS 迁移教程：rsync -avzP 增量同步、--bwlimit 限速、--dry-run 演练与 DNS 切换](https://vpslu.com/reviews/vps-rsync-server-migration-guide-2026-12.html)

## 十二、选机避坑与免费资源

买机器之前，先对预算、续费价、退款和 IP 能不能换。免费档适合试用和小站，不等于可以长期当生产服务器。

| 想看什么 | 入口 |
|---|---|
| 按预算选配置 | [按预算选 VPS](https://vpslu.com/reviews/vps-budget-guide-2026.html) |
| 按用途挑年底年付 | [2026 年底低价年付 VPS 分场景选机对比](https://vpslu.com/reviews/budget-annual-vps-buying-guide-2026-12.html) |
| 年付价格和续费坑 | [VPS 年付避坑](https://vpslu.com/reviews/vps-annual-plan-pitfalls-guide.html) |
| 新手第一次买和登录 | [VPS 新手入门清单](https://vpslu.com/reviews/vps-beginner-checklist-guide.html) |
| 免费 VPS | [2026 年 12 月免费 VPS 大全](https://vpslu.com/yangmao/free-vps-roundup-2026-12.html) |
| 免费云、CDN、边缘额度 | [免费云、CDN、边缘额度汇总](https://vpslu.com/yangmao/free-cloud-cdn-edge-roundup.html) |
| 免费虚拟主机 | [免费虚拟主机合集](https://vpslu.com/yangmao/free-web-hosting-collection-2026.html) |
| 免费 AI 额度 | [免费 AI 额度汇总](https://vpslu.com/yangmao/free-ai-credits-roundup.html) |
| 静态站免费托管对比 | [Cloudflare Pages、Vercel、Netlify 免费档对比](https://vpslu.com/yangmao/cloudflare-pages-vs-vercel-vs-netlify-free-2026.html) |
| GitHub Pages 与 Cloudflare Pages | [GitHub Pages 与 Cloudflare Pages 免费建站对比](https://vpslu.com/yangmao/github-pages-vs-cloudflare-pages-free-2026.html) |

静态站免费档的差别，按 2026-12-25 核对的官方页面：

- Cloudflare Pages 免费档：静态资源请求免费且不限量，每月 500 次构建。
- Vercel Hobby：每月 100 GB 流量，但服务条款限定个人或非商业用途。
- Netlify Free：每月 300 积分，部署、流量和请求共用，用完后项目暂停。

回国线路和免费云的另一份目录见 [vps-china-routes-and-free-cloud](https://github.com/zsansan4/vps-china-routes-and-free-cloud)。

## 说明

- 维护者同时维护 [VPS录](https://vpslu.com/)。上面的延伸阅读是站内教程，不是某一家服务商的下单链接。
- 命令里的域名、IP、库名和密码都是示例，换成你自己的。
- 发现问题欢迎提 Issue。
