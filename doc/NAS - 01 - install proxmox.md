# ProxmoxVE on Debian ：完全自定义的 PVE 体验

PVE的官方 installer 安装过程不能修改任何东西：只能用 LVM 而且除了 swap 没有任何可自定义的参数。但是 ProxmoxVE 支持基于 Debian 的手动安装，而且是官方支持的[标准操作](`https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie`)

# Step 0 - Debian

使用 debian-netinst 镜像专家安装一个最简单的 Debian 系统。安装过程不要添加任何软件包，登录后按照个人喜好安装基础软件，比如ssh (openssh-server)、vim、lrzsz等。

# Step 1 - Proxmox Repo

1. 下载 gpg 签名

```shell
curl -fsSL https://enterprise.proxmox.com/debian/proxmox-release-bookworm.gpg | /etc/apt/trusted.gpg.d/proxmox-release-bookworm.gpg
```

2. 添加软件源

此处使用了科大镜像站

```text
deb https://mirrors.ustc.edu.cn/proxmox/debian/pve trixie pve-no-subscription
```

3. 刷新并升级

```shell
apt update
apt full-upgrade
```

# Step 2 - PVE 内核

```shell
apt install -y proxmox-default-kernel
apt remove -y os-prober
apt remove -y linux-image-amd64 'linux-image-6.12*'
update-grub
systemctl reboot
```

如果你只需要内核，到此步骤即可结束

# Step 3 - 配置网络

```shell
apt install bridge-utils openvswitch-switch
```

```text
auto lo
iface lo inet loopback

auto eno1
iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
  address 10.0.0.5/8
  gateway 10.0.0.1
  bridge-ports eno1
```

```text
auto lo
iface lo inet loopback

auto eno1
iface eno1 inet manual
  ovs_type OVSPort
  ovs_bridge vmbr0

auto vmbr0
iface vmbr0 inet static
  ovs_type OVSBridge
  ovs_ports eno1
  address 10.0.0.5/8
  gateway 10.0.0.1
```

如果你只是需要 Proxmox 提供的 OVS，到此步骤即可结束。

# Step 4 - 安装本体

1. 检查自己的hostname
2. 修改`/etc/hosts`使主机名和本机ip一致可解析，用 `hostname --ip-address xxx` 测试
3. 安装系统

```shell
apt install postfix open-iscsi chrony
apt install proxmox-ve
```

# Step 5 - 国内镜像

> 命令为摘抄, 如果未来发生变更也不会更新, 自行按照镜像站说明操作

1. 更换 LXC-CT 源

```shell
sed -i.bak 's|http://download.proxmox.com|https://mirrors.ustc.edu.cn/proxmox|g' /usr/share/perl5/PVE/APLInfo.pm
systemctl restart pvedaemon
```

2. 更换 Ceph 源

```shell
if [ -f /etc/apt/sources.list.d/ceph.list ]; then
  CEPH_CODENAME=$(ceph -v | grep ceph | awk '{print $(NF-1)}')
  source /etc/os-release
  echo "deb https://mirrors.ustc.edu.cn/proxmox/debian/ceph-$CEPH_CODENAME $VERSION_CODENAME no-subscription" > /etc/apt/sources.list.d/ceph.list
fi
```
