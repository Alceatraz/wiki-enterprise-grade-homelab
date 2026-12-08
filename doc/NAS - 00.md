# 企业级家庭网络手记

B站专栏有修改次数上限, 此文章最新版见[GitHub](https://github.com/Alceatraz/homedc-cheat-sheet)

---

> **Pro Tips**: 用IDE级别的软件写一个markdown + shell + 配置文件的项目。所有的操作都写好、格式化、归档之后再复制到shell里执行。3个月后你会感谢你自己。

本文基于把企业搬进家里，而不是把家里改成机房。家里没有没有一排排的EMC存储、没有异地三中心、没有7x24待命SOP。最可靠的故障恢复永远是复制粘贴: 最简单的恢复路径就是最强的高可用。

## 系统设计哲学

系统必须满足:

- **可查看，可控制**: 系统配置和状态必须透明可见，可配置可干预。
- **可复现，可验证**: 系统必须幂等，可重建，多环境行为一致，操作结果可预测。
- **可观察，可审计**: 系统必须明确自己的状态，外部或自行干预必须有记录，不能让管理员猜测发生了什么。

# 常见滥用行为

## 滥用橙云

很多人喜欢把服务直接挂上CF-Proxy (橙云)，但是如果网络不通会导致你在内网也无法访问自己的基础设施，而且即使能用延迟也非常高。

## 乱开服务

IPsec WireGuard是先验证。而用 Caddy 把自己服务乱挂在公网上是后验证，那些自托管软件的安全漏洞一个比一个劲爆。 直到FnOS彻底刷新了有史以来安全漏洞的下限: 一个保护文件的NAS能任意文件的任意访问。

## 软路由 / AIO

x86永远不可能比ARM/ASIC的商用设备稳定。即使有Xeon/Epyc的部分型号支持NPU，它本身也是想做成一颗SoC而不是传统通用x86。连折腾佬自己都用All In Boom形容自己，就没什么好说的了。

便宜商用产品大部分没有IPsec兴趣流功能，乱配置会遇到严重的网络僵化。直接用TailNet + 静态路由替代。不支持兴趣流的设备更不可能会支持下一跳探活 (多个tailscale实例通过下一跳探活自动切换)
，然而这么做会导致单点串联，所以必须把TailNet设计成overlay，避免一断全挂。

## Btrfs vs ZFS

MainFrame 的所有操作都是确定性的原子操作，ZFS的摇篮曲告诉它要成为可靠可预测极致稳定的神。ZFS有商业化的TrueNAS、Proxmox，有BSD的原生支持，有复活的illumos，Lustre信任它。那么Btrfs呢？一个都没有，甚至RedHat抛弃他。信任是吝啬的，甚至都不用技术层面讨论。

ZFS是最强大的文件系统。家里不会出现EMC、Weka之类的东西，而且那些专业存储厂商实际上只是重复造了一个又一个轮子，他们最大的作用是SLA赔付而不是有什么突破性的天顶星科技。

ZFS本身的强大也容易造成一种幻视：能修。实际上ZFS如果需要修复那基本上也不用修了，常见的问题基本重启、重挂载、scrub都能解决。等ZFS告诉你发现损坏的时候，你最好有备份。

## 花哨系统

TrueNAS是唯一存储优先的ZFS系统。其它系统全部都有严重的问题：

- Btrfs (OMV)
- 没有版本控制 (QNAP推荐用ext4)
- 垃圾自研封闭池 (群晖 Hybrid Raid)
- 没有成体系的监控备份迁移 (SmartOS)
- 不把ZFS当作一等公民 (unRaid)
- 支持ZFS但是随便装个包 (FnOS)

## Docker vs systemd-nspawn

Docker是一个把所有不该做的事情做全了的灾难：

- 网络既不二层也不三层，host污染主机网络，bridge还有一层nat，还会污染iptables。不支持 linux br，用macVlan/ipVlan导致流量在交换机绕圈
- OverlayFS 全部是散开的hash目录，在系统在灾难性破坏后用LiveCD的80x25终端里看成千上万个sha256手拼rootfs比灾难损坏本身更是彻底的灾难
- Namespace是Linux内核级标准功能，按理说毫无商量余地的东西它都能做出默认不开uid:gid映射的奇怪行为

结论很简单: 能不用就不用。

systemd-nspawn是一个把该做的都做了，不该做的一个都不做的完美替代方案：

- TrueNAS自带：这是最重要的，只读 rootfs 导致不能接受任何魔改方案。
- 支持目录作为rootfs，可以直接原子级备份app数据
- 天生支持网桥，原生支持Linux网络模型，可以加入多个网卡
- 按挂载点可配置的映射模式，存储映射极其灵活
- 所有参数均可显式指定，透明且无魔法
- 作为systemd原生功能，永远不会被绑架
- 配合machinectl管理体验甚至优于docker

结论很简单：能用就用

## 黑盒魔法

- TrueNAS抛弃了k3s而是使用docker-compose。compose本身没有错，但是它封装了即不透明也不可干预的GUI。能不用就不用。
- TrueNAS加入了工业标准的incus,但是他的gui却不暴露incus的所有功能细节，是黑盒魔法，灾难恢复时它本身就是灾难。不要使用。

## 部署混乱

应用是分层级的: 有些服务与系统同级别、有些服务和存储无关、有些应用会污染系统。所以有些服务必须裸机root启动、有些nspawn启动、有些使用TrueApp/Docker启动、有些在VM启动。

TrueNAS的rootfs是只读的，并且更新后只保留/root目录，所以在/root创建目录存放应用和nspawn容器，更新后只需要重新ln -s systemd.service文件

## 存算分离

存储和计算确实该分开，但是有些服务是存储依赖性的:

- S3/MinIO、goFtp、FileBrowser 等服务本身就是存储
- PhotoPrism、immich、Roon、Plex 等服务高强度依赖存储，比如目录监视/密集读写

家庭环境没有集群，强行分离只会导致两个单点串联，更容易出问题。而且家里不可能有RDMA网卡，而且TrueNAS CE版也不支持RDMA，就算企业里有RDMA也不可能比NvME本机直接访问快。

## 乱装监控

> 注: 不要混淆系统监控和应用监控, TrueNAS提供了详细的系统监控

在自身装监控很蠢，会给自己产生workload。在同机房装监控很蠢，大厂面试喜欢问监控挂了怎么办？凉拌！

一般人手搓的脚本或者Zabbix/Grafana都只看个曲线的玩具，监控是一个持续数据采集汇集统计行为，它对稳定性的要求远超NAS本身 (无限长度流)。更不用说TrueNAS自带的监控报警功能全面击败一切尝试自己搭建监控的行为艺术。

数学层面决定了故障递归不可能消除，监控的监控也会挂。家里漏水了插座炸空开跳了你监控的监控的监控 (摄像头)也会挂，而你不能请假只能在眼睁睁地看着UPS没电。你家就是故障域，任何监控都是没有意义的。 你唯一得到的就是故障后监控页面白屏打不开。它存在的意义就是浪费电和磁盘寿命。

---

# 实际落地展示

- 老家在县城，可以拿到公网IP
- 新家在大厦，是多层NAT的超级内网

## 设备

### 老家

#### 网络设备

- 商用主路由负责拨号、S-NAT、D-NAT、VLAN-L3、ACL、SSL-VPN
- 全万兆交换机负责核心
- 万兆上联交换机负责光电转换
- 全屋AP

廉价商用设备玩不出什么花样，采用最朴素的单臂路由以追求稳定，避免hack

#### SRV1 - TrueNAS / 高性能 中存储 x86

- root 运行 网络软件
- root 运行 cloudflared doh代理
- nspawn 运行 named，提供Tier1 DNS
- nspawn 运行 pihole，提供Tier2 DNS
- nspawn 运行 tailscale，提供多站互联
- nspawn 运行 keepalive + nginx + acme
- nspawn 运行 dev容器，用于部分开发工作

#### SRV2 - Proxmox / 中性能 无存储 x86

- lxc 运行 named，提供Tier1 DNS
- lxc 运行 pihole，提供Tier2 DNS
- lxc 运行 keepalive + nginx + acme
- lxc 运行一部分运维开发所用的服务

#### SRV3 - Windows / 高性能 单存储 x86

- 试验场：所有测试、开发和玩乐项目都在虚拟机中。
- 私人云桌面：外出时任何RDP连上去都可以全功能访问。

### 新家

为了极限压制噪音，选用了一些看起来不那么合理的硬件。

#### 网络设备

- 商用主路由负责拨号、S-NAT、D-NAT、VLAN-L3、ACL、SSL-VPN
- 全万兆交换机负责核心
- 万兆上联交换机负责光电转换
- 家用路由器关DHCP当AP (设备)
- 家用路由器关DHCP当AP (客人)
- hostapd私人AP (手机专用)

#### SRV4 - TrueNAS / 中性能 大存储 OptiPlex

- root 运行 网络软件
- root 运行 cloudflared doh代理
- nspawn 运行 named，提供Tier1 DNS (备用)
- nspawn 运行 pihole，提供Tier2 DNS (备用)
- nspawn 运行 tailscale，提供多站互联
- nspawn 运行 keepalive + nginx + acme
- nspawn 运行 Roon Core
- virtual 运行 Windows 云桌面应急用

#### SRV5 - Windows / 中性能 无存储 R86S

R86S II sfp+套件

- 下载机：不在NAS直接运行下载软件。
- 私人云桌面：搭配远程桌面可以随时全功能访问。

#### SRV6 - Proxmox / 中性能 无存储 R86S

R86S II wifi套件

- hostapd：RU 160M，手机专用
- Roon Bridge：ALSA hw00模式的稳定性远比Windows IRS + UAC + ASIO好得多。

#### SRV7 - Proxmox / 微性能 微存储 - Wyse3040

超低功耗，超小体积，超低价格，标准x86避免ARM坑爹设备树。

- nspawn 运行 named，提供Tier1 DNS
- nspawn 运行 pihole，提供Tier2 DNS

#### SRV8 - Proxmox / 微性能 微存储 - Wyse3040

- nspawn 运行 named，提供Tier1 DNS
- nspawn 运行 pihole，提供Tier2 DNS

### 野外

R86S拥有一个TF卡槽，配合GRUB可以方便的实现多系统自动切换。

#### SRV6X - Proxmox / 中性能 中存储

可移动基础设施，外拍或者出差项目直接带走。

- 拔掉TF卡自动切换到eMMC系统：拔掉比插上更可靠，摄影佬都知道没带卡是啥意思。
- NAT：可以作为路由器使用
- hostapd：RU 160M 提供wifi接入
- tailnet：任意地点组成overlay
- 其他各种selfhost应用：网盘、分享、协作等等。

## 网络

- 购买多个域名托管给CF
- 使用headscale自建overlay

### headscale 服务器

- 使用acme.sh作为边缘证书方案
- 购买共享不限速VPS搭建headscale并开启DREP中转 (只用自己的中转)
- 自己写一个简单的软件用于给朋友们分享私密文件 (网盘限速/社交软件限量)

### 主域名 public.com

- 托管 `public.com` 到CF-Pages，自动跳转到 `www.public.com:8443`
- 自建 `www.public.com:8443` 到老家nginx+acme，国内不能443所以必须换个端口

### 副域名 private.com 全球

- 托管 `private.com` 到CF-Pages，编写一套静态html加载api并渲染 (dashboard)
- 托管 `api.private.com` 到CF-Pages，编写一套静态json供首页加载

### 副域名 private.com 内网

使用分区DNS，每个ZONE拥有自己的`private.com`，每个区域提供不同的内网服务，每个区域的dashboard渲染出不同的内容。

## 备份

1. Windows使用FreeFileSync，安卓使用FolderSync
2. 所有设备推送备份到SSD池
3. 备份按照重要程度分级，借用TrueNAS的数据保护页面下的原生功能

- D级：影音、BT等，HDD。1中心1原件0备份
- C级：音乐、项目等，SSD+HDD池。1中心1原件1备份
- B级：文档、软件等，SSD+HDD + 老家SSD+HDD。2中心1原件3备份
- A级：代码与手册，SSD+HDD + 老家SSD+HDD + github。2中心1原件3备份1云备份
- S级：凭据与密钥，SSD+HDD + 老家SSD+HDD + 商业云 + VPS。4中心1原件3备份2云备份
