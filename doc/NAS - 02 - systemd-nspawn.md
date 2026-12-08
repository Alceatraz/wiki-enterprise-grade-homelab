# systemd-container nspawn：不被平台绑架的容器化方案

先用一段 systemd-unit 来展示 nspawn 的强大

```ini
[Unit]
After=sys-subsystem-net-devices-br0.device sys-subsystem-net-devices-br1.device
Requires=sys-subsystem-net-devices-br0.device sys-subsystem-net-devices-br1.device
[Install]
WantedBy=multi-user.target
[Service]
User=root
Type=notify
Delegate=yes
KillMode=mixed
TasksMax=infinity
Restart=on-failure
RestartSec=1s
SuccessExitStatus=133
RestartForceExitStatus=133
ExecStopPost=-ip link del v-foobar
ExecStartPre=-ip link del v-foobar
ExecStartPre=ip link add v-foobar type veth peer name x-foobar
ExecStartPre=ip link set v-foobar master br0
ExecStartPre=ip link set v-foobar up
ExecStartPre=ip link set x-foobar up
ExecStart=systemd-nspawn \
  --keep-unit \
  --boot \
  --notify-ready=yes \
  --register=yes \
  --machine=foobar \
  --network-bridge=br0 \
  --network-interface=x-foobar:host1 \
  --bind=/host/foo1 \ 
  --bind=/host/foo2:/inside \ 
  --bind=/host/foo3:/mapped:idmap \ 
  --bind-ro=/host/foo4:/inside/readonly \ 
  --directory=/opt/container/foobar/rootfs
```

# 是什么

nspawn 是 systemd 套件中 systemd-container 组件提供的 LXC 风格容器化工具。

# 为什么

你一定遇到以下的某一个问题：

1. GUI 不支持某些设置，必须手改 cfg；手改后的 cfg 又被 GUI 覆盖，导致不敢重启、不敢改。
2. 高层封装的 GUI 工具因取舍产生奇怪设计，看不懂它做什么，只能查文档甚至问论坛。
3. 各家系统基于自己的 GUI 设计不同逻辑，得学习各家设计，操作还不一样。
4. 系统灾难性损坏后，Docker 的 overlay 难以救援；机器死了连 docker 命令都用不了。
5. 系统灾难性损坏后，各家 NAS 的文件散落一地，不知道哪些有用。
6. 各家系统为了留住用户故意设计不通用工具，应用逻辑不同，完全无法跨平台无感迁移。

相对于以上又笨又蠢还坏的东西 systemd-container 拥有以下绝对优势：

## 无心智负担

nspawn 的所有选项都可以以参数形式传递，而且参数所见即所得。不存在上面的 1/2/3 问题。

```ini
systemd-nspawn --keep-unit \
  --boot \
  --machine=demo \
  --network-bridge=xxxxxx \
  --directory=/opt/demo/rootfs 
```

## 无平台绑定

作为 systemd 套件的一部分，任何正常 Linux 发行版都内置了软件包。不存在 Docker 的坑爹网络、compose 的套件绑定、品牌 NAS 的操作限制。

- Docker 不支持网桥，要么忍着 Docker 的烂 NAT，要么 macvlan 在交换机里绕圈，要么上 K8s 通过 LB 解决。
- TrueNAS 的 AppChart 以前基于 k3s+Helm 还有通用性，24.10 换成 compose 后彻底锁死。
- 品牌 NAS 把整个控制台做成苹果风味网页，完全没有可迁移性。

故不存在 4 问题。

## 无管理门槛

nspawn 不引入抽象层。

- 无性能开销。比如 PVE 的 LXC 默认只能使用 qcow 虚拟磁盘，改成 rootfs 需要手动改配置文件。
- 不需要任何转换工具就可以迁移、备份、救援；可以只对特定文件备份，缩减备份体积和耗时、提高备份原子性。
- 可以直接使用自家 systemd 套件的功能：用 systemd unit 实现后台启动、服务依赖、日志查询；用 systemd-network 配置容器内网络，不需要 iproute2 那样写命令，也不需要逆天 nmcli 的 daemon 常驻。

故不存在 5/6 问题。

# 怎么用

## 前置知识

你必须先了解以下知识：

- rootfs 是什么
- cgroup 是什么
- cgroup 的 UID/GID 映射机制
- 网桥/交换的网络知识
- systemd-run / unit / service 的基础用法

相关资料：

- https://man7.org/linux/man-pages/man1/systemd-nspawn.1.html
- https://man7.org/linux/man-pages/man1/machinectl.1.html
- https://man7.org/linux/man-pages/man5/systemd.network.5.html
- 关于 nspawn 的一些例子：`https://github.com/Jip-Hop/jailmaker`
- linux-container 的社区镜像：`https://jenkins.linuxcontainers.org`

关于本文：

- `--private-users=no` 不安全，只有对程序可信时才可以使用
- 本文基于 Debian 演示，更换了 Proxmox 内核，并安装了 OpenVSwitch
- 本文不解释 uid 、gid 挂载 mapping 等详细内容，高级用途自行查阅官方doc

## 安装配置

```shell
apt install systemd-container
```

是的，没错，就这么简单。

## 简单启动

1. 从 LXC 社区下载最新的 rootfs `https://jenkins.linuxcontainers.org/view/Images/job/image-debian/lastStableBuild/architecture=amd64,release=bookworm,variant=default/`
2. 执行以下命令启动一个最简单的 nspawn 容器，启动完成后会进入容器 shell。

```shell
systemd-nspawn \
  --directory=/opt/nspawn/demo
```

在不指定 `--boot` 参数时，会自动在容器中启动 bash，即 PID 1。退出 shell 会导致容器停止。

## 正常启动

正常 Linux 容器是当作虚拟机使用的，而不是 Docker 风格。使用 `--boot` 参数会传递 ARGS 作为 init 的参数，同时也启动 init。启动完成后会进入容器 login。

```shell
systemd-nspawn \
  --boot \
  --directory=/opt/nspawn/demo
```

因为没有修改密码所以无法登录。按住 `ctrl` 后按三次 `]` 结束 nspawn。

> 注意：按 X + EEE 或者输入 2887 没有用。

## 修改密码

两种方法均可

- 无 `--boot` 参数启动后直接 `passwd` 修改。
- rootfs 的优势在于外部可以直接修改内部文件，例如修改 `etc/shadow` 文件。

## 注册启动

systemd-container 还附带另一个工具 `machinectl`。使用 `--register=yes` 将容器注册到 machined，同时可以用 `--machine=` 指定注册名字。

```shell
systemd-nspawn \
  --boot \
  --register=yes \
  --machine=demo \
  --directory=/opt/nspawn/demo
```

- `machinectl` 可列出容器
- `machinectl login demo` 以终端形式链接到容器 tty
- 如果有 init，则可以直接 `machinectl shell demo` 跳过登录

## 服务启动

nspawn 最强大的地方在于和 systemd-unit 的无缝配合。借助 systemd-unit 的极其强大抽象设计，可以组合出各种复杂的容器配置，完全不用理会那些又蠢又笨的 gui。

```ini
[Unit]
After=sys-subsystem-net-devices-br0.device
Requires=sys-subsystem-net-devices-br0.device
[Install]
WantedBy=multi-user.target
[Service]
User=root
Type=notify
Delegate=yes
KillMode=mixed
TasksMax=infinity
Restart=on-failure
RestartSec=1s
SuccessExitStatus=133
RestartForceExitStatus=133
ExecStart=systemd-nspawn \
  --keep-unit \
  --boot \
  --notify-ready=yes \
  --register=yes \
  --machine=demo \
  --network-bridge=br0 \
  --directory=/opt/nspawn/demo
```

## 连接网络

使用参数 `--network-bridge=br0`。nspawn 网桥模式会生成一块虚拟网卡，容器内名字叫 `host0`（除非手动指定）。`host0` 的对端则是在主机系统创建一块虚拟网卡并接入 `br0` 网桥。

linux-container 社区提供的镜像使用 systemd-network 配置网络。修改 `/etc/systemd/network/80-container-host0.network`。

```ini
[Match]
Name=host0

[Network]
Address=10.0.0.10/8
Gateway=10.0.0.1
```

## 映射目录

使用 `--bind` 和 `--bind-ro` 可以方便地将主机目录穿透进容器。此处涉及 UID/GID 映射，参考官方 man 文档以实现复杂权限。注意：此处未使用 `--private-users`，此时容器不会隔离 UID/GID，这是一个安全风险。

```shell
 --bind-ro=/opt/acme:/nginx/cert
 --bind=/opt/nginx:/nginx
 --bind=/host-folder:/in-contianer
```
