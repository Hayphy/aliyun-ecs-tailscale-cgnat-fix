# 阿里云 ECS 上 Tailscale 导致 apt 内网源超时的排查与修复

## 背景

阿里云 ECS 默认会使用一组 `100.100.x.x` 地址访问云厂商基础服务，例如：

- 内网镜像源：`mirrors.cloud.aliyuncs.com`
- VPC DNS：`100.100.2.136`、`100.100.2.138`
- 元数据服务：`100.100.100.200`

Tailscale 默认使用 `100.64.0.0/10` 作为 tailnet 地址段。这个地址段包含 `100.100.0.0/16`，因此在阿里云 ECS 上同时启用 Tailscale 时，可能会出现地址段冲突。

典型表现是执行 `apt update` 时卡在：

```text
Connecting to mirrors.cloud.aliyuncs.com (100.100.2.148)
```

随后超时失败。

## 现象

在杭州 ECS 上可以看到域名解析正常：

```bash
getent hosts mirrors.cloud.aliyuncs.com
```

输出类似：

```text
100.100.2.148   mirrors.cloud.aliyuncs.com
```

但 HTTP 连接超时：

```bash
curl -4 -I --connect-timeout 5 --max-time 8 http://mirrors.cloud.aliyuncs.com/
```

同时阿里云 DNS 和元数据服务也可能超时：

```bash
dig +short @100.100.2.136 mirrors.cloud.aliyuncs.com A
curl -4 -I --connect-timeout 5 --max-time 8 http://100.100.100.200/latest/meta-data/
```

如果这些命令都超时，说明问题通常不是 apt 源坏了，也不是域名解析不到，而是到阿里云 `100.100.x.x` 基础服务的返回包被本机网络规则拦截。

## 根因

Tailscale 会创建 `ts-input` 防火墙链，并加入类似规则：

```bash
iptables -S ts-input
```

可能看到：

```text
-A ts-input -s 100.64.0.0/10 ! -i tailscale0 -j DROP
```

这条规则的含义是：如果源地址来自 `100.64.0.0/10`，但流量不是从 `tailscale0` 进入，就丢弃。

阿里云基础服务地址也在这个范围内：

```text
100.100.2.148    mirrors.cloud.aliyuncs.com
100.100.2.136    阿里云 VPC DNS
100.100.2.138    阿里云 VPC DNS
100.100.100.200  阿里云元数据服务
```

因此请求从 `eth0` 发出后，返回包源地址是 `100.100.x.x`，进入接口也是 `eth0`。Tailscale 的保护规则会把这些返回包当作非 Tailscale 接口上的 CGNAT 流量丢弃，最终表现为 apt、DNS、metadata 全部超时。

## 快速验证

检查路由：

```bash
ip route get 100.100.2.148
ip route get 100.100.2.136
ip route get 100.100.100.200
```

正常情况下，这些地址应该走 ECS 的主网卡，例如：

```text
100.100.2.148 via 172.x.x.x dev eth0 src 172.x.x.x
```

检查 Tailscale 防火墙规则：

```bash
iptables -S ts-input
```

如果存在下面这条规则，并且没有更靠前的阿里云例外规则，就可能触发问题：

```text
-A ts-input -s 100.64.0.0/10 ! -i tailscale0 -j DROP
```

## 临时修复

先插入一条例外规则，放行从 ECS 主网卡进入的阿里云基础服务返回包：

```bash
sudo iptables -I ts-input 3 -i eth0 -s 100.100.0.0/16 -j ACCEPT
```

如果你的主网卡不是 `eth0`，先用下面命令确认：

```bash
ip route get 100.100.2.148
```

把命令里的 `eth0` 替换成实际接口名。

验证：

```bash
curl -4 -I --connect-timeout 5 --max-time 8 http://mirrors.cloud.aliyuncs.com/ubuntu/dists/noble/InRelease
dig +short @100.100.2.136 mirrors.cloud.aliyuncs.com A
sudo apt update
```

如果恢复正常，说明根因就是 Tailscale 的 `100.64.0.0/10` DROP 规则误伤了阿里云内网服务。

## 持久化修复

Tailscale 重启后可能会重建防火墙链，所以只手工执行一次 `iptables -I` 不够。可以用一个小脚本和 systemd 服务持久化修复。

### 1. 创建脚本

创建 `/usr/local/sbin/aliyun-tailscale-fix`：

```sh
#!/bin/sh
set -eu

CHAIN=ts-input
IFACE=eth0
CIDR=100.100.0.0/16

i=0
while ! iptables -nL "$CHAIN" >/dev/null 2>&1; do
	i=$((i + 1))
	if [ "$i" -ge 20 ]; then
		exit 0
	fi
	sleep 0.5
done

if ! iptables -C "$CHAIN" -i "$IFACE" -s "$CIDR" -j ACCEPT 2>/dev/null; then
	iptables -I "$CHAIN" 3 -i "$IFACE" -s "$CIDR" -j ACCEPT
fi
```

赋予执行权限：

```bash
sudo chmod 755 /usr/local/sbin/aliyun-tailscale-fix
```

如果 ECS 主网卡不是 `eth0`，修改脚本中的 `IFACE`。

### 2. 创建独立 systemd 服务

创建 `/etc/systemd/system/aliyun-tailscale-fix.service`：

```ini
[Unit]
Description=Allow Aliyun infrastructure addresses before Tailscale CGNAT drop
After=network-online.target tailscaled.service
Wants=network-online.target
Requires=tailscaled.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/aliyun-tailscale-fix
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

启用服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now aliyun-tailscale-fix.service
```

### 3. 给 tailscaled 增加启动后钩子

创建目录：

```bash
sudo mkdir -p /etc/systemd/system/tailscaled.service.d
```

创建 `/etc/systemd/system/tailscaled.service.d/aliyun-cgnat.conf`：

```ini
[Service]
ExecStartPost=/usr/local/sbin/aliyun-tailscale-fix
```

重新加载 systemd：

```bash
sudo systemctl daemon-reload
```

这样无论机器重启，还是 `tailscaled` 单独重启，都会重新应用阿里云例外规则。

## 恢复 systemd-resolved

有些绕过方案会把 `/etc/resolv.conf` 改成普通文件，并加 immutable 标志：

```bash
lsattr /etc/resolv.conf
```

如果看到 `i` 标志，例如：

```text
----i---------e------- /etc/resolv.conf
```

说明该文件被锁定，系统无法恢复 DHCP 下发的阿里云 DNS。

在使用 `systemd-resolved` 的 Ubuntu 系统上，建议恢复 stub 链接：

```bash
sudo chattr -i /etc/resolv.conf
sudo rm -f /etc/resolv.conf
sudo ln -s /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

确认状态：

```bash
resolvectl status
```

期望看到：

```text
resolv.conf mode: stub

Link 2 (eth0)
    DNS Servers: 100.100.2.136 100.100.2.138
```

如果你的系统没有使用 `systemd-resolved`，不要照搬这一节，应该按发行版当前 DNS 管理方式恢复。

## 最终验证

检查规则顺序：

```bash
iptables -S ts-input
```

期望阿里云例外规则排在 Tailscale DROP 规则之前：

```text
-A ts-input -s 100.100.0.0/16 -i eth0 -j ACCEPT
-A ts-input -s 100.64.0.0/10 ! -i tailscale0 -j DROP
```

检查 DNS：

```bash
resolvectl query mirrors.cloud.aliyuncs.com
```

期望类似：

```text
mirrors.cloud.aliyuncs.com: 100.100.2.148 -- link: eth0
```

检查 apt：

```bash
sudo apt update
```

期望可以正常访问：

```text
Hit:1 http://mirrors.cloud.aliyuncs.com/ubuntu noble InRelease
```

## 回滚

如果需要撤销这个方案：

```bash
sudo systemctl disable --now aliyun-tailscale-fix.service
sudo rm -f /etc/systemd/system/aliyun-tailscale-fix.service
sudo rm -f /etc/systemd/system/tailscaled.service.d/aliyun-cgnat.conf
sudo rm -f /usr/local/sbin/aliyun-tailscale-fix
sudo systemctl daemon-reload
```

删除当前运行中的 iptables 规则：

```bash
sudo iptables -D ts-input -i eth0 -s 100.100.0.0/16 -j ACCEPT
```

如果接口名不是 `eth0`，替换成实际接口名。

## 说明

这个方案没有关闭 Tailscale 的 netfilter 保护，也没有把整个 `100.64.0.0/10` 放行。它只给阿里云常用基础服务所在的 `100.100.0.0/16` 加例外，风险边界比直接禁用 Tailscale 防火墙更小。

如果你的阿里云环境还使用了其他 `100.100.x.x` 之外的内部服务地址，应按实际地址追加更精确的例外规则。
